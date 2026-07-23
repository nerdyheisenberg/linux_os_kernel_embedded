# Chapter 2: Processes and Threads

> *"A process is just a program that's lost its source code."* — Unknown

---

## 2.1 What Is a Process?

A **process** is a program **in execution**. It's the fundamental unit of work in an operating system.

A program sitting on your hard drive (like `/usr/bin/ls`) is just a file — a static sequence of bytes. When you run it, the OS creates a **process**: it allocates memory, loads the program code, sets up a stack, and starts executing instructions.

Think of it this way:
- **Program** = A recipe written on paper (static)
- **Process** = Someone actually cooking that recipe in a kitchen (active)

You can have multiple processes running the same program simultaneously (like two people cooking from the same recipe in different kitchens).

```bash
# One program, multiple processes:
$ sleep 1000 &
[1] 1234
$ sleep 1000 &
[2] 1235
$ ps aux | grep sleep
user  1234  0.0  0.0  ... sleep 1000
user  1235  0.0  0.0  ... sleep 1000
# Two processes, same program (sleep)
```

---

## 2.2 Process Memory Layout

Every process has its own **virtual address space**. Here's how it's organized:

```
High Address (e.g., 0x7FFFFFFFFFFF on x86-64)
┌──────────────────────────────────────┐
│           Kernel Space               │  ← Mapped into every process
│     (not accessible from user code)  │     but protected by hardware
├──────────────────────────────────────┤ 0x7FFFFFFFFFFF (user/kernel boundary)
│                                      │
│            Stack                     │  ← Local variables, function call
│            ↓ grows downward          │     frames, return addresses
│                                      │
│      ┌─────────────────────┐         │
│      │   Stack Frame for   │         │
│      │   current function  │         │
│      │  - local variables  │         │
│      │  - saved registers  │         │
│      │  - return address   │         │
│      └─────────────────────┘         │
│                                      │
│         (unmapped region)            │  ← Guard pages / gap
│                                      │
│            ↑ grows upward            │
│            Heap                      │  ← malloc(), new
│                                      │
├──────────────────────────────────────┤
│      Memory-Mapped Region            │  ← Shared libraries (libc.so)
│      (mmap area)                     │     memory-mapped files
├──────────────────────────────────────┤
│            BSS Segment               │  ← Uninitialized global variables
│      (Block Started by Symbol)       │     (zeroed at process start)
├──────────────────────────────────────┤
│           Data Segment               │  ← Initialized global variables
│                                      │     static variables
├──────────────────────────────────────┤
│           Text Segment               │  ← Program code (read-only)
│          (Code Segment)              │     machine instructions
├──────────────────────────────────────┤
Low Address (e.g., 0x400000)
```

Let's see this in practice:

```c
// memory_layout.c — Understanding process memory layout
#include <stdio.h>
#include <stdlib.h>

int global_init = 42;                    // Data segment (initialized)
int global_uninit;                       // BSS segment (uninitialized)
static int static_var = 100;            // Data segment (initialized, static)

void function_demo(int param) {          // param: on stack
    int local_var = 10;                  // Stack
    int *heap_ptr = malloc(sizeof(int)); // Pointer on stack, data on heap
    static int func_static = 5;         // Data segment (persists!)

    printf("\n=== Memory Layout Demo ===\n");
    printf("Code (Text) segment:\n");
    printf("  function_demo address: %p\n", (void *)function_demo);
    printf("  main address:          %p\n", (void *)main);

    printf("\nData segment (initialized globals):\n");
    printf("  global_init address:   %p (value: %d)\n", (void *)&global_init, global_init);
    printf("  static_var address:    %p (value: %d)\n", (void *)&static_var, static_var);
    printf("  func_static address:   %p (value: %d)\n", (void *)&func_static, func_static);

    printf("\nBSS segment (uninitialized globals):\n");
    printf("  global_uninit address: %p (value: %d)\n", (void *)&global_uninit, global_uninit);

    printf("\nHeap (dynamic allocation):\n");
    printf("  heap_ptr points to:    %p\n", (void *)heap_ptr);

    printf("\nStack (local variables):\n");
    printf("  param address:         %p (value: %d)\n", (void *)&param, param);
    printf("  local_var address:     %p (value: %d)\n", (void *)&local_var, local_var);
    printf("  heap_ptr address:      %p (the pointer itself)\n", (void *)&heap_ptr);

    free(heap_ptr);
}

int main() {
    function_demo(99);

    // Also check /proc/self/maps for detailed memory mapping!
    printf("\n=== Check /proc/self/maps for full details ===\n");
    printf("Run: cat /proc/%d/maps\n", getpid());

    return 0;
}

// Compile and run: gcc -o memlayout memory_layout.c && ./memlayout
```

