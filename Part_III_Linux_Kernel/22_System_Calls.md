# Chapter 22: System Calls

---

## 22.1 Anatomy of a System Call

System calls are the interface between user space and kernel space. Here's the complete path on x86-64:

```
User Code: write(fd, buf, len)
  │
  ▼
glibc wrapper (sysdeps/unix/sysv/linux/write.c):
  1. Load syscall number (1 for write) into RAX
  2. Load arguments into RDI, RSI, RDX, R10, R8, R9
  3. Execute 'syscall' instruction
  │
  ▼
CPU enters kernel mode (Ring 0):
  entry_SYSCALL_64 (arch/x86/entry/entry_64.S):
  1. Save user registers on kernel stack
  2. Look up sys_call_table[RAX]
  3. Call ksys_write() → vfs_write() → file->f_op->write()
  4. Place return value in RAX
  5. Execute 'sysret' to return to user mode
  │
  ▼
glibc checks return value:
  - If negative: set errno = -retval, return -1
  - If non-negative: return retval
```

## 22.2 Key System Calls by Category

| Category | Calls | Description |
|----------|-------|-------------|
| **Process** | `fork`, `clone`, `exec`, `wait`, `exit`, `getpid` | Process lifecycle |
| **File** | `open`, `read`, `write`, `close`, `lseek`, `stat`, `dup` | File operations |
| **Memory** | `mmap`, `munmap`, `brk`, `mprotect`, `madvise` | Memory management |
| **Network** | `socket`, `bind`, `listen`, `accept`, `connect`, `sendto`, `recvfrom` | Networking |
| **Signal** | `kill`, `sigaction`, `sigprocmask` | Signal handling |
| **IPC** | `pipe`, `shmget`, `msgget`, `semget` | Inter-process communication |
| **I/O Multiplex** | `select`, `poll`, `epoll_create`, `epoll_ctl`, `epoll_wait` | Efficient I/O |
| **Device** | `ioctl`, `mknod` | Device control |

## 22.3 Tracing System Calls with strace

```bash
# Trace all syscalls of a command
strace ls /tmp

# Trace specific syscalls
strace -e trace=open,read,write cat /etc/hostname

# Trace a running process
strace -p <PID>

# Count and summarize syscalls
strace -c ls /tmp
# % time     calls  errors  syscall
# ------ --------- -------- --------
#  24.56        12         mmap
#  18.42         6         mprotect
#  12.30         9         close
#   8.21         5         read
#   ...

# Follow child processes (fork)
strace -f ./my_program

# Show timestamps
strace -t -T ls    # -t: wall clock, -T: time spent in syscall
```

## 22.4 Implementing a Custom System Call (Educational)

> [!WARNING]
> Adding system calls to mainline Linux is strongly discouraged. Use ioctl, netlink, or virtual filesystems instead. This is for educational purposes only.

```c
// 1. Define the syscall in kernel/my_syscall.c
#include <linux/kernel.h>
#include <linux/syscalls.h>

SYSCALL_DEFINE2(my_multiply, int, a, int, b)
{
    long result = (long)a * (long)b;
    pr_info("my_multiply(%d, %d) = %ld\n", a, b, result);
    return result;
}

// 2. Add to syscall table (arch/x86/entry/syscalls/syscall_64.tbl)
// 451  common  my_multiply  sys_my_multiply

// 3. User-space program to call it
#include <unistd.h>
#include <sys/syscall.h>
#include <stdio.h>

#define __NR_my_multiply 451

int main() {
    long result = syscall(__NR_my_multiply, 6, 7);
    printf("6 × 7 = %ld\n", result);  // Output: 6 × 7 = 42
    return 0;
}
```

## 22.5 Exercises

1. Use `strace` to trace `cat /etc/hostname` and identify every system call. What does each one do?
2. Use `strace -c` on a web server to find out which system calls it uses most.
3. Write a C program that makes a system call directly using the `syscall()` function (e.g., `syscall(SYS_getpid)`).

---

**Next**: [Chapter 23: Kernel Data Structures →](./23_Kernel_Data_Structures.md)
