# dumpstore

A lightweight ZFS NAS management UI written in Go — built for Linux and FreeBSD, designed to stay out of the way of a vanilla system.

## What it is

A single compiled binary + Ansible playbooks + static files. No container runtime, no database, no Node.js. Just a clean browser interface into your ZFS pools.

## Quick links

- [Installation](Installation)
- [Features](Features)
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Configuration](Configuration)
- [Development](Development)

## Requirements at a glance

| Requirement | Notes |
|-------------|-------|
| Go 1.22+ | Build only — not needed on the target machine |
| ZFS | `zfsutils-linux` (Linux) or built-in (FreeBSD) |
| Ansible + Python 3 | Required for all write operations |
| smartmontools | Optional — disk health tab |
| acl / nfs4-acl-tools | Optional — ACL management |
| nfs-kernel-server / nfs-utils | Optional — NFS sharing |
| samba | Optional — SMB sharing |

## Source

https://github.com/langerma/dumpstore