```bash
# View actual memory mappings of a process
cat /proc/self/maps
# Output:
# 5600a0400000-5600a0401000 r--p  ...  /usr/bin/cat    (text - read only)
# 5600a0401000-5600a0405000 r-xp  ...  /usr/bin/cat    (text - executable)
# 5600a0405000-5600a0407000 r--p  ...  /usr/bin/cat    (rodata)
# 5600a0408000-5600a0409000 rw-p  ...  /usr/bin/cat    (data - read/write)
# 5600a1a00000-5600a1a21000 rw-p  ...  [heap]
# 7f8b10000000-7f8b10200000 r-xp  ...  /lib/libc.so.6  (shared library)
# 7ffd9a000000-7ffd9a022000 rw-p  ...  [stack]
```

---

## 2.3 Process Control Block (PCB)

The OS needs to track information about every process. This information is stored in a data structure called the **Process Control Block (PCB)** — also known as a **task_struct** in Linux.

```c
// Conceptual PCB (simplified)
struct process_control_block {
    // === Identity ===
    int pid;                        // Process ID (unique)
    int ppid;                       // Parent process ID
    int uid;                        // User ID (who owns this process)
    int gid;                        // Group ID
    char name[256];                 // Process name

    // === CPU State (saved during context switch) ===
    unsigned long program_counter;   // Next instruction to execute
    unsigned long stack_pointer;     // Top of the stack
    unsigned long cpu_registers[16]; // General-purpose registers
    unsigned long flags;             // CPU flags (zero, carry, etc.)

    // === Scheduling Info ===
    enum { READY, RUNNING, WAITING, ZOMBIE, STOPPED } state;
    int priority;                    // Scheduling priority
    int nice;                        // Nice value (-20 to +19)
    unsigned long vruntime;          // Virtual runtime (CFS)
    int time_slice_remaining;        // Time left in current quantum

    // === Memory Info ===
    struct page_table *pgdir;        // Page table (virtual memory)
    unsigned long start_code;        // Start of text segment
    unsigned long end_code;          // End of text segment
    unsigned long start_stack;       // Start of stack
    unsigned long brk;               // Current heap end

    // === File Info ===
    struct file *open_files[1024];   // Open file descriptor table
    struct inode *cwd;               // Current working directory
    struct inode *root;              // Root directory

    // === Signal Info ===
    unsigned long pending_signals;   // Signals waiting to be delivered
    struct signal_handler *handlers; // Signal handler table

    // === Accounting ===
    unsigned long utime;             // Time spent in user mode
    unsigned long stime;             // Time spent in kernel mode
    unsigned long start_time;        // When process was created

    // === Relationships ===
    struct process_control_block *parent;
    struct list children;            // List of child processes
    struct list siblings;            // List of sibling processes
};
```

In Linux, this is the `task_struct` structure, defined in `include/linux/sched.h`. It's one of the largest structures in the kernel (~5KB).

```bash
# View process info via /proc
ls /proc/1234/
# cmdline   — command line arguments
# comm      — process name
# cwd       — symlink to current working directory
# environ   — environment variables
# exe       — symlink to executable
# fd/       — directory of open file descriptors
# maps      — memory mappings
# status    — human-readable status
# stat      — machine-readable statistics
# statm     — memory statistics
# task/     — threads

# Key info from status file
cat /proc/1234/status
# Name:    my_program
# State:   S (sleeping)
# Tgid:    1234          (thread group ID = PID)
# Pid:     1234
# PPid:    1200          (parent PID)
# Uid:     1000 1000 1000 1000
# VmPeak:  12345 kB      (peak virtual memory)
# VmRSS:   5678 kB       (resident set size — physical memory used)
# Threads: 4
```

---

## 2.4 Process States

A process goes through several states during its lifetime:

