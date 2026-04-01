# xv6 Background Job Manager

This project extends the MIT xv6 teaching operating system by introducing a background job management system similar to Unix utilities like jobs, nohup, and service managers like systemd.

---

## Features

- **Run jobs in the background** without blocking the terminal
- **Pause & resume** execution at any time
- **Auto-restart** crashed jobs automatically
- **Monitor** all background jobs with live status
- **Full job control** — stop, resume, kill, enable/disable restart

---

## Quick Start

```bash
# Build
make clean && make

# Boot
make qemu-nox
```

---

## Commands

| Command | Description |
|---|---|
| `runbg <program> [args]` | Start a background job |
| `runbg -r <program> [args]` | Start with auto-restart enabled |
| `jobs` | List all background jobs |
| `jobctl stop <pid>` | Pause a job |
| `jobctl resume <pid>` | Resume a paused job |
| `jobctl kill <pid>` | Kill a job |
| `jobctl enable <pid>` | Enable auto-restart |
| `jobctl disable <pid>` | Disable auto-restart |

---

## Example

```sh
$ runbg testbg 500
[Background job started] PID=4 AutoRestart=no

$ jobs
PID    STATE      AUTO  RESTARTS  NAME
-----  ---------  ----  --------  --------
4      running    0     0         testbg

$ jobctl stop 4
Job 4 paused

$ jobctl resume 4
Job 4 resumed
```

---

## Architecture

```
User Commands (runbg / jobs / jobctl)
        ↓
System Calls (setbg / getjobs / stopjob / resumejob / setautostart)
        ↓
Kernel Functions (proc.c)
        ↓
Scheduler (skips JOB_STOPPED processes)
```

**New syscalls:** `setbg` (22), `getjobs` (23), `setautostart` (24), `stopjob` (25), `resumejob` (26)

---

## Files Changed

| File | Change |
|---|---|
| `proc.h` | Added job fields + `jobstate` enum |
| `proc.c` | 5 new functions + scheduler patch |
| `syscall.h/c`, `sysproc.c` | Syscall wiring |
| `user.h`, `usys.S` | User-space stubs |
| `runbg.c`, `jobs.c`, `jobctl.c` | New CLI utilities |

---

## Team

| Member | Role |
|---|---|
| Member 1 | Kernel Developer — `proc.h`, `proc.c`, `defs.h` |
| Member 2 | Syscall Engineer — `syscall.*`, `sysproc.c`, `usys.S` |
| Member 3 | User-Space Developer — `runbg`, `jobs`, `jobctl` |
| Member 4 | Testing & Integration Lead — test scenarios, docs |

## My Contribution

- I worked as a User-Space Developer, responsible for designing and implementing the interface between users and the kernel-level job management system.

- **Built CLI tools**: runbg, jobs, and jobctl for job lifecycle management
- Integrated user-space programs with kernel functionality using custom system calls
- Implemented process handling using **fork()** and **exec()** for background execution
- Designed command-line parsing and structured output for usability
- Collaborated with kernel and syscall teams to ensure seamless integration

This work strengthened my understanding of process management, system calls, and kernel-user interaction in operating systems.
