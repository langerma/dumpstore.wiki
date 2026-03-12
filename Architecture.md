# Architecture

## Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Browser  (vanilla JS SPA)                       │
│  state object → render functions → api() helper                     │
│                                                                     │
│  ┌─ boot ──────────────────────────────────────────────────────┐    │
│  │  loadAll() → parallel REST fetches (initial paint)          │    │
│  │  startSSE() → EventSource /api/events?topics=…              │    │
│  │    on message: state[key] = data; render()                  │    │
│  │    on close:   fallback to setInterval(loadAll, 30 000)     │    │
│  │                + retry SSE after 5 s                        │    │
│  └─────────────────────────────────────────────────────────────┘    │
└──────────────────────────┬──────────────────────────────────────────┘
                           │ HTTP :8080  (REST + SSE)
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          main.go                                    │
│  • flag: -addr  -dir  -debug                                        │
│  • startup checks: ansible-playbook in PATH,                        │
│                    playbooks/ and static/ dirs exist                │
│  • signal.NotifyContext → graceful shutdown on SIGTERM/SIGINT       │
│  • requestLogger middleware                                         │
│  • GET /      → http.FileServer (static/)                           │
│  • /api/*     → api.Handler                                         │
└───────────────────┬─────────────────────────────────────────────────┘
                    │
      ┌─────────────┼─────────────────────────┐
      │             │                         │
      │     ┌───────┴──────────────┐          │
      │     │  internal/broker     │          │
      │     │  pub/sub core        │◄── StartPoller() goroutine
      │     │  Subscribe/Publish   │    polls ZFS + users/groups every 10 s
      │     │  GET /api/events     │──► streams SSE to browsers
      │     └──────────────────────┘
      │
      ├─── READ requests                  WRITE requests ──────────┐
      │  pools, datasets, snapshots,    create/edit/destroy         │
      │  iostat, props, sysinfo,        datasets, snapshots,        │
      │  SMART, users, groups, ACLs,    users, groups, ACLs,        │
      │  SMB shares, chown              SMB shares/config, chown    │
      ▼                                                             ▼
┌─────────────────────┐                   ┌────────────────────────────┐
│ internal/zfs/zfs.go │                   │ internal/ansible/runner.go │
│ internal/system/    │                   │                            │
│ internal/smart/     │                   │  Run(playbook, extraVars)  │
│                     │                   │  exec: ansible-playbook    │
│  ListPools()        │                   │  env: ANSIBLE_STDOUT_      │
│  ListDatasets()     │                   │    CALLBACK=ndjson         │
│  ListSnapshots()    │                   │  parse ndjson → []TaskStep │
│  IOStats()          │                   │  streams live via SSE      │
│  GetDatasetProps()  │                   └────────────┬───────────────┘
│  GetDatasetACL()    │                                │
│  system.ListUsers() │                                ▼
│  smart.Collect()    │                         playbooks/*.yml
│                     │                         assert → mutate
│  exec: zpool/zfs/   │
│  smartctl/sysctl/   │
│  pdbedit/net        │
└─────────────────────┘
```

## Read/write split

All **read** operations (listing pools, datasets, snapshots, I/O stats, SMART data) call `zpool`/`zfs`/`smartctl` directly via `exec.Command`. This avoids Python startup overhead on every request.

All **write** operations (create, destroy, modify) go through `ansible-playbook` with the `ndjson` stdout callback. This provides structured task output, idempotency via `assert` tasks, and a visible audit trail in the UI op-log dialog.

| Concern | Reads | Writes |
|---------|-------|--------|
| Mechanism | `exec.Command(zpool/zfs/smartctl)` | `exec.Command(ansible-playbook)` |
| Latency | Fast — no Python startup | ~1-2 s — acceptable for mutations |
| Output | Parsed from tab-separated stdout | Parsed from ndjson callback output |
| Audit trail | None needed | Task names + changed/failed per step |
| Idempotency | N/A | Enforced by playbook assert tasks |

## Key packages

| Package | Responsibility |
|---------|---------------|
| `main.go` | Server setup, flag parsing, startup dependency checks |
| `internal/zfs` | `ListPools`, `ListDatasets`, `ListSnapshots`, `IOStats`, `GetDatasetACL` — direct CLI calls |
| `internal/ansible` | `Runner.Run` — executes a playbook and returns parsed `PlaybookOutput` |
| `internal/api` | All HTTP handlers + input validation + `writeJSON`/`writeError` helpers |
| `internal/broker` | Thread-safe pub/sub; `Subscribe`/`Publish`/`Unsubscribe` |
| `internal/system` | Host info, `ListUsers`, `ListGroups` — parses `/proc`, `/etc/passwd`, `/etc/group` |
| `internal/smart` | S.M.A.R.T. data collection via `smartctl` |

## Request flow — write operation

```
Browser
  │  POST /api/snapshots  {"dataset":"tank/data","snapname":"bkp"}
  ▼
handlers.go: createSnapshot()
  │  validate input (whitelist regex + no shell metacharacters)
  │  build extraVars map
  ▼
runner.go: Run("zfs_snapshot_create.yml", vars)
  │  marshal vars → --extra-vars '{"dataset":"tank/data",...}'
  │  set ANSIBLE_STDOUT_CALLBACK=ndjson
  ▼
ansible-playbook (subprocess)
  │  assert: dataset defined, no bad chars
  │  command: zfs snapshot tank/data@bkp
  ▼
runner.go: parse ndjson stdout → PlaybookOutput → []TaskStep
  ▼
handlers.go: return 201 {"snapshot":"tank/data@bkp","tasks":[...]}
  ▼
Browser: showOpLog() renders task steps in modal
```

## Playbook conventions

- All playbooks target `localhost` with `gather_facts: false`
- Every playbook begins with an `assert` task before any mutating command
- Task names are stable — `RunAndGetStdout` looks them up by name
- Required extra vars are documented in a header comment in each playbook
- Shell-special characters (`@;|&$\``) are validated in Go handlers before the playbook is called
