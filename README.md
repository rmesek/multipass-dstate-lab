# Linux D-State Lab (Multipass)

A self-contained Linux VM lab for creating, inspecting, and releasing processes stuck in **D state** (`TASK_UNINTERRUPTIBLE` / `TASK_KILLABLE`), provisioned automatically from a single [cloud-init.yaml](cloud-init.yaml) file.

## Quick Start

Launch the VM from PowerShell (or any shell with Multipass installed):

```powershell
multipass launch lts --name dstate-lab --cpus 2 --memory 2G --disk 15G --cloud-init cloud-init.yaml --timeout 600
```

Wait for cloud-init to finish (optional check):

```powershell
multipass exec dstate-lab -- timeout 300 cloud-init status --wait
```

Open a shell in the VM:

```powershell
multipass shell dstate-lab
```

## What's Inside the VM

- **Packages**: `build-essential`, `linux-headers-$(uname -r)`, `nfs-kernel-server`, `nfs-common`, `dmsetup`, `nftables`, `bpftrace`, `strace`, `lsof`, `psmisc`.
- **Sysctl**: `kernel.hung_task_panic = 0` in `/etc/sysctl.d/99-dstate-lab.conf` so stuck lab processes never panic the VM.
- **Boot persistence**: `dlab-init.service` (`/usr/local/sbin/dlab-init`) automatically restores the loop + device-mapper disk, loopback NFSv4 mount, and `dstuck` kernel module across reboots.
- **Kernel module source**: `/usr/src/dstuck/dstuck.c` and `/usr/src/dstuck/Makefile`, installed as `/lib/modules/$(uname -r)/extra/dstuck.ko` and loaded via `/etc/modules-load.d/dstuck.conf`.
- **Helper CLI**: `/usr/local/bin/dlab` (wraps blocking operations in `timeout` and auto-escalates with `sudo` when needed).

## The Three Labs

| Lab | Mechanism | Typical `WCHAN` | `kill -9` Behavior | Release Action |
| --- | --- | --- | --- | --- |
| `disk` | `dd` writing to `/dev/mapper/dlab-disk` (`oflag=dsync`) while the device-mapper target is suspended via `dmsetup suspend` | `folio_wait_bit_common` | Survives (`TASK_UNINTERRUPTIBLE`); `SIGKILL` queues in `SigPnd`/`ShdPnd` (`0x100`) until resumed | `dmsetup resume dlab-disk` |
| `nfs` | Loopback hard NFSv4 mount (`127.0.0.1:/srv/dlab-nfs` -> `/mnt/dlab-nfs`, `hard,proto=tcp,noac,lookupcache=none`) with TCP port `2049` dropped via `nftables` (`table inet dlab_nfs`) | `rpc_wait_bit_killable` | Terminates on modern Linux (`TASK_KILLABLE` still displays as `D` and ignores `SIGINT`/`SIGTERM`, but accepts `SIGKILL`) | `nft delete table inet dlab_nfs` |
| `module` | Custom kernel module `dstuck` exposing `/proc/dstuck`; `read()` calls `wait_event()` until a `write()` bumps the release generation | `dstuck_read` | Survives (`TASK_UNINTERRUPTIBLE`); `SIGKILL` queues in `SigPnd`/`ShdPnd` (`0x100`) until released | `echo release > /proc/dstuck` |

## `dlab` Command Reference

```bash
dlab status                    # Show status of all 3 labs, sysctl, and stuck processes
dlab start disk                # Start dd write + suspend /dev/mapper/dlab-disk
dlab start nfs                 # Block 127.0.0.1:2049 with nftables + touch /mnt/dlab-nfs/probe
dlab start module              # Start cat /proc/dstuck
dlab start all                 # Trigger all 3 labs at once

dlab ps                        # List all processes currently in D state with WCHAN
dlab stack [pid]               # Show kernel stack, wchan, and pending signals (omit pid for all D-state PIDs)
dlab kill <pid>                # Try kill -9 and report whether the process survived
dlab release <disk|nfs|module|all>  # Unblock and clean up the lab(s)
dlab help                      # Show usage
```

## Example Walkthrough

```bash
# 1. Put a process into true uninterruptible sleep via /proc/dstuck
dlab start module
# Note the printed PID (e.g. 5053)

# 2. List stuck processes and inspect the kernel stack
dlab ps
dlab stack 5053
# Notice State: D (disk sleep), WCHAN: dstuck_read, SigPnd/ShdPnd: 0000000000000000

# 3. Try kill -9
dlab kill 5053
# Process stays alive in D state! SigPnd/ShdPnd now shows 0000000000000100 (pending SIGKILL).

# 4. Release the kernel wait
dlab release module
# Writes to /proc/dstuck; the process wakes up and immediately exits due to the pending SIGKILL.

# 5. Confirm no D-state processes remain
dlab ps
```

## Useful Inspection & `bpftrace` One-Liners

Watch processes entering D state (`TASK_UNINTERRUPTIBLE == 2`) live:

```bash
sudo timeout 30 bpftrace -e 'tracepoint:sched:sched_switch /args.prev_state == 2/ { printf("%s (pid %d) -> D state\n", args.prev_comm, args.prev_pid); }'
```

Inspect kernel messages from `dstuck` (and any hung task warnings):

```bash
sudo dmesg | grep -E 'dstuck|hung_task|blocked for more than'
```

Inspect `/proc/dstuck` directly without `dlab`:

```bash
# Terminal 1 (wrap in timeout or background it so your shell stays free)
cat /proc/dstuck &

# Terminal 2
echo 1 > /proc/dstuck
```

## Multipass & PowerShell Tips

- **Avoid piping scripts into `multipass exec`** from PowerShell (it can hang). Transfer scripts with `multipass transfer` instead:
  ```powershell
  multipass transfer .\script.sh dstate-lab:/tmp/script.sh
  multipass exec dstate-lab -- timeout 60 bash /tmp/script.sh
  ```
- **Wrap commands in `timeout`** when running experiments or remote `multipass exec` calls so an unblocked/stuck process cannot hang your terminal.
- **Avoid running `df` or `stat /mnt/dlab-nfs`** while the NFS lab is blocked—those syscalls will also block on the frozen NFS mount. Check `/proc/mounts` instead.

## Recreating the VM from Scratch

```powershell
multipass delete --purge dstate-lab
multipass launch lts --name dstate-lab --cpus 2 --memory 2G --disk 15G --cloud-init cloud-init.yaml --timeout 600
```