```
                    ┌──────────────────────────────────────────────────┐
                    │                                                  │
                    ▼                                                  │
┌──────┐     ┌──────────┐     ┌───────────┐                         │
│ NEW  │────→│  READY   │────→│  RUNNING  │──── exit() ────→ ┌──────────┐
│      │     │          │←────│           │                   │TERMINATED│
└──────┘     │ (in run  │ preempted     │                   │ (ZOMBIE) │
  fork()     │  queue)  │     │           │                   └──────────┘
             └──────────┘     └─────┬─────┘                      │
                  ↑                 │                             │
                  │                 │ I/O request                 │
                  │                 │ wait()                  parent
                  │                 │ sleep()                 calls
                  │                 ▼                         wait()
                  │           ┌───────────┐                      │
                  │           │  WAITING  │                      ▼
                  └───────────│ (BLOCKED) │                  REAPED
                  I/O done    │           │                (truly gone)
                  event       └───────────┘
                  occurred
                              ┌───────────┐
                              │  STOPPED  │  ← SIGSTOP / debugger
                              │           │  → SIGCONT to resume
                              └───────────┘
```

| State | Linux Code | Description |
|-------|-----------|-------------|
| **Running** | `R` | Currently executing on CPU |
| **Ready/Runnable** | `R` | Ready to run, waiting for CPU |
| **Sleeping (Interruptible)** | `S` | Waiting for event, can be woken by signals |
| **Sleeping (Uninterruptible)** | `D` | Waiting for I/O, CANNOT be interrupted (even by `kill -9`!) |
| **Stopped** | `T` | Stopped by signal (SIGSTOP) or debugger |
| **Zombie** | `Z` | Exited but parent hasn't called `wait()` yet |
| **Idle** | `I` | Kernel thread, idle |

```bash
# See process states
ps aux | head -5
# USER   PID  %CPU %MEM    VSZ   RSS TTY  STAT START TIME COMMAND
# root     1   0.0  0.1 167520 11428 ?    Ss   Jun01 0:03 /sbin/init
# root     2   0.0  0.0      0     0 ?    S    Jun01 0:00 [kthreadd]
#                                          ↑
#                                         STAT column shows state
# S  = Sleeping (interruptible)
# Ss = Session leader, sleeping
# R+ = Running, foreground process group
# D  = Uninterruptible sleep (waiting for disk I/O)
# Z  = Zombie
# T  = Stopped
```

---

## 2.5 Process Lifecycle: fork(), exec(), wait(), exit()

In Unix/Linux, every process is created by **cloning an existing process**. The only exception is PID 1 (init/systemd), which is created by the kernel during boot.

### fork() — Creating a Child Process

`fork()` creates an **exact copy** of the calling process:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    int x = 10;

    printf("Before fork. PID = %d\n", getpid());

    pid_t pid = fork();
    // At this point, there are TWO processes running!
    // Both continue from this exact line.

    if (pid < 0) {
        // fork() failed
        perror("fork failed");
        return 1;

    } else if (pid == 0) {
        // CHILD process (fork returns 0 to child)
        printf("CHILD:  PID = %d, Parent = %d, x = %d\n",
               getpid(), getppid(), x);
        x = 20;  // This only affects the child's copy!
        printf("CHILD:  Changed x to %d\n", x);

    } else {
        // PARENT process (fork returns child's PID to parent)
        printf("PARENT: PID = %d, Child = %d, x = %d\n",
               getpid(), pid, x);
        wait(NULL);  // Wait for child to finish
        printf("PARENT: x is still %d (unchanged by child)\n", x);
    }

    printf("Process %d exiting\n", getpid());
    return 0;
}

/* Output:
Before fork. PID = 1000
PARENT: PID = 1000, Child = 1001, x = 10
CHILD:  PID = 1001, Parent = 1000, x = 10
CHILD:  Changed x to 20
Process 1001 exiting
PARENT: x is still 10 (unchanged by child)
Process 1000 exiting
*/
```

> **Key insight**: After `fork()`, parent and child have **separate copies** of all memory. Changes in one don't affect the other. (In reality, Linux uses Copy-on-Write for efficiency — see Chapter 7.)

### exec() — Replacing the Process Image

`fork()` creates a copy. But usually, we want the child to run a **different program**. That's what `exec()` does — it replaces the current process's code, data, and stack with a new program.

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        // Child: replace myself with 'ls -la'
        printf("Child about to exec ls...\n");
        
        // execvp searches PATH for the program
        char *args[] = {"ls", "-la", "/tmp", NULL};
        execvp("ls", args);

        // If exec succeeds, this line NEVER executes!
        // We only get here if exec failed.
        perror("exec failed");
        _exit(1);

    } else {
        // Parent: wait for child to complete
        int status;
        waitpid(pid, &status, 0);

        if (WIFEXITED(status)) {
            printf("Child exited with code %d\n", WEXITSTATUS(status));
        } else if (WIFSIGNALED(status)) {
            printf("Child killed by signal %d\n", WTERMSIG(status));
        }
    }
    return 0;
}
```

