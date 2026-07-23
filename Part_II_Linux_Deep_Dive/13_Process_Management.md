# Chapter 13: Linux Process Management

---

## 13.1 Process Creation: fork() + exec()

Every process in Linux is created by cloning an existing one. The process tree starts with PID 1 (systemd).

```bash
$ pstree -p
systemd(1)─┬─NetworkManager(845)
            ├─sshd(900)───sshd(1200)───bash(1201)───pstree(1500)
            ├─systemd-journal(400)
            └─crond(880)
```

## 13.2 Process Information via /proc

```bash
# Per-process info
cat /proc/<PID>/cmdline     # Command line (null-separated)
cat /proc/<PID>/status      # Human-readable status
cat /proc/<PID>/maps        # Memory mappings
cat /proc/<PID>/fd/         # Open file descriptors
cat /proc/<PID>/environ     # Environment variables
readlink /proc/<PID>/exe    # Path to executable
readlink /proc/<PID>/cwd    # Current working directory

# Key fields from /proc/<PID>/status
# Name:    process_name
# State:   S (sleeping)
# Pid:     1234
# PPid:    1200
# Uid:     1000 1000 1000 1000
# VmPeak:  Maximum virtual memory ever used
# VmRSS:   Current physical memory used
# VmSize:  Current virtual memory size
# Threads: Number of threads
```

## 13.3 Zombie and Orphan Processes

```bash
# Find zombies
ps aux | awk '$8 ~ /Z/ {print}'

# Find orphans adopted by init
ps -eo pid,ppid,comm | awk '$2 == 1 {print}'
```

## 13.4 Process Management Commands

```bash
# Viewing processes
ps aux                          # All processes, BSD format
ps -ef                          # All processes, POSIX format
top                             # Real-time monitor
htop                            # Better interactive monitor

# Process priority
nice -n 10 ./program            # Start with lower priority
renice -n -5 -p <PID>           # Change priority

# Signals
kill <PID>                      # Send SIGTERM (graceful)
kill -9 <PID>                   # Send SIGKILL (force)
kill -STOP <PID>                # Pause process
kill -CONT <PID>                # Resume process
killall program_name            # Kill all instances by name
pkill -f "pattern"              # Kill by command pattern

# Background/foreground
./long_task &                   # Run in background
jobs                            # List background jobs
fg %1                           # Bring to foreground
bg %1                           # Continue in background
disown %1                       # Detach from terminal
nohup ./program &               # Immune to hangup signal
```

## 13.5 Process Resource Limits

```bash
# View limits
ulimit -a
cat /proc/self/limits

# Set limits
ulimit -n 65535                 # Max open files
ulimit -u 4096                  # Max processes
ulimit -v unlimited             # Max virtual memory

# Persistent limits in /etc/security/limits.conf
# user  type  resource  value
# *     soft  nofile    65535
# *     hard  nofile    65535
```

## 13.6 Process Namespaces

Linux namespaces isolate process views of system resources:

| Namespace | Isolates | Flag |
|-----------|----------|------|
| PID | Process IDs | CLONE_NEWPID |
| NET | Network stack | CLONE_NEWNET |
| MNT | Mount points | CLONE_NEWNS |
| UTS | Hostname | CLONE_NEWUTS |
| IPC | IPC resources | CLONE_NEWIPC |
| USER | User/Group IDs | CLONE_NEWUSER |
| CGROUP | Cgroup root | CLONE_NEWCGROUP |

```bash
# Run a shell in a new PID namespace
sudo unshare --pid --fork --mount-proc /bin/bash
ps aux  # Only sees processes in this namespace!
```

This is the foundation of **containers** (Docker, Podman).

---

**Next**: [Chapter 14: Linux Memory Management →](./14_Memory_Management.md)
