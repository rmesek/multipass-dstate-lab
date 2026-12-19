# Multipass D-State Lab

A hands-on Linux VM for creating, inspecting, and releasing processes stuck in **D state** (uninterruptible sleep), set up automatically from a single [cloud-init.yaml](cloud-init.yaml).

## What is D state?

When a Linux process waits inside the kernel—typically for disk I/O, a network filesystem, or a kernel wait queue—it enters `TASK_UNINTERRUPTIBLE` (**D state**). While in D state, the process cannot handle signals, including `kill -9` (`SIGKILL`); the signal stays queued until the kernel wait completes. Modern NFS `hard` mounts use `TASK_KILLABLE`, which still shows as `D` and ignores `Ctrl-C`/`SIGTERM`, but lets `kill -9` terminate it.

This lab lets you safely trigger both behaviors, inspect kernel stacks and pending signals, and trace them with `bpftrace` (with `kernel.hung_task_panic=0` set so the VM stays healthy).

## Quick Start

```bash
multipass launch lts --name dstate-lab --cpus 2 --memory 2G --disk 15G --cloud-init cloud-init.yaml --timeout 600
multipass shell dstate-lab
```

## The Three Labs

| Lab | How it gets stuck | `kill -9`? | How it releases |
| --- | --- | --- | --- |
| **`disk`** | Suspends `/dev/mapper/dlab-disk` while `dd` writes synchronously (`oflag=dsync`) | Survives until resumed | `dmsetup resume dlab-disk` |
| **`nfs`** | Drops loopback NFS traffic (`127.0.0.1:2049`) via `nftables` and touches `/mnt/dlab-nfs/probe` | Terminates (`TASK_KILLABLE`) | Deletes the `nftables` drop rule |
| **`module`** | Reads `/proc/dstuck` from the custom `dstuck` kernel module (`wait_event`) | Survives until written | Writes anything to `/proc/dstuck` |

## Using `dlab`

Inside the VM, use `dlab` to run and inspect the labs:

```bash
dlab status                         # Overview of labs, sysctl, and stuck processes
dlab start <disk|nfs|module|all>    # Put a process into D state
dlab ps                             # List D-state processes and their kernel wait channel (WCHAN)
dlab stack [pid]                    # Show kernel stack and pending signals (defaults to all D-state PIDs)
dlab kill <pid>                     # Try kill -9 and check whether the process survived
dlab release <disk|nfs|module|all>  # Unblock the lab
```

### Try It Out

```bash
dlab start module       # Starts `cat /proc/dstuck` in the background and prints its PID
dlab ps                 # Shows STAT=D and WCHAN=dstuck_read
dlab stack <pid>        # Shows /proc/<pid>/stack and SigPnd/ShdPnd = 0
dlab kill <pid>         # Still alive in D state; ShdPnd now has 0x100 (pending SIGKILL)
dlab release module     # Writes to /proc/dstuck -> process wakes up and exits immediately
```

Repeat with `disk` (to see block writeback waiting in `folio_wait_bit_common`) and `nfs` (to see `rpc_wait_bit_killable` and how `TASK_KILLABLE` reacts to `kill -9`).

## Tracing with `bpftrace`

Watch processes transition into D state (`TASK_UNINTERRUPTIBLE == 2`) in real time:

```bash
sudo timeout 30 bpftrace -e 'tracepoint:sched:sched_switch /args.prev_state == 2/ { printf("%s (pid %d) -> D state\n", args.prev_comm, args.prev_pid); }'
```

## Reset the VM

```bash
multipass delete --purge dstate-lab
multipass launch lts --name dstate-lab --cpus 2 --memory 2G --disk 15G --cloud-init cloud-init.yaml --timeout 600
```