### How a Shell Works

Now you understand how a shell (like bash) works:

```
shell process (bash, PID 100)
       │
       ├── User types: "ls -la"
       │
       ├── fork() → creates child (PID 101)
       │
       ├── Child (PID 101): exec("ls", ["-la"])
       │     │
       │     └── ls runs, prints output, exits
       │
       └── Parent (PID 100): wait() for child
             │
             └── Child done → print prompt again
```

```c
// mini_shell.c — A minimal shell implementation
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/wait.h>

#define MAX_LINE 1024
#define MAX_ARGS 64

int main() {
    char line[MAX_LINE];
    char *args[MAX_ARGS];

    while (1) {
        printf("myshell> ");
        fflush(stdout);

        if (!fgets(line, sizeof(line), stdin)) break;

        // Remove newline
        line[strcspn(line, "\n")] = '\0';

        // Handle built-in commands
        if (strcmp(line, "exit") == 0) break;
        if (strlen(line) == 0) continue;

        // Parse arguments (split by spaces)
        int argc = 0;
        char *token = strtok(line, " ");
        while (token && argc < MAX_ARGS - 1) {
            args[argc++] = token;
            token = strtok(NULL, " ");
        }
        args[argc] = NULL;

        // Fork + exec
        pid_t pid = fork();
        if (pid == 0) {
            execvp(args[0], args);
            perror("command not found");
            _exit(127);
        } else if (pid > 0) {
            int status;
            waitpid(pid, &status, 0);
        } else {
            perror("fork failed");
        }
    }

    printf("Goodbye!\n");
    return 0;
}
```

---

## 2.6 Zombie and Orphan Processes

### Zombie Processes

When a child process exits, it doesn't completely disappear. Its PCB remains in the process table with exit status information, waiting for the parent to call `wait()`. This is called a **zombie**:

```c
// Creating a zombie (DON'T do this in production!)
#include <stdio.h>
#include <unistd.h>

int main() {
    pid_t pid = fork();
    if (pid == 0) {
        printf("Child (PID %d) exiting...\n", getpid());
        return 0;  // Child exits immediately
    }

    // Parent does NOT call wait() — child becomes zombie!
    printf("Parent sleeping for 60 seconds. Check: ps aux | grep Z\n");
    sleep(60);
    // Child is a zombie for 60 seconds!

    return 0;
}
```

```bash
# Find zombies
ps aux | grep Z
# PID  STAT  COMMAND
# 1234  Z+   [my_program] <defunct>
```

### Preventing Zombies

```c
// Method 1: Call wait() in the parent
waitpid(-1, NULL, 0);  // Wait for any child

// Method 2: Use SIGCHLD handler
#include <signal.h>
void sigchld_handler(int sig) {
    while (waitpid(-1, NULL, WNOHANG) > 0);  // Reap all finished children
}
signal(SIGCHLD, sigchld_handler);

// Method 3: Ignore SIGCHLD (kernel auto-reaps)
signal(SIGCHLD, SIG_IGN);

// Method 4: Double fork (grandchild technique)
pid_t pid = fork();
if (pid == 0) {
    // First child
    pid_t pid2 = fork();
    if (pid2 == 0) {
        // Grandchild — does the real work
        // Its parent (first child) exits immediately,
        // so grandchild is adopted by init (PID 1),
        // which always calls wait()
        do_work();
        _exit(0);
    }
    _exit(0);  // First child exits immediately
}
wait(NULL);  // Parent only waits for first child (very brief)
```

### Orphan Processes

When a parent dies before its children, the children become **orphans**. The init process (PID 1) **adopts** all orphans and will `wait()` for them when they exit.

```c
pid_t pid = fork();
if (pid == 0) {
    // Child
    sleep(5);
    printf("My parent was %d, now it's %d\n", getppid(), getppid());
    // After parent exits, getppid() returns 1 (init) or the subreaper PID
} else {
    // Parent exits immediately
    printf("Parent exiting\n");
    exit(0);
}
```

---

## 2.7 Threads — Lightweight Processes

### What Is a Thread?

A **thread** is the smallest unit of execution within a process. Think of it as a separate flow of control that shares the same address space as other threads in the same process.

