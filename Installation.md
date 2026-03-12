# Installation

## Requirements

- Go 1.22+ (build machine only)
- ZFS (`zfsutils-linux` on Linux, built-in on FreeBSD)
- Ansible + Python 3 (on the target machine — required for write operations)

Optional runtime dependencies:

```bash
# Debian/Ubuntu
apt install smartmontools acl nfs-kernel-server nfs4-acl-tools samba

# RHEL/Fedora
dnf install smartmontools acl nfs-utils nfs4-acl-tools samba

# FreeBSD (pkg)
pkg install smartmontools samba416 nfs4-acl-tools
```

## Install script (recommended)

```bash
git clone https://github.com/langerma/dumpstore.git
cd dumpstore
sudo ./install.sh
```

This builds the binary, installs everything to `/usr/local/lib/dumpstore/`, and registers the service (systemd on Linux, rc.d on FreeBSD).

To uninstall:

```bash
sudo ./install.sh --uninstall
```

## Using make

```bash
# Optional: tag a release (omitting gives "dev" as version)
git tag v0.1.0

make build
sudo make install
```

## Run without installing

```bash
go build -o dumpstore .
sudo ./dumpstore -addr :8080 -dir .
```

`-dir` must point to the directory containing `playbooks/` and `static/`. Defaults to the directory of the executable.

## Linux (systemd)

The unit file is installed to `/etc/systemd/system/dumpstore.service`.

To change the listen address:

```bash
# Edit ExecStart in the unit file, then:
sudo systemctl daemon-reload && sudo systemctl restart dumpstore
```

## FreeBSD (rc.d)

The rc script is installed to `/usr/local/etc/rc.d/dumpstore`. The installer runs `sysrc dumpstore_enable=YES` automatically.

Customise via `/etc/rc.conf`:

```
dumpstore_enable="YES"
dumpstore_addr=":9090"
dumpstore_dir="/usr/local/lib/dumpstore"
```

Then `service dumpstore restart`.

## Post-install: SMB setup

If you installed Samba and want to use SMB sharing, run the one-click setup from the UI:

**Settings → Configure Samba**

Or manually:

```bash
ansible-playbook /usr/local/lib/dumpstore/playbooks/smb_setup.yml
```

This configures the usershares directory, disables the `[homes]` section, and enables PAM passthrough on Linux.
