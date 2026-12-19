# AGENTS.md

Operational notes for AI agents working in this repository.

## Repository Layout

- `cloud-init.yaml` is the single source of truth for provisioning the `dstate-lab` Multipass VM. It embeds:
  - `/etc/sysctl.d/99-dstate-lab.conf` (`kernel.hung_task_panic = 0`)
  - `/etc/exports.d/dlab.exports` (loopback NFS export `/srv/dlab-nfs`)
  - `/usr/src/dstuck/{dstuck.c,Makefile}` (`/proc/dstuck` kernel module)
  - `/usr/local/sbin/dlab-init` and `/etc/systemd/system/dlab-init.service` (boot-time setup)
  - `/usr/local/bin/dlab` (helper CLI)
- `.gitattributes` enforces Unix `LF` line endings for `*.yaml`, `*.yml`, and `*.sh`. Do not introduce `CRLF` into `cloud-init.yaml`, or embedded bash scripts inside `write_files` will fail to execute inside Linux.

## Multipass & Windows PowerShell Guidelines

- **Never pipe scripts into `multipass exec` from PowerShell**—stdin piping hangs. Write scripts to a file, copy them in with `multipass transfer`, and execute them:
  ```powershell
  multipass transfer .\check.sh dstate-lab:/tmp/check.sh
  multipass exec dstate-lab -- timeout 60 bash /tmp/check.sh
  ```
- **Always wrap VM commands in `timeout`** (both inside `dlab` and when calling `multipass exec`) so a stuck D-state process cannot hang the session.
- **Keep Makefile tabs intact** inside `cloud-init.yaml`'s `write_files` block for `/usr/src/dstuck/Makefile`: YAML indentation must use spaces, and the recipe line after the block indentation must start with a literal tab (`\t`).

## D-State Safety Rules Inside the VM

- **Never run `df`, `ls`, `mountpoint`, or `stat` on `/mnt/dlab-nfs`** while the NFS lab is blocked (`table inet dlab_nfs` active)—those syscalls will also hang in D state. Always inspect `/proc/mounts` instead.
- **Avoid modifying host/system `nftables` tables**; keep all NFS blocking rules isolated in `table inet dlab_nfs` so release is a clean `nft delete table inet dlab_nfs`.
- **Keep `dlab ps` running with root privileges** (via `need_root`) so `/proc/<pid>/wchan` resolves symbol names rather than printing `-` for root-owned lab processes.

## Verification Checklist

When changing `cloud-init.yaml`, either relaunch cleanly or sync changes and verify:
1. `cloud-init status --wait --long` reports `status: done` with no errors.
2. `kernel.hung_task_panic` is `0`, `bpftrace` executes, and `/proc/dstuck` is loaded.
3. Each lab (`disk`, `nfs`, `module`) enters `D` state, displays its kernel stack via `dlab stack`, behaves as expected on `dlab kill`, and returns to zero D-state processes after `dlab release`.
4. Leave the VM clean (no lingering D-state processes or temporary scripts in `/tmp`).