```
Single-threaded process:        Multi-threaded process:
┌──────────────────────┐       ┌──────────────────────────────┐
│ Code │ Data │ Files  │       │ Code │ Data │ Files (SHARED)  │
│                      │       │                              │
│  ┌────────┐          │       │  ┌────────┐ ┌────────┐ ┌────────┐
│  │Thread  │          │       │  │Thread 1│ │Thread 2│ │Thread 3│
│  │ Stack  │          │       │  │ Stack  │ │ Stack  │ │ Stack  │
│  │ Regs   │          │       │  │ Regs   │ │ Regs   │ │ Regs   │
│  │ PC     │          │       │  │ PC     │ │ PC     │ │ PC     │
│  └────────┘          │       │  └────────┘ └────────┘ └────────┘
└──────────────────────┘       └──────────────────────────────┘
```

### What Threads Share vs. What They Don't

| Shared (Process-level) | Per-Thread (Private) |
|------------------------|---------------------|
| Code (text segment) | Thread ID |
| Data (global variables) | Program Counter |
| Heap | Register set |
| Open file descriptors | Stack |
| Signal handlers | Signal mask |
| Working directory | errno |
| User/Group ID | Priority |

### Why Use Threads?

1. **Parallelism** — Use multiple CPU cores simultaneously
2. **Responsiveness** — Keep UI responsive while doing background work
3. **Efficiency** — Thread creation is faster than process creation; threads share memory (no copying)
4. **Simpler communication** — Threads share the same address space; no need for IPC

### Process vs Thread — When to Use Which?

| Use Processes When... | Use Threads When... |
|----------------------|---------------------|
| Need strong isolation (security) | Tasks share lots of data |
| One crash shouldn't affect others | Need fine-grained parallelism |
| Running different programs | CPU-bound work across cores |
| Language doesn't support threads well | I/O-bound concurrent operations |

---

## 2.8 POSIX Threads (pthreads)

### Creating Threads

```c
#include <stdio.h>
#include <pthread.h>
#include <unistd.h>

// Thread function — must take void* and return void*
void *worker(void *arg) {
    int id = *(int *)arg;
    printf("Thread %d starting (TID: %lu)\n", id, pthread_self());

    // Simulate work
    for (int i = 0; i < 5; i++) {
        printf("  Thread %d: iteration %d\n", id, i);
        usleep(100000);  // 100ms
    }

    printf("Thread %d finishing\n", id);
    
    // Return a result (must be heap-allocated or static)
    int *result = malloc(sizeof(int));
    *result = id * 100;
    return result;
}

int main() {
    pthread_t threads[3];
    int ids[3] = {1, 2, 3};

    // Create threads
    for (int i = 0; i < 3; i++) {
        int ret = pthread_create(&threads[i], NULL, worker, &ids[i]);
        if (ret != 0) {
            fprintf(stderr, "pthread_create failed: %d\n", ret);
            return 1;
        }
    }

    // Wait for all threads to finish and get results
    for (int i = 0; i < 3; i++) {
        void *result;
        pthread_join(threads[i], &result);
        printf("Thread %d returned: %d\n", ids[i], *(int *)result);
        free(result);
    }

    printf("All threads completed!\n");
    return 0;
}

// Compile: gcc -pthread thread_demo.c -o thread_demo
```

### Detached Threads

By default, threads are **joinable** (you must call `pthread_join`). **Detached** threads clean up automatically:

```c
// Method 1: Create detached
pthread_attr_t attr;
pthread_attr_init(&attr);
pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);
pthread_create(&thread, &attr, worker, arg);
pthread_attr_destroy(&attr);

// Method 2: Detach after creation
pthread_t thread;
pthread_create(&thread, NULL, worker, arg);
pthread_detach(thread);  // No need to join; resources freed on exit
```

### Thread-Specific Data (Thread-Local Storage)

```c
// Method 1: __thread keyword (GCC extension, simpler)
__thread int thread_local_counter = 0;

void *worker(void *arg) {
    thread_local_counter = *(int *)arg;  // Each thread has its own copy
    printf("My counter: %d\n", thread_local_counter);
    return NULL;
}

// Method 2: pthread_key (POSIX standard)
pthread_key_t key;

void destructor(void *data) {
    free(data);  // Called when thread exits
}

void init() {
    pthread_key_create(&key, destructor);
}

void *worker(void *arg) {
    int *my_data = malloc(sizeof(int));
    *my_data = 42;
    pthread_setspecific(key, my_data);
    
    // Later...
    int *data = pthread_getspecific(key);
    printf("My data: %d\n", *data);
    return NULL;
}
```

---

## 2.9 User-Level Threads vs Kernel-Level Threads

### User-Level Threads
Managed entirely by a user-space library. The kernel doesn't know about them.

```
User Space:
┌─────────────────────────────────────┐
│  Thread Library manages scheduling   │
│  ┌──────┐ ┌──────┐ ┌──────┐        │
│  │UT 1  │ │UT 2  │ │UT 3  │        │
│  └──┬───┘ └──┬───┘ └──┬───┘        │
│     └────────┴────────┘             │
│              │                       │
│    One kernel thread for all         │
├──────────────┼───────────────────────┤
│              ▼                       │
│  Kernel sees: 1 thread              │
└─────────────────────────────────────┘
```

**Pros**: Fast context switch (no system call needed), portable
**Cons**: If one thread blocks on I/O, ALL threads in the process block!

### Kernel-Level Threads
Each thread is managed by the kernel.

```
User Space:
┌─────────────────────────────────────┐
│  ┌──────┐ ┌──────┐ ┌──────┐        │
│  │KT 1  │ │KT 2  │ │KT 3  │        │
│  └──┬───┘ └──┬───┘ └──┬───┘        │
├─────┼────────┼────────┼─────────────┤
│     ▼        ▼        ▼             │
│  Kernel sees: 3 threads             │
│  Can schedule independently          │
│  Can run on different CPUs!          │
└─────────────────────────────────────┘
```

**Pros**: True parallelism, independent blocking
**Cons**: Slower creation and context switch (system call overhead)

### Threading Models

| Model | Description | Example |
|-------|-------------|---------|
| **Many-to-One** | Many user threads → 1 kernel thread | Green threads (old Java) |
| **One-to-One** | 1 user thread → 1 kernel thread | Linux pthreads, Windows |
| **Many-to-Many** | M user threads → N kernel threads | Solaris (historical) |

**Linux** uses the **One-to-One** model. Each pthread creates a corresponding kernel task (via the `clone()` system call).

---

## 2.10 Linux Implementation: clone() and task_struct

In Linux, threads and processes are both represented by `task_struct`. The difference is what they **share**:

```c
// fork() creates a new process (separate memory)
// Internally calls: clone(SIGCHLD, ...)

// pthread_create() creates a new thread (shared memory)
// Internally calls: clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | ...)

// The clone() flags determine what is shared:
#define CLONE_VM      0x00000100  // Share virtual memory
#define CLONE_FS      0x00000200  // Share filesystem info (cwd, root)
#define CLONE_FILES   0x00000400  // Share file descriptor table
#define CLONE_SIGHAND 0x00000800  // Share signal handlers
#define CLONE_THREAD  0x00010000  // Same thread group (share PID)
```

```bash
# View threads of a process
ps -T -p <PID>           # Show threads
ls /proc/<PID>/task/     # Each thread has a subdirectory
cat /proc/<PID>/status   # Shows thread count

# Using top to show threads
top -H -p <PID>
```

---

## 2.11 Exercises

### Conceptual Questions
1. What is the difference between a program and a process?
2. Explain the memory layout of a process. Why are stack and heap growing towards each other?
3. What is a zombie process? Why does it exist, and how do you prevent them?
4. What are the advantages of threads over processes? What are the disadvantages?
5. Explain the difference between user-level and kernel-level threads.

### Coding Exercises

**Exercise 1**: Write a program that creates 5 child processes. Each child should print its PID and sleep for its index number of seconds (child 0 sleeps 0s, child 1 sleeps 1s, etc.). The parent should wait for all children and report which child finished in what order.

**Exercise 2**: Write a program that creates 4 threads. Each thread should compute the sum of a quarter of an array (i.e., thread 0 sums elements 0 to N/4, thread 1 sums N/4 to N/2, etc.). The main thread should combine the partial sums to get the total.

**Exercise 3**: Create a producer-consumer program using threads:
- One producer thread generates random numbers and stores them in a shared buffer
- One consumer thread reads numbers from the buffer and prints them
- Handle synchronization so the consumer doesn't read empty buffers and the producer doesn't overflow

**Exercise 4**: Write a program that demonstrates the difference between `fork()` and threads:
- Create a global variable
- Fork a child that modifies the variable — show that the parent's copy is unchanged
- Create a thread that modifies the variable — show that the main thread sees the change

---

**Next Chapter**: [Chapter 3: CPU Scheduling →](./03_CPU_Scheduling.md)
