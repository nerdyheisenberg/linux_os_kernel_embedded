# 🏆 The Complete Masterclass: OS Concepts, Linux Kernel, Embedded Systems & RTOS

> **From Zero to King** — A 41-Chapter Deep Dive

---

## Table of Contents

| Part | Chapters | Topic |
|------|----------|-------|
| **I** | 1–10 | Operating System Fundamentals |
| **II** | 11–18 | Linux OS Deep Dive |
| **III** | 19–28 | Linux Kernel Internals |
| **IV** | 29–38 | Embedded Systems & RTOS |
| **V** | 39–40 | Integration & Advanced Topics |
| **VI** | 41 | Coding Questions — Do's & Don'ts |

---

# PART I: OPERATING SYSTEM FUNDAMENTALS

---

## Chapter 1: What Is an Operating System?

### 1.1 The Big Picture

An **Operating System (OS)** is a piece of software that sits between your hardware and your applications. It manages hardware resources and provides services to programs.

```mermaid
graph TD
    A[User Applications] --> B[System Libraries / API]
    B --> C[Operating System Kernel]
    C --> D[Hardware - CPU, RAM, Disk, I/O]
```

### 1.2 Why Do We Need an OS?

Without an OS, every program would need to:
- Directly manipulate hardware registers
- Manage its own memory allocation
- Handle scheduling if multiple tasks exist
- Implement its own file system

The OS **abstracts** all of this away.

### 1.3 Key Functions of an OS

| Function | Description |
|----------|-------------|
| **Process Management** | Creating, scheduling, and terminating processes |
| **Memory Management** | Allocating RAM, virtual memory, paging |
| **File System Management** | Organizing data on disks |
| **I/O Management** | Controlling peripherals (keyboard, display, network) |
| **Security & Protection** | Enforcing access control, user permissions |
| **Networking** | TCP/IP stack, sockets |

### 1.4 Types of Operating Systems

1. **Batch OS** — Jobs queued and executed sequentially (old mainframes)
2. **Time-Sharing OS** — CPU time divided among users (Unix)
3. **Real-Time OS (RTOS)** — Guaranteed response times (FreeRTOS, VxWorks)
4. **Distributed OS** — Multiple machines appear as one system
5. **Embedded OS** — Runs on resource-constrained devices (Zephyr, embedded Linux)

### 1.5 Kernel vs User Space

```
┌──────────────────────────────────────────────┐
│              USER SPACE                       │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐     │
│  │ App1 │  │ App2 │  │ App3 │  │Shell │     │
│  └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘     │
│     │         │         │         │          │
│─────┼─────────┼─────────┼─────────┼──────────│
│     ▼         ▼         ▼         ▼          │
│           SYSTEM CALL INTERFACE              │
│─────────────────────────────────────────────│
│              KERNEL SPACE                    │
│  ┌─────────────────────────────────────┐     │
│  │  Process Mgmt │ Memory │ VFS │ Net  │     │
│  └─────────────────────────────────────┘     │
│  ┌─────────────────────────────────────┐     │
│  │        Device Drivers               │     │
│  └─────────────────────────────────────┘     │
│              HARDWARE                        │
└──────────────────────────────────────────────┘
```

- **User Space**: Where applications run. They cannot directly access hardware.
- **Kernel Space**: The OS kernel runs here with full hardware access.
- **System Calls**: The bridge — applications request services from the kernel via system calls.

### 1.6 Monolithic vs Microkernel

| Feature | Monolithic | Microkernel |
|---------|-----------|-------------|
| **Design** | All services in kernel | Minimal kernel, services in user space |
| **Performance** | Faster (no context switch for services) | Slower (IPC overhead) |
| **Reliability** | One bug can crash everything | Isolated failures |
| **Examples** | Linux, FreeBSD | MINIX, QNX, L4 |

> [!NOTE]
> Linux is technically a **monolithic kernel with modular capabilities** — you can load/unload kernel modules at runtime.

---

## Chapter 2: Processes and Threads

### 2.1 What Is a Process?

A **process** is a program in execution. It includes:
- **Code** (text segment)
- **Data** (global variables)
- **Heap** (dynamically allocated memory)
- **Stack** (function call frames, local variables)
- **Process Control Block (PCB)** — metadata the OS tracks

### 2.2 Process Memory Layout

```
High Address ─────────────────────────
              │    Stack            │  ← Grows downward
              │    ↓                │
              │                    │
              │    ↑                │
              │    Heap             │  ← Grows upward
              ├────────────────────┤
              │    BSS (uninit)     │
              ├────────────────────┤
              │    Data (init)      │
              ├────────────────────┤
              │    Text (code)      │
Low Address  ─────────────────────────
```

### 2.3 Process States

```mermaid
stateDiagram-v2
    [*] --> New: Process Created
    New --> Ready: Admitted
    Ready --> Running: Scheduler Dispatch
    Running --> Ready: Preempted / Time Quantum Expired
    Running --> Waiting: I/O or Event Wait
    Waiting --> Ready: I/O Complete / Event
    Running --> Terminated: Exit
```

| State | Description |
|-------|-------------|
| **New** | Process is being created |
| **Ready** | Waiting to be assigned to CPU |
| **Running** | Instructions are being executed |
| **Waiting** | Waiting for I/O or event |
| **Terminated** | Process has finished execution |

### 2.4 Process Control Block (PCB)

The OS maintains a PCB for every process:

```c
// Conceptual PCB structure
struct pcb {
    int pid;                    // Process ID
    int state;                  // Current state
    int program_counter;        // Next instruction address
    int cpu_registers[16];      // Saved register values
    int priority;               // Scheduling priority
    struct memory_info *mem;    // Memory allocation info
    struct file_table *files;   // Open files
    struct pcb *parent;         // Parent process
};
```

### 2.5 Context Switching

When the CPU switches from one process to another:

1. Save the state (registers, PC) of the current process into its PCB
2. Load the state of the next process from its PCB
3. Jump to the new process's program counter

> [!IMPORTANT]
> Context switching is **overhead** — it takes time and no useful work is done during the switch. Typical cost: 1–10 microseconds on modern hardware.

### 2.6 Threads — Lightweight Processes

A **thread** is the smallest unit of execution within a process. Threads within the same process share:
- Code section
- Data section
- Open files
- Signals

But each thread has its own:
- Thread ID
- Program counter
- Register set
- Stack

```
Process
┌─────────────────────────────────────┐
│  Code │ Data │ Files (SHARED)       │
│                                     │
│  ┌────────┐ ┌────────┐ ┌────────┐  │
│  │Thread 1│ │Thread 2│ │Thread 3│  │
│  │ Stack  │ │ Stack  │ │ Stack  │  │
│  │ Regs   │ │ Regs   │ │ Regs   │  │
│  │ PC     │ │ PC     │ │ PC     │  │
│  └────────┘ └────────┘ └────────┘  │
└─────────────────────────────────────┘
```

### 2.7 User Threads vs Kernel Threads

| Feature | User Threads | Kernel Threads |
|---------|-------------|----------------|
| **Managed by** | User-space library | OS kernel |
| **Context switch** | Fast (no kernel involvement) | Slower (kernel involvement) |
| **Blocking** | One blocks all (if using many-to-one) | Independent blocking |
| **Examples** | Green threads, goroutines | pthreads on Linux |

### 2.8 Practical: Creating Processes and Threads in C (Linux)

```c
// fork_example.c — Creating a child process
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();

    if (pid < 0) {
        perror("fork failed");
        return 1;
    } else if (pid == 0) {
        // Child process
        printf("Child PID: %d, Parent PID: %d\n", getpid(), getppid());
    } else {
        // Parent process
        printf("Parent PID: %d, Child PID: %d\n", getpid(), pid);
        wait(NULL);  // Wait for child to finish
    }
    return 0;
}
```

```c
// thread_example.c — Creating threads with pthreads
#include <stdio.h>
#include <pthread.h>

void *thread_func(void *arg) {
    int id = *(int *)arg;
    printf("Thread %d running\n", id);
    return NULL;
}

int main() {
    pthread_t threads[3];
    int ids[3] = {1, 2, 3};

    for (int i = 0; i < 3; i++) {
        pthread_create(&threads[i], NULL, thread_func, &ids[i]);
    }
    for (int i = 0; i < 3; i++) {
        pthread_join(threads[i], NULL);
    }
    printf("All threads finished\n");
    return 0;
}
// Compile: gcc -pthread thread_example.c -o thread_example
```

---

## Chapter 3: CPU Scheduling

### 3.1 Why Scheduling?

When multiple processes are ready to run, the **scheduler** decides which one gets the CPU. Goals:
- **Maximize CPU utilization**
- **Maximize throughput** (processes completed per time unit)
- **Minimize turnaround time** (total time from submission to completion)
- **Minimize waiting time** (time spent in the ready queue)
- **Minimize response time** (time from request to first response)

### 3.2 Preemptive vs Non-Preemptive Scheduling

| Type | Description | Example |
|------|-------------|---------|
| **Non-Preemptive** | Process runs until it voluntarily yields or finishes | FCFS, SJF (non-preemptive) |
| **Preemptive** | OS can interrupt a running process to run another | Round Robin, SRTF, Priority |

### 3.3 Scheduling Algorithms

#### First Come First Served (FCFS)
```
Process  Burst Time  Arrival
P1       24          0
P2       3           0
P3       3           0

Gantt Chart:
|----P1----|P2|P3|
0         24 27 30

Average Waiting Time = (0 + 24 + 27) / 3 = 17
```
**Problem**: Convoy effect — short processes stuck behind long ones.

#### Shortest Job First (SJF)
```
Process  Burst Time
P1       6
P2       8
P3       7
P4       3

Order: P4 → P1 → P3 → P2
|P4|--P1--|--P3--|---P2---|
0  3     9     16       24

Average Waiting Time = (3 + 16 + 9 + 0) / 4 = 7
```
**Problem**: Starvation of long processes. Hard to predict burst time.

#### Round Robin (RR)
Each process gets a fixed **time quantum** (e.g., 4ms), then gets preempted.

```
Process  Burst Time  (Quantum = 4)
P1       24
P2       3
P3       3

|P1|P2|P3|P1|P1|P1|P1|P1|
0  4  7 10 14 18 22 26 30

Average Waiting Time = (6 + 4 + 7) / 3 = 5.67
```

#### Priority Scheduling
Each process has a priority. Lower number = higher priority (convention varies).

> [!WARNING]
> **Starvation** can occur — low-priority processes may never run. Solution: **Aging** — gradually increase priority of waiting processes.

#### Multilevel Feedback Queue (MLFQ)
Used by modern OSes (including Linux CFS). Multiple queues with different priorities:

```
Queue 0 (Highest Priority) ── RR with quantum 8ms
        │ (demote if uses full quantum)
Queue 1 ── RR with quantum 16ms
        │ (demote if uses full quantum)
Queue 2 (Lowest Priority) ── FCFS
```

### 3.4 Linux Completely Fair Scheduler (CFS)

Linux uses CFS since kernel 2.6.23. Key idea: **virtual runtime (vruntime)**.

- Each task tracks how much CPU time it has consumed (`vruntime`).
- The task with the **smallest vruntime** runs next.
- Tasks are stored in a **red-black tree** for O(log n) lookup.

```c
// Simplified CFS concept
struct task_struct {
    u64 vruntime;       // Virtual runtime
    int nice;           // Nice value (-20 to 19)
    int weight;         // Derived from nice value
    // ...
};

// vruntime increases slower for high-priority tasks
// vruntime increases faster for low-priority tasks
delta_vruntime = delta_exec * (NICE_0_WEIGHT / task->weight);
```

---

## Chapter 4: Process Synchronization

### 4.1 The Critical Section Problem

When multiple processes/threads access **shared data** concurrently, we can get **race conditions**.

```c
// RACE CONDITION EXAMPLE
// Two threads incrementing a shared counter
int counter = 0;  // Shared

// Thread 1                  // Thread 2
// load counter (0)          
//                           // load counter (0)
// increment (1)             
//                           // increment (1)
// store counter (1)         
//                           // store counter (1)
// Expected: 2, Got: 1 ← BUG!
```

### 4.2 Requirements for a Solution

1. **Mutual Exclusion** — Only one process in the critical section at a time.
2. **Progress** — If no process is in the critical section, a waiting process can enter.
3. **Bounded Waiting** — A process won't wait forever.

### 4.3 Mutex (Mutual Exclusion Lock)

```c
#include <pthread.h>

pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
int shared_counter = 0;

void *increment(void *arg) {
    for (int i = 0; i < 1000000; i++) {
        pthread_mutex_lock(&lock);      // Acquire lock
        shared_counter++;                // Critical section
        pthread_mutex_unlock(&lock);    // Release lock
    }
    return NULL;
}
```

### 4.4 Semaphores

A **semaphore** is an integer variable accessed via two atomic operations:

```c
// wait (P operation) — decrement
wait(S) {
    while (S <= 0); // busy wait (or block)
    S--;
}

// signal (V operation) — increment
signal(S) {
    S++;
}
```

- **Binary Semaphore** (value 0 or 1) — acts like a mutex
- **Counting Semaphore** — controls access to a resource with multiple instances

```c
#include <semaphore.h>

sem_t sem;
sem_init(&sem, 0, 3);  // Allow 3 concurrent accesses

// In each thread:
sem_wait(&sem);     // Decrement (block if 0)
// ... access resource ...
sem_post(&sem);     // Increment
```

### 4.5 Classic Synchronization Problems

#### Producer-Consumer (Bounded Buffer)

```c
#define BUFFER_SIZE 10

int buffer[BUFFER_SIZE];
int in = 0, out = 0;

sem_t empty, full;
pthread_mutex_t mutex;

void init() {
    sem_init(&empty, 0, BUFFER_SIZE);  // BUFFER_SIZE empty slots
    sem_init(&full, 0, 0);             // 0 full slots
    pthread_mutex_init(&mutex, NULL);
}

void *producer(void *arg) {
    int item;
    while (1) {
        item = produce_item();
        sem_wait(&empty);              // Wait for empty slot
        pthread_mutex_lock(&mutex);
        buffer[in] = item;
        in = (in + 1) % BUFFER_SIZE;
        pthread_mutex_unlock(&mutex);
        sem_post(&full);               // Signal item available
    }
}

void *consumer(void *arg) {
    int item;
    while (1) {
        sem_wait(&full);               // Wait for item
        pthread_mutex_lock(&mutex);
        item = buffer[out];
        out = (out + 1) % BUFFER_SIZE;
        pthread_mutex_unlock(&mutex);
        sem_post(&empty);             // Signal slot freed
        consume_item(item);
    }
}
```

#### Readers-Writers Problem

```c
int read_count = 0;
sem_t rw_mutex;          // Controls access to resource
pthread_mutex_t mutex;   // Controls access to read_count

void *reader(void *arg) {
    pthread_mutex_lock(&mutex);
    read_count++;
    if (read_count == 1)
        sem_wait(&rw_mutex);  // First reader locks out writers
    pthread_mutex_unlock(&mutex);

    // --- Reading (critical section) ---

    pthread_mutex_lock(&mutex);
    read_count--;
    if (read_count == 0)
        sem_post(&rw_mutex);  // Last reader lets writers in
    pthread_mutex_unlock(&mutex);
}

void *writer(void *arg) {
    sem_wait(&rw_mutex);
    // --- Writing (critical section) ---
    sem_post(&rw_mutex);
}
```

### 4.6 Condition Variables

Used when a thread needs to wait for a specific condition:

```c
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;
int data_ready = 0;

void *producer(void *arg) {
    pthread_mutex_lock(&mutex);
    data_ready = 1;
    pthread_cond_signal(&cond);     // Wake up one waiter
    pthread_mutex_unlock(&mutex);
    return NULL;
}

void *consumer(void *arg) {
    pthread_mutex_lock(&mutex);
    while (!data_ready) {
        pthread_cond_wait(&cond, &mutex);  // Atomically unlock + wait
    }
    // Process data
    pthread_mutex_unlock(&mutex);
    return NULL;
}
```

> [!TIP]
> Always use `while` (not `if`) around `pthread_cond_wait` to handle **spurious wakeups**.

---

## Chapter 5: Deadlocks

### 5.1 What Is a Deadlock?

A deadlock occurs when two or more processes are each waiting for the other to release a resource, so none can proceed.

```
Thread A                    Thread B
────────                    ────────
lock(mutex1)                lock(mutex2)
  ... trying lock(mutex2)    ... trying lock(mutex1)
  BLOCKED ←──────────────→   BLOCKED
  
  ☠️ DEADLOCK — Neither can proceed
```

### 5.2 Four Necessary Conditions (Coffman Conditions)

ALL four must hold simultaneously for a deadlock:

1. **Mutual Exclusion** — At least one resource is held non-sharably
2. **Hold and Wait** — A process holds one resource while waiting for another
3. **No Preemption** — Resources can't be forcibly taken
4. **Circular Wait** — A circular chain of processes, each waiting for the next

### 5.3 Deadlock Prevention

Break one of the four conditions:

| Condition | Prevention Strategy |
|-----------|-------------------|
| Mutual Exclusion | Make resources sharable (not always possible) |
| Hold and Wait | Request all resources at once before starting |
| No Preemption | Allow OS to preempt resources |
| Circular Wait | **Order resources** — always acquire in the same order |

**Best practical approach — Resource Ordering:**

```c
// WRONG — can deadlock
// Thread A: lock(mutex1); lock(mutex2);
// Thread B: lock(mutex2); lock(mutex1);

// CORRECT — consistent ordering
// Thread A: lock(mutex1); lock(mutex2);
// Thread B: lock(mutex1); lock(mutex2);  // Same order!
```

### 5.4 Deadlock Avoidance: Banker's Algorithm

The OS checks if granting a resource request keeps the system in a **safe state** (a sequence exists where all processes can finish).

```
Available: A=3, B=3, C=2

Process  Max      Allocation  Need
         A B C    A B C       A B C
P0       7 5 3    0 1 0       7 4 3
P1       3 2 2    2 0 0       1 2 2
P2       9 0 2    3 0 2       6 0 0
P3       2 2 2    2 1 1       0 1 1
P4       4 3 3    0 0 2       4 3 1

Safe sequence exists: <P1, P3, P4, P2, P0>
→ System is in a SAFE STATE
```

### 5.5 Deadlock Detection and Recovery

- **Detection**: Build a wait-for graph. If there's a cycle → deadlock.
- **Recovery**: Kill processes, preempt resources, or roll back.

---

## Chapter 6: Memory Management

### 6.1 Why Memory Management?

Programs need memory. The OS must:
- Allocate memory to processes
- Protect processes from each other
- Provide the illusion of more memory than physically available

### 6.2 Address Binding

```
Source Code          Compile Time         Load Time           Execution Time
──────────          ────────────         ─────────           ──────────────
variable x  ──→   offset 0x100  ──→   address 0x5100  ──→  translated by MMU
```

- **Compile time**: Absolute addresses (rare, used in embedded)
- **Load time**: Relocatable code bound when loaded
- **Execution time**: Address translation on each access (used in modern OSes)

### 6.3 Logical vs Physical Address

| Logical (Virtual) Address | Physical Address |
|---------------------------|------------------|
| Generated by CPU | Actual location in RAM |
| Seen by the process | Seen by the memory unit |
| Translated by MMU (Memory Management Unit) | |

### 6.4 Contiguous Memory Allocation

```
┌──────────────────────────────────┐
│           OS Kernel              │
├──────────────────────────────────┤
│     Process 1 (400KB)            │
├──────────────────────────────────┤
│     Free (200KB)                 │ ← External Fragmentation
├──────────────────────────────────┤
│     Process 2 (300KB)            │
├──────────────────────────────────┤
│     Free (100KB)                 │ ← Too small for new process
├──────────────────────────────────┤
│     Process 3 (500KB)            │
└──────────────────────────────────┘
```

**Allocation strategies:**
- **First Fit**: Allocate first hole big enough
- **Best Fit**: Allocate smallest hole big enough
- **Worst Fit**: Allocate largest hole

**Problem**: External fragmentation — total free memory is sufficient but not contiguous.

### 6.5 Paging

Divide physical memory into fixed-size **frames** and logical memory into same-size **pages**.

```
Logical Address Space          Physical Memory (Frames)
┌──────┐                       ┌──────┐
│Page 0│──────────────────────→│Frame 5│
├──────┤                       ├──────┤
│Page 1│──────────────┐        │Frame 1│
├──────┤              │        ├──────┤
│Page 2│────┐         │        │Frame 6│
├──────┤    │         │        ├──────┤
│Page 3│─┐  │         └──────→│Frame 2│
└──────┘ │  │                  ├──────┤
         │  └────────────────→│Frame 8│
         │                     ├──────┤
         └───────────────────→│Frame 3│
                               └──────┘

Page Table: [5, 2, 8, 3]
```

- **No external fragmentation**
- **Internal fragmentation**: Last page may not be completely filled
- Typical page size: 4KB

### 6.6 Page Table

```c
// Address translation
// Given: logical address = page_number | offset
// page_size = 4096 (4KB, so offset = 12 bits)

page_number = logical_address / page_size;
offset = logical_address % page_size;
physical_address = page_table[page_number] * page_size + offset;
```

### 6.7 Translation Lookaside Buffer (TLB)

Page table lookups are expensive (memory access for every address translation). The **TLB** is a fast hardware cache:

```
CPU → TLB (check if page# → frame# is cached)
  ├─ TLB Hit → frame# directly (fast!)
  └─ TLB Miss → Page Table lookup → update TLB
```

Typical TLB: 64–1024 entries, hit rate > 99%.

### 6.8 Segmentation

Divide memory into **variable-size segments** based on logical divisions:
- Code segment
- Stack segment
- Data segment
- Heap segment

Each segment has a base address and a limit:

```c
// Segment table entry
struct segment {
    uint32_t base;   // Starting physical address
    uint32_t limit;  // Length of segment
};

// Address translation
if (offset < segment_table[segment_number].limit)
    physical = segment_table[segment_number].base + offset;
else
    SEGMENTATION_FAULT;  // Illegal access!
```

---

## Chapter 7: Virtual Memory

### 7.1 The Core Idea

Virtual memory allows processes to use more memory than physically available by keeping only the active pages in RAM and the rest on disk.

```mermaid
graph LR
    A[Process Virtual Address Space<br/>e.g., 4GB] -->|Page Table| B[Physical RAM<br/>e.g., 1GB]
    A -->|Swap| C[Disk/Swap Space<br/>e.g., 8GB]
```

### 7.2 Demand Paging

Pages are loaded into memory **only when accessed** (lazy loading):

1. Process tries to access a page
2. If page is in memory → normal access
3. If page is **not** in memory → **Page Fault**
4. OS loads the page from disk into a free frame
5. Update page table
6. Restart the instruction

### 7.3 Page Fault Handling

```
CPU accesses page
       │
       ▼
  Page in memory? ──YES──→ Access the frame
       │
       NO (Page Fault!)
       │
       ▼
  Is there a free frame? ──YES──→ Load page from disk
       │                                    │
       NO                                   ▼
       │                           Update page table
       ▼                           Restart instruction
  Page Replacement
  (choose victim page)
       │
       ▼
  Write victim to disk (if dirty)
  Load new page
  Update page table
  Restart instruction
```

### 7.4 Page Replacement Algorithms

#### FIFO (First In First Out)
Replace the oldest page. Simple but can suffer from **Belady's anomaly** (more frames → more faults).

#### Optimal (OPT)
Replace the page that won't be used for the longest time. **Not implementable** (requires future knowledge) but used as a benchmark.

#### LRU (Least Recently Used)
Replace the page that hasn't been used for the longest time. Good performance, hard to implement exactly.

```
Reference string: 7, 0, 1, 2, 0, 3, 0, 4, 2, 3  (3 frames)

LRU:
  7 → [7, -, -]     fault
  0 → [7, 0, -]     fault
  1 → [7, 0, 1]     fault
  2 → [2, 0, 1]     fault (replace 7, least recent)
  0 → [2, 0, 1]     hit
  3 → [2, 0, 3]     fault (replace 1, least recent)
  0 → [2, 0, 3]     hit
  4 → [4, 0, 3]     fault (replace 2, least recent)
  2 → [4, 0, 2]     fault (replace 3, least recent)
  3 → [4, 3, 2]     fault (replace 0, least recent)

Total faults: 8
```

#### Clock Algorithm (Second Chance)
Approximation of LRU using a reference bit. Pages arranged in a circular buffer:
1. If reference bit = 0, replace this page.
2. If reference bit = 1, clear it and move to next page.

### 7.5 Thrashing

When a process doesn't have enough frames, it continuously page-faults → spends more time swapping than executing.

**Solution**: Working Set Model — track the set of pages a process actively uses and ensure it has enough frames for its working set.

### 7.6 Memory-Mapped Files (mmap)

```c
#include <sys/mman.h>
#include <fcntl.h>

int fd = open("data.bin", O_RDWR);
// Map file into virtual address space
char *data = mmap(NULL, file_size, PROT_READ | PROT_WRITE,
                  MAP_SHARED, fd, 0);

// Now access file as if it's memory!
data[0] = 'H';  // This writes to the file
data[1] = 'i';

munmap(data, file_size);
close(fd);
```

### 7.7 Copy-on-Write (COW)

When `fork()` creates a child, both parent and child share the same physical pages. Pages are only copied when one process tries to **write** to them.

```
Before write:
Parent Page Table ──→ Frame 7 ←── Child Page Table
                      (shared, read-only)

After parent writes:
Parent Page Table ──→ Frame 7 (original, now parent's copy)
Child Page Table  ──→ Frame 12 (new copy for child)
```

---

## Chapter 8: File Systems

### 8.1 What Is a File System?

A file system organizes data on storage devices. It provides:
- Naming and organization (directories, paths)
- Persistent storage
- Access control (permissions)
- Metadata (size, timestamps, ownership)

### 8.2 File System Structure

```
┌─────────────────────────────────────┐
│        Applications                 │
├─────────────────────────────────────┤
│   Virtual File System (VFS)         │ ← Abstraction layer
├─────────┬──────────┬────────────────┤
│  ext4   │  XFS     │  btrfs        │ ← File system implementations
├─────────┴──────────┴────────────────┤
│        Block I/O Layer              │
├─────────────────────────────────────┤
│        Device Drivers               │
├─────────────────────────────────────┤
│        Storage Devices              │
└─────────────────────────────────────┘
```

### 8.3 Inodes

An **inode** (index node) stores metadata about a file:

```c
struct inode {
    mode_t    mode;       // File type + permissions
    uid_t     uid;        // Owner
    gid_t     gid;        // Group
    off_t     size;       // File size in bytes
    time_t    atime;      // Last access time
    time_t    mtime;      // Last modification time
    time_t    ctime;      // Last status change time
    nlink_t   nlinks;     // Number of hard links
    blkcnt_t  blocks;     // Number of disk blocks
    uint32_t  direct[12]; // 12 direct block pointers
    uint32_t  indirect;   // Single indirect pointer
    uint32_t  dindirect;  // Double indirect pointer
    uint32_t  tindirect;  // Triple indirect pointer
};
```

> [!NOTE]
> The inode does NOT contain the file name! File names are stored in **directory entries** that map name → inode number.

### 8.4 File Allocation Methods

| Method | Description | Pros | Cons |
|--------|-------------|------|------|
| **Contiguous** | File occupies contiguous blocks | Fast sequential & random access | External fragmentation |
| **Linked** | Each block points to next | No fragmentation | Slow random access |
| **Indexed** | Inode holds block pointers | Fast random access | Index block overhead |
| **Extent-based** | Ranges of contiguous blocks | Efficient for large files | Used by ext4, XFS |

### 8.5 Journaling

Journals protect against corruption on crashes:

```
1. Write to Journal: "About to write data to block 1234"
2. Write data to block 1234
3. Mark journal entry as complete

If crash occurs:
- Before step 2: Replay journal entry
- During step 2: Replay journal entry
- After step 3: Clean, nothing to do
```

Types:
- **Write-ahead logging (WAL)**: Metadata + data journaled (ext3 data=journal)
- **Ordered mode**: Only metadata journaled, data written before metadata (ext4 default)
- **Writeback**: Only metadata journaled, data may be written after (fastest, least safe)

### 8.6 Linux File System Types

| File System | Features | Best For |
|------------|----------|----------|
| **ext4** | Journaling, extents, backwards compatible | General purpose |
| **XFS** | High performance, parallel I/O | Large files, databases |
| **btrfs** | COW, snapshots, checksums, RAID | Advanced features |
| **F2FS** | Flash-friendly | SSDs, eMMC |
| **tmpfs** | RAM-based | `/tmp`, `/run` |
| **procfs** | Virtual, kernel info | `/proc` |
| **sysfs** | Device/driver info | `/sys` |

### 8.7 Linux VFS (Virtual File System)

VFS provides a **common interface** so applications don't need to know which file system they're using:

```c
// Applications use the same calls regardless of file system:
int fd = open("/home/user/data.txt", O_RDONLY);  // Could be ext4
read(fd, buffer, size);                           // Could be NFS
close(fd);                                        // Could be tmpfs

// VFS routes to the correct file system implementation
```

---

## Chapter 9: I/O Systems

### 9.1 I/O Hardware Concepts

```
CPU ←──── System Bus ────→ Memory
               │
          I/O Controller
          ┌─────────┐
          │ Status   │ ← Device status register
          │ Command  │ ← Command register
          │ Data     │ ← Data register
          └─────────┘
               │
          I/O Device
```

### 9.2 I/O Techniques

#### Programmed I/O (Polling)
CPU continuously checks device status. **Wastes CPU cycles.**

```c
// Pseudo-code for polling
while (device_status_register != READY) {
    // Busy wait — CPU does nothing useful
}
write_to_data_register(data);
```

#### Interrupt-Driven I/O
Device interrupts CPU when ready. CPU is free to do other work.

```c
// CPU initiates I/O, then does other work
start_io_operation();
// ... CPU executes other tasks ...

// When device is ready, interrupt handler runs:
void interrupt_handler() {
    read_data_from_device();
    wake_up_waiting_process();
}
```

#### DMA (Direct Memory Access)
DMA controller transfers data directly between device and memory without CPU involvement.

```
1. CPU tells DMA: source, destination, byte count
2. DMA transfers data directly to/from memory
3. DMA interrupts CPU when done
4. CPU only involved at start and end
```

### 9.3 Disk Scheduling Algorithms

For traditional HDDs (not SSDs), the order of disk requests matters:

| Algorithm | Description |
|-----------|-------------|
| **FCFS** | First come, first served |
| **SSTF** | Shortest seek time first |
| **SCAN** | Elevator — move in one direction, then reverse |
| **C-SCAN** | Circular SCAN — one direction only, jump back |
| **LOOK** | Like SCAN but reverses at last request (not end of disk) |

> [!TIP]
> SSDs have no seek time, so disk scheduling is less important. Linux uses `noop` or `none` schedulers for SSDs.

---

## Chapter 10: Inter-Process Communication (IPC)

### 10.1 Why IPC?

Processes need to communicate and share data. Since each process has its own address space, we need special mechanisms.

### 10.2 IPC Mechanisms

```mermaid
graph TD
    A[IPC Mechanisms] --> B[Pipes]
    A --> C[Named Pipes - FIFOs]
    A --> D[Message Queues]
    A --> E[Shared Memory]
    A --> F[Sockets]
    A --> G[Signals]
    A --> H[Semaphores]
```

### 10.3 Pipes

Unidirectional communication between related processes:

```c
#include <unistd.h>
#include <stdio.h>
#include <string.h>

int main() {
    int pipefd[2];  // pipefd[0] = read end, pipefd[1] = write end
    pipe(pipefd);

    pid_t pid = fork();
    if (pid == 0) {
        // Child: read from pipe
        close(pipefd[1]);  // Close write end
        char buf[100];
        read(pipefd[0], buf, sizeof(buf));
        printf("Child received: %s\n", buf);
        close(pipefd[0]);
    } else {
        // Parent: write to pipe
        close(pipefd[0]);  // Close read end
        const char *msg = "Hello from parent!";
        write(pipefd[1], msg, strlen(msg) + 1);
        close(pipefd[1]);
    }
    return 0;
}
```

### 10.4 Named Pipes (FIFOs)

Like pipes but accessible by unrelated processes via a file system path:

```bash
# Terminal 1: Create and read from FIFO
mkfifo /tmp/myfifo
cat /tmp/myfifo

# Terminal 2: Write to FIFO
echo "Hello via FIFO" > /tmp/myfifo
```

### 10.5 Message Queues

Structured message passing:

```c
#include <sys/msg.h>

struct msgbuf {
    long mtype;       // Message type (must be > 0)
    char mtext[256];  // Message data
};

// Sender
int msqid = msgget(IPC_PRIVATE, 0666 | IPC_CREAT);
struct msgbuf msg = {.mtype = 1};
strcpy(msg.mtext, "Hello!");
msgsnd(msqid, &msg, sizeof(msg.mtext), 0);

// Receiver
struct msgbuf recv_msg;
msgrcv(msqid, &recv_msg, sizeof(recv_msg.mtext), 1, 0);
printf("Received: %s\n", recv_msg.mtext);
```

### 10.6 Shared Memory

Fastest IPC — processes map the same physical memory:

```c
#include <sys/shm.h>
#include <string.h>
#include <stdio.h>

// Process 1: Create and write
int shmid = shmget(IPC_PRIVATE, 4096, 0666 | IPC_CREAT);
char *data = (char *)shmat(shmid, NULL, 0);
strcpy(data, "Shared data here!");
// shmid must be communicated to Process 2

// Process 2: Attach and read
char *data = (char *)shmat(shmid, NULL, 0);
printf("Read: %s\n", data);
shmdt(data);
```

### 10.7 Sockets

Bidirectional communication, works across networks:

```c
// Server (TCP)
int server_fd = socket(AF_INET, SOCK_STREAM, 0);
struct sockaddr_in addr = {
    .sin_family = AF_INET,
    .sin_addr.s_addr = INADDR_ANY,
    .sin_port = htons(8080)
};
bind(server_fd, (struct sockaddr *)&addr, sizeof(addr));
listen(server_fd, 5);
int client_fd = accept(server_fd, NULL, NULL);
char buf[1024];
read(client_fd, buf, sizeof(buf));
write(client_fd, "ACK", 3);
```

### 10.8 Signals

Asynchronous notifications to processes:

```c
#include <signal.h>
#include <stdio.h>

void handler(int sig) {
    printf("Caught signal %d\n", sig);
}

int main() {
    signal(SIGINT, handler);    // Ctrl+C
    signal(SIGTERM, handler);   // kill command

    while (1) {
        pause();  // Wait for a signal
    }
}
```

Common signals:

| Signal | Number | Default Action | Description |
|--------|--------|---------------|-------------|
| SIGINT | 2 | Terminate | Ctrl+C |
| SIGKILL | 9 | Terminate | Cannot be caught! |
| SIGSEGV | 11 | Core dump | Segmentation fault |
| SIGTERM | 15 | Terminate | Polite kill |
| SIGSTOP | 19 | Stop | Cannot be caught! |
| SIGCHLD | 17 | Ignore | Child process stopped/exited |

---

# PART II: LINUX OS DEEP DIVE

---

## Chapter 11: Linux Architecture Overview

### 11.1 The Linux Ecosystem

```
┌──────────────────────────────────────────────────┐
│                  USER SPACE                       │
│  ┌──────────────────────────────────────────┐    │
│  │  User Applications (GUI, CLI, Daemons)    │    │
│  └──────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────┐    │
│  │  System Libraries (glibc, libpthread)     │    │
│  └──────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────┐    │
│  │  System Utilities (ls, cp, grep, systemd) │    │
│  └──────────────────────────────────────────┘    │
├──────────────────────────────────────────────────┤
│              SYSTEM CALL INTERFACE               │
├──────────────────────────────────────────────────┤
│                  KERNEL SPACE                     │
│  ┌──────┬──────┬──────┬──────┬──────┬──────┐    │
│  │Sched │ MM   │ VFS  │ Net  │ IPC  │ Arch │    │
│  └──────┴──────┴──────┴──────┴──────┴──────┘    │
│  ┌──────────────────────────────────────────┐    │
│  │         Device Drivers                    │    │
│  └──────────────────────────────────────────┘    │
├──────────────────────────────────────────────────┤
│                  HARDWARE                         │
│  CPU  │  RAM  │  Disk  │  NIC  │  GPU  │  USB   │
└──────────────────────────────────────────────────┘
```

### 11.2 The Linux Directory Hierarchy (FHS)

```
/
├── bin/        Essential user commands (ls, cp, cat)
├── boot/       Boot loader files (vmlinuz, initrd)
├── dev/        Device files (sda, tty, null)
├── etc/        System configuration files
├── home/       User home directories
├── lib/        Essential shared libraries
├── media/      Mount points for removable media
├── mnt/        Temporary mount points
├── opt/        Optional software packages
├── proc/       Virtual filesystem (kernel/process info)
├── root/       Root user's home directory
├── run/        Runtime variable data
├── sbin/       System binaries (fdisk, iptables)
├── sys/        Sysfs (device/driver information)
├── tmp/        Temporary files
├── usr/        Secondary hierarchy (usr/bin, usr/lib)
└── var/        Variable data (logs, mail, spool)
```

### 11.3 Everything Is a File

In Linux, almost everything is represented as a file:

| Type | Example | Description |
|------|---------|-------------|
| Regular file | `/etc/passwd` | Normal data file |
| Directory | `/home/` | Contains other files |
| Character device | `/dev/tty` | Sequential access (keyboard, serial) |
| Block device | `/dev/sda` | Random access (disk) |
| Named pipe | `/tmp/myfifo` | IPC |
| Socket | `/var/run/docker.sock` | Network/IPC |
| Symbolic link | `/usr/bin/python → python3` | Points to another file |

```bash
# Check file type
$ file /dev/sda
/dev/sda: block special (8/0)

$ file /dev/tty
/dev/tty: character special (5/0)

$ ls -l /dev/null
crw-rw-rw- 1 root root 1, 3 Jan  1 00:00 /dev/null
# 'c' = character device
# 'b' = block device
# 'l' = symbolic link
# 'p' = named pipe
# 's' = socket
```

### 11.4 Linux Permissions

```
-rwxr-xr-- 1 root staff 4096 Jan 1 00:00 script.sh
│└┬─┘└┬─┘└┬─┘
│ │    │    └── Others: read only
│ │    └─────── Group: read + execute
│ └──────────── Owner: read + write + execute
└────────────── File type (- = regular, d = directory)

Octal: 754
  Owner: 7 = rwx (4+2+1)
  Group: 5 = r-x (4+0+1)
  Other: 4 = r-- (4+0+0)
```

Special permissions:

| Permission | Bit | Effect on File | Effect on Directory |
|-----------|-----|---------------|-------------------|
| **SUID** | 4000 | Execute as file owner | No effect |
| **SGID** | 2000 | Execute as group owner | New files inherit group |
| **Sticky** | 1000 | No effect | Only owner can delete files |

```bash
chmod 4755 /usr/bin/passwd    # SUID: runs as root
chmod 2755 /shared/dir        # SGID: files inherit group
chmod 1777 /tmp               # Sticky: users can't delete others' files
```

---

## Chapter 12: Linux Boot Process

### 12.1 Boot Sequence Overview

```mermaid
graph TD
    A[Power On] --> B[BIOS/UEFI]
    B --> C[Bootloader - GRUB2]
    C --> D[Kernel Loading]
    D --> E[Kernel Initialization]
    E --> F["Init System (systemd / PID 1)"]
    F --> G[User Space Services]
    G --> H[Login Prompt / GUI]
```

### 12.2 Stage by Stage

#### Stage 1: BIOS/UEFI
- **BIOS** (Basic Input/Output System): Legacy firmware. Runs POST (Power-On Self Test), finds bootable device via MBR.
- **UEFI** (Unified Extensible Firmware Interface): Modern replacement. Reads EFI System Partition (ESP), supports GPT, Secure Boot.

#### Stage 2: Bootloader (GRUB2)
```
GRUB2 reads /boot/grub/grub.cfg
  ↓
Displays boot menu
  ↓
Loads kernel image (vmlinuz) into memory
Loads initial ramdisk (initrd/initramfs)
Passes kernel parameters (root=, quiet, splash)
  ↓
Jumps to kernel entry point
```

#### Stage 3: Kernel Initialization
```
1. Decompress kernel image
2. Initialize hardware (CPU, memory, interrupts)
3. Mount initramfs as temporary root filesystem
4. Load necessary drivers (storage, filesystem)
5. Mount real root filesystem
6. Execute /sbin/init (or systemd)
```

#### Stage 4: systemd (PID 1)

```bash
# systemd starts targets (groups of services)
multi-user.target
├── network.target
│   ├── NetworkManager.service
│   └── firewalld.service
├── sshd.service
├── crond.service
└── graphical.target (if desktop)
    └── display-manager.service
```

### 12.3 Key Boot Commands

```bash
# View boot log
journalctl -b                    # Current boot
journalctl -b -1                 # Previous boot
dmesg                            # Kernel ring buffer

# Kernel parameters
cat /proc/cmdline                # Current kernel parameters
# Example: BOOT_IMAGE=/vmlinuz-5.15.0 root=UUID=abc123 ro quiet splash

# GRUB configuration
cat /etc/default/grub            # GRUB defaults
update-grub                      # Regenerate grub.cfg
```

---

## Chapter 13: Linux Process Management

### 13.1 Process Creation: fork() + exec()

```c
// Every process in Linux is created by fork() + exec()
// Exception: PID 1 (init/systemd) is created by kernel

pid_t pid = fork();
if (pid == 0) {
    // Child process
    execvp("ls", (char *[]){"ls", "-la", NULL});
    // If exec succeeds, this line never executes
    perror("exec failed");
    _exit(1);
} else {
    // Parent process
    int status;
    waitpid(pid, &status, 0);
    if (WIFEXITED(status))
        printf("Child exited with code %d\n", WEXITSTATUS(status));
}
```

### 13.2 Process Hierarchy

```bash
$ pstree
systemd─┬─NetworkManager
        ├─sshd───sshd───bash───pstree
        ├─systemd-journal
        ├─systemd-logind
        └─crond
```

Every process has a parent. If a parent dies before its children, they become **orphans** adopted by PID 1.

### 13.3 Zombie Processes

A **zombie** is a process that has finished executing but its parent hasn't called `wait()`:

```bash
# Find zombies
ps aux | grep Z
# PID  STAT  COMMAND
# 1234  Z+   [defunct]
```

```c
// Creating a zombie (BAD!)
if (fork() == 0) {
    exit(0);  // Child exits immediately
}
sleep(60);     // Parent doesn't call wait() — child is zombie for 60s

// Preventing zombies
signal(SIGCHLD, SIG_IGN);  // Tell kernel to auto-reap children
// OR
while (waitpid(-1, NULL, WNOHANG) > 0);  // Non-blocking reap
```

### 13.4 Process States in Linux

```bash
$ ps aux
# STAT column meanings:
# R  Running / Runnable
# S  Sleeping (interruptible, waiting for event)
# D  Disk sleep (uninterruptible, waiting for I/O)
# Z  Zombie
# T  Stopped (by signal or debugger)
# I  Idle (kernel thread)
```

### 13.5 Process Management Commands

```bash
# View processes
ps aux                  # All processes, detailed
top                     # Real-time process monitor
htop                    # Better interactive monitor

# Process priority
nice -n 10 ./my_program      # Start with lower priority
renice -n -5 -p 1234         # Change priority of running process

# Signals
kill -SIGTERM 1234           # Graceful shutdown
kill -SIGKILL 1234           # Force kill (cannot be caught)
kill -SIGSTOP 1234           # Pause process
kill -SIGCONT 1234           # Resume paused process

# Background/foreground
./long_task &                # Run in background
jobs                         # List background jobs
fg %1                        # Bring job 1 to foreground
bg %1                        # Continue stopped job in background
```

### 13.6 /proc Filesystem

```bash
# Process info via /proc
ls /proc/1234/
├── cmdline    # Command line arguments
├── environ    # Environment variables
├── exe        # Symlink to executable
├── fd/        # Open file descriptors
├── maps       # Memory mappings
├── status     # Detailed status
├── stat       # Process statistics
└── cwd        # Current working directory

# Useful queries
cat /proc/1234/status | grep VmRSS   # Resident memory
cat /proc/1234/status | grep Threads  # Thread count
ls -la /proc/1234/fd                  # Open files
cat /proc/1234/maps                   # Memory map
```

---

## Chapter 14: Linux Memory Management

### 14.1 Physical vs Virtual Memory in Linux

```bash
# Check memory
free -h
#               total    used    free   shared  buff/cache  available
# Mem:          15Gi     4.2Gi   8.1Gi    312Mi      3.0Gi     10.9Gi
# Swap:         2.0Gi    0Bi     2.0Gi

# buff/cache: Memory used for file system caches (can be reclaimed)
# available: Memory available for new processes (free + reclaimable cache)
```

### 14.2 Memory Zones

```
Physical Memory Layout:
┌──────────────────────┐ High Address
│   ZONE_HIGHMEM       │ > 896MB (32-bit only)
├──────────────────────┤
│   ZONE_NORMAL        │ 16MB – 896MB
├──────────────────────┤
│   ZONE_DMA           │ 0 – 16MB (for legacy DMA)
└──────────────────────┘ Low Address

On 64-bit: No ZONE_HIGHMEM (entire memory directly addressable)
```

### 14.3 Page Cache

Linux aggressively caches disk data in unused RAM:

```bash
# The page cache is why Linux feels fast!
# First read of a file: slow (from disk)
# Second read: fast (from cache)

# Drop caches (for testing, not production!)
echo 3 > /proc/sys/vm/drop_caches  # Drop page cache + slab
```

### 14.4 OOM Killer

When the system runs out of memory, the **Out-Of-Memory (OOM) Killer** selects and kills a process:

```bash
# Check OOM score (higher = more likely to be killed)
cat /proc/1234/oom_score

# Protect a process from OOM killer
echo -1000 > /proc/1234/oom_score_adj  # Never kill this process

# View OOM kills in log
dmesg | grep -i "oom"
journalctl | grep "Out of memory"
```

### 14.5 Swap Space

```bash
# Check swap
swapon --show

# Create swap file
fallocate -l 4G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

# Swappiness (0-100, lower = prefer killing cache, higher = prefer swapping)
cat /proc/sys/vm/swappiness        # Default: 60
sysctl vm.swappiness=10            # Reduce swap usage
```

### 14.6 Memory Overcommit

Linux allows processes to allocate more virtual memory than physically available:

```bash
# Overcommit settings
cat /proc/sys/vm/overcommit_memory
# 0 = heuristic overcommit (default)
# 1 = always overcommit
# 2 = never overcommit (strict)
```

---

## Chapter 15: Linux File Systems In Depth

### 15.1 ext4 — The Default

```bash
# Create ext4 filesystem
mkfs.ext4 /dev/sdb1

# Tune parameters
tune2fs -l /dev/sdb1               # List filesystem parameters
tune2fs -c 30 /dev/sdb1            # Check after 30 mounts
tune2fs -i 90d /dev/sdb1           # Check every 90 days

# Check/repair
e2fsck -f /dev/sdb1                # Force check (unmounted only!)
```

**ext4 features:**
- **Extents**: Contiguous block ranges (vs individual block pointers in ext3)
- **Delayed allocation**: Batch writes for better layout
- **Journal checksums**: Detect corruption
- **Max file size**: 16 TiB
- **Max filesystem size**: 1 EiB

### 15.2 XFS — High Performance

```bash
mkfs.xfs /dev/sdb1
xfs_info /dev/sdb1          # Filesystem info
xfs_repair /dev/sdb1        # Repair
xfs_growfs /mountpoint      # Grow (online, no unmount needed!)
```

**XFS features:**
- Excellent parallel I/O performance
- Allocation groups for scalability
- Online defragmentation
- **Cannot shrink** (only grow)

### 15.3 btrfs — Next Generation

```bash
mkfs.btrfs /dev/sdb1

# Snapshots!
btrfs subvolume snapshot /mnt/data /mnt/data-snapshot

# RAID support built-in
mkfs.btrfs -d raid1 -m raid1 /dev/sdb1 /dev/sdc1

# Compression
mount -o compress=zstd /dev/sdb1 /mnt

# Send/receive (backup)
btrfs send /mnt/snapshot | btrfs receive /backup/
```

### 15.4 Mounting and fstab

```bash
# Manual mount
mount /dev/sdb1 /mnt/data
mount -t ext4 -o rw,noatime /dev/sdb1 /mnt/data

# Automatic mount via /etc/fstab
# <device>              <mountpoint>  <type>  <options>          <dump> <pass>
UUID=abc123-def456      /mnt/data     ext4    defaults,noatime   0      2
/dev/sdb1               /mnt/backup   xfs     defaults           0      0
tmpfs                   /tmp          tmpfs   size=2G            0      0
```

### 15.5 Useful File System Commands

```bash
# Disk usage
df -h                    # Filesystem disk space
du -sh /var/log           # Directory size
lsblk                    # Block device tree
blkid                    # Show UUIDs and types

# File system information
stat /path/to/file        # Detailed file info (inode, timestamps)
debugfs /dev/sdb1         # Interactive ext filesystem debugger
```

---

## Chapter 16: Linux Networking Stack

### 16.1 Network Stack Layers

```
┌──────────────────────────────────┐
│  Application (HTTP, SSH, DNS)    │  ← User space
├──────────────────────────────────┤
│  Socket API                      │  ← System call interface
├──────────────────────────────────┤
│  Transport (TCP, UDP)            │  ← Kernel space
├──────────────────────────────────┤
│  Network (IP, ICMP, ARP)         │
├──────────────────────────────────┤
│  Data Link (Ethernet, Wi-Fi)     │
├──────────────────────────────────┤
│  Physical (NIC, cable)           │  ← Hardware
└──────────────────────────────────┘
```

### 16.2 Network Configuration

```bash
# Modern commands (iproute2)
ip addr show                    # Show IP addresses
ip link set eth0 up             # Bring interface up
ip addr add 192.168.1.10/24 dev eth0
ip route show                   # Show routing table
ip route add default via 192.168.1.1

# DNS
cat /etc/resolv.conf            # DNS servers
systemd-resolve --status        # DNS status (systemd)

# Firewall (nftables / iptables)
iptables -L -n                  # List firewall rules
nft list ruleset                # nftables (modern)

# Diagnostics
ping 8.8.8.8                    # ICMP echo
traceroute google.com           # Route tracing
ss -tulnp                       # Socket statistics (replaces netstat)
tcpdump -i eth0 port 80         # Packet capture
```

### 16.3 Socket Programming Fundamentals

```c
// TCP Server
#include <sys/socket.h>
#include <netinet/in.h>
#include <string.h>
#include <unistd.h>
#include <stdio.h>

int main() {
    int server_fd = socket(AF_INET, SOCK_STREAM, 0);

    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = INADDR_ANY;
    addr.sin_port = htons(8080);

    bind(server_fd, (struct sockaddr *)&addr, sizeof(addr));
    listen(server_fd, 5);

    printf("Server listening on port 8080...\n");

    while (1) {
        int client_fd = accept(server_fd, NULL, NULL);
        char buf[1024];
        ssize_t n = read(client_fd, buf, sizeof(buf) - 1);
        buf[n] = '\0';
        printf("Received: %s\n", buf);

        const char *response = "HTTP/1.1 200 OK\r\nContent-Length: 5\r\n\r\nHello";
        write(client_fd, response, strlen(response));
        close(client_fd);
    }
    close(server_fd);
    return 0;
}
```

### 16.4 Network Namespaces

Linux can isolate network stacks (used by containers):

```bash
# Create network namespace
ip netns add myns
ip netns exec myns ip link show    # Only loopback exists!

# Create virtual ethernet pair
ip link add veth0 type veth peer name veth1
ip link set veth1 netns myns

# Configure
ip addr add 10.0.0.1/24 dev veth0
ip netns exec myns ip addr add 10.0.0.2/24 dev veth1
ip link set veth0 up
ip netns exec myns ip link set veth1 up

# Test
ping 10.0.0.2   # Works!
```

---

## Chapter 17: Systemd and Init Systems

### 17.1 What Is an Init System?

The init system is the first process (PID 1) started by the kernel. It:
- Starts all other services
- Manages the system lifecycle
- Handles orphan processes

### 17.2 systemd Architecture

```mermaid
graph TD
    A[systemd - PID 1] --> B[service units]
    A --> C[socket units]
    A --> D[timer units]
    A --> E[mount units]
    A --> F[target units]
    B --> G["sshd.service"]
    B --> H["nginx.service"]
    C --> I["sshd.socket"]
    D --> J["backup.timer"]
    F --> K["multi-user.target"]
    F --> L["graphical.target"]
```

### 17.3 systemd Commands

```bash
# Service management
systemctl start nginx              # Start a service
systemctl stop nginx               # Stop
systemctl restart nginx            # Restart
systemctl reload nginx             # Reload config (no restart)
systemctl status nginx             # Show status
systemctl enable nginx             # Start on boot
systemctl disable nginx            # Don't start on boot
systemctl is-active nginx          # Check if running
systemctl is-enabled nginx         # Check if enabled

# System targets (runlevels)
systemctl get-default              # Current default target
systemctl set-default graphical.target
systemctl isolate multi-user.target    # Switch to text mode

# Listing
systemctl list-units               # All loaded units
systemctl list-units --type=service --state=running
systemctl list-unit-files          # All installed units
systemctl list-dependencies nginx  # Dependency tree

# Logs
journalctl -u nginx                # Logs for nginx
journalctl -u nginx --since "1 hour ago"
journalctl -f                      # Follow (like tail -f)
journalctl -p err                  # Only errors
```

### 17.4 Writing a Custom systemd Service

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=appuser
Group=appgroup
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/myapp --config /etc/myapp/config.yaml
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal
# Security hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/myapp

[Install]
WantedBy=multi-user.target
```

```bash
# Deploy
systemctl daemon-reload            # Reload unit files
systemctl enable --now myapp       # Enable and start
```

### 17.5 systemd Timers (cron replacement)

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Daily Backup Timer

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target

# /etc/systemd/system/backup.service
[Unit]
Description=Daily Backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

---

## Chapter 18: Linux Security

### 18.1 User and Permission Model

```bash
# User management
useradd -m -s /bin/bash newuser    # Create user
passwd newuser                      # Set password
usermod -aG sudo newuser           # Add to sudo group
userdel -r olduser                 # Delete user and home

# Group management
groupadd developers
usermod -aG developers user1

# Sudo configuration
visudo                             # Edit /etc/sudoers safely
# user1 ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
```

### 18.2 Linux Capabilities

Instead of running as root, give a process specific capabilities:

```bash
# List capabilities
getpcaps 1234                                    # Process capabilities
getcap /usr/bin/ping                             # File capabilities

# Set capabilities
setcap cap_net_bind_service=+ep /usr/bin/myapp   # Allow binding to port < 1024
setcap cap_net_raw=+ep /usr/bin/ping             # Allow raw sockets
```

Key capabilities:

| Capability | Allows |
|-----------|--------|
| `CAP_NET_BIND_SERVICE` | Bind to privileged ports (< 1024) |
| `CAP_NET_RAW` | Use raw sockets |
| `CAP_SYS_ADMIN` | Many admin operations (avoid this!) |
| `CAP_DAC_OVERRIDE` | Bypass file permission checks |
| `CAP_SYS_PTRACE` | Trace processes with ptrace |

### 18.3 SELinux / AppArmor

#### SELinux (Security-Enhanced Linux)
```bash
# Modes
getenforce                    # Current mode (Enforcing/Permissive/Disabled)
setenforce 0                  # Set Permissive (temporary)

# Context
ls -Z /var/www/html/          # Show SELinux context
# -rw-r--r--. root root system_u:object_r:httpd_sys_content_t:s0 index.html

# Fix context
restorecon -Rv /var/www/html/
```

#### AppArmor (Ubuntu/SUSE default)
```bash
# Status
aa-status                     # Show profiles
aa-enforce /etc/apparmor.d/usr.sbin.nginx    # Enforce mode
aa-complain /etc/apparmor.d/usr.sbin.nginx   # Complain/learn mode
```

### 18.4 Namespaces and cgroups (Container Security Foundation)

```bash
# Namespaces provide isolation:
# PID namespace   — separate process trees
# NET namespace   — separate network stacks
# MNT namespace   — separate filesystem views
# UTS namespace   — separate hostnames
# IPC namespace   — separate IPC resources
# USER namespace  — separate user IDs

# cgroups limit resources:
# memory.max      — memory limit
# cpu.max         — CPU limit
# io.max          — I/O limit

# Example: Limit a process group
mkdir /sys/fs/cgroup/mygroup
echo "100M" > /sys/fs/cgroup/mygroup/memory.max
echo "50000 100000" > /sys/fs/cgroup/mygroup/cpu.max  # 50% CPU
echo $$ > /sys/fs/cgroup/mygroup/cgroup.procs
```

### 18.5 Firewall with nftables

```bash
# Basic nftables ruleset
nft add table inet filter
nft add chain inet filter input { type filter hook input priority 0 \; policy drop \; }
nft add chain inet filter forward { type filter hook forward priority 0 \; policy drop \; }
nft add chain inet filter output { type filter hook output priority 0 \; policy accept \; }

# Allow established connections
nft add rule inet filter input ct state established,related accept

# Allow SSH
nft add rule inet filter input tcp dport 22 accept

# Allow loopback
nft add rule inet filter input iif lo accept
```

---

# PART III: LINUX KERNEL INTERNALS

---

## Chapter 19: Kernel Architecture and Source Tree

### 19.1 Linux Kernel Source Layout

```
linux/
├── arch/           Architecture-specific code (x86, ARM, RISC-V)
│   ├── x86/
│   ├── arm/
│   └── arm64/
├── block/          Block I/O layer
├── crypto/         Cryptographic API
├── Documentation/  Kernel documentation
├── drivers/        Device drivers (largest directory!)
│   ├── char/       Character devices
│   ├── gpu/        GPU drivers
│   ├── net/        Network drivers
│   ├── usb/        USB drivers
│   └── ...
├── fs/             File system implementations
│   ├── ext4/
│   ├── xfs/
│   ├── btrfs/
│   └── proc/
├── include/        Kernel headers
├── init/           Kernel initialization (main.c → start_kernel())
├── ipc/            Inter-process communication
├── kernel/         Core kernel code (scheduler, signals, etc.)
├── lib/            Kernel library functions
├── mm/             Memory management
├── net/            Networking stack
│   ├── core/
│   ├── ipv4/
│   ├── ipv6/
│   └── ...
├── scripts/        Build scripts
├── security/       Security modules (SELinux, AppArmor)
├── sound/          Sound subsystem (ALSA)
├── tools/          User-space tools (perf, etc.)
├── Kconfig         Configuration system
├── Makefile        Build system
└── COPYING         License (GPLv2)
```

### 19.2 Kernel Configuration System

```bash
# Configuration methods
make menuconfig     # Terminal UI (ncurses)
make xconfig        # Qt-based GUI
make nconfig        # New terminal UI
make defconfig      # Default config for your architecture
make oldconfig      # Update existing .config for new kernel

# The .config file
grep CONFIG_SMP .config
# CONFIG_SMP=y           → compiled into kernel
# CONFIG_EXT4_FS=m       → compiled as module
# # CONFIG_XFS_FS is not set  → disabled
```

### 19.3 Key Kernel Concepts

| Concept | Description |
|---------|-------------|
| **Monolithic** | All core functionality in kernel space |
| **Modular** | Drivers/features can be loaded/unloaded at runtime |
| **Preemptible** | Kernel can be preempted (CONFIG_PREEMPT) |
| **SMP-safe** | Supports multiple CPUs |
| **GPL licensed** | Must share source of derived works |

---

## Chapter 20: Building the Linux Kernel

### 20.1 Step-by-Step Kernel Build

```bash
# 1. Get the source
git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
cd linux

# 2. Install build dependencies (Debian/Ubuntu)
sudo apt install build-essential libncurses-dev bison flex \
    libssl-dev libelf-dev bc dwarves

# 3. Configure
make defconfig                    # Start with defaults
make menuconfig                   # Customize

# 4. Build
make -j$(nproc)                   # Parallel build

# 5. Install modules
sudo make modules_install

# 6. Install kernel
sudo make install                 # Copies vmlinuz and updates GRUB

# 7. Update bootloader
sudo update-grub

# 8. Reboot
sudo reboot
```

### 20.2 Build Targets

```bash
make vmlinux          # Uncompressed kernel image
make bzImage          # Compressed kernel image (x86)
make modules          # Build all modules
make clean            # Remove most generated files
make mrproper         # Remove all generated files + .config
make headers_install  # Install sanitized kernel headers
```

### 20.3 Cross-Compilation

```bash
# Build for ARM64 on x86_64 host
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-
make defconfig
make -j$(nproc)
```

---

## Chapter 21: Kernel Modules

### 21.1 What Are Kernel Modules?

Kernel modules are pieces of code that can be loaded into the kernel at runtime. They extend kernel functionality without rebooting.

### 21.2 Hello World Kernel Module

```c
// hello.c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/kernel.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Your Name");
MODULE_DESCRIPTION("Hello World Kernel Module");
MODULE_VERSION("1.0");

static int __init hello_init(void) {
    printk(KERN_INFO "Hello, Kernel World!\n");
    return 0;  // 0 = success
}

static void __exit hello_exit(void) {
    printk(KERN_INFO "Goodbye, Kernel World!\n");
}

module_init(hello_init);
module_exit(hello_exit);
```

```makefile
# Makefile
obj-m += hello.o

KDIR := /lib/modules/$(shell uname -r)/build

all:
	make -C $(KDIR) M=$(PWD) modules

clean:
	make -C $(KDIR) M=$(PWD) clean
```

```bash
# Build and test
make
sudo insmod hello.ko     # Load module
lsmod | grep hello        # Verify it's loaded
dmesg | tail              # See "Hello, Kernel World!"
sudo rmmod hello          # Unload module
dmesg | tail              # See "Goodbye, Kernel World!"
```

### 21.3 Module Parameters

```c
#include <linux/moduleparam.h>

static int count = 1;
static char *name = "World";

module_param(count, int, 0644);    // Permissions for /sys/module/xxx/parameters/
MODULE_PARM_DESC(count, "Number of greetings");

module_param(name, charp, 0644);
MODULE_PARM_DESC(name, "Name to greet");

static int __init hello_init(void) {
    for (int i = 0; i < count; i++)
        printk(KERN_INFO "Hello, %s!\n", name);
    return 0;
}
```

```bash
sudo insmod hello.ko count=3 name="Linux"
# Output: Hello, Linux! (3 times)

# Parameters visible in sysfs
cat /sys/module/hello/parameters/count    # 3
cat /sys/module/hello/parameters/name     # Linux
```

### 21.4 Module Management Commands

```bash
insmod module.ko          # Load module (no dependency resolution)
modprobe module_name      # Load module + dependencies
rmmod module              # Unload module
modprobe -r module_name   # Unload module + unused dependencies
lsmod                     # List loaded modules
modinfo module.ko         # Show module info
depmod                    # Rebuild module dependency database
```

---

## Chapter 22: System Calls

### 22.1 What Is a System Call?

A system call is the interface between user space and kernel space. When a user program needs a kernel service (file I/O, memory allocation, process creation), it makes a system call.

```
User program           glibc wrapper          Kernel
──────────              ─────────────          ──────
write(fd, buf, n) ──→  set registers    ──→   sys_write()
                        syscall instruction    (kernel function)
                                               │
                   ←── return value    ←──────┘
```

### 22.2 System Call Mechanism (x86-64)

```
1. User program calls glibc wrapper (e.g., write())
2. glibc puts syscall number in RAX register
3. Arguments in registers: RDI, RSI, RDX, R10, R8, R9
4. Execute 'syscall' instruction
5. CPU switches to kernel mode
6. Kernel looks up syscall table: sys_call_table[RAX]
7. Executes the kernel function
8. Returns result in RAX
9. 'sysret' instruction returns to user mode
```

### 22.3 Common System Calls

| Category | System Call | Description |
|----------|-----------|-------------|
| **Process** | `fork()` | Create child process |
| | `exec()` | Replace process image |
| | `wait()` | Wait for child |
| | `exit()` | Terminate process |
| **File** | `open()` | Open file |
| | `read()` | Read from file descriptor |
| | `write()` | Write to file descriptor |
| | `close()` | Close file descriptor |
| | `stat()` | Get file status |
| **Memory** | `mmap()` | Map memory |
| | `brk()` | Change data segment size |
| | `munmap()` | Unmap memory |
| **Network** | `socket()` | Create socket |
| | `bind()` | Bind address to socket |
| | `connect()` | Connect to remote |
| | `accept()` | Accept connection |

### 22.4 Tracing System Calls

```bash
# Trace all system calls of a program
strace ls -la

# Trace specific calls
strace -e trace=open,read,write ls

# Trace a running process
strace -p 1234

# Count system calls
strace -c ls
# % time     seconds  usecs/call     calls    errors syscall
# ------ ----------- ----------- --------- --------- ----------------
#  32.11    0.000051           5         9           mmap
#  18.87    0.000030           4         7           mprotect
#  12.58    0.000020           3         6           close
#   ...
```

### 22.5 Adding a Custom System Call (Educational)

```c
// In kernel source: kernel/my_syscall.c
#include <linux/kernel.h>
#include <linux/syscalls.h>

SYSCALL_DEFINE1(my_hello, const char __user *, name)
{
    char kname[256];
    if (copy_from_user(kname, name, sizeof(kname)))
        return -EFAULT;
    kname[sizeof(kname) - 1] = '\0';
    printk(KERN_INFO "Hello from syscall: %s\n", kname);
    return 0;
}
```

> [!WARNING]
> Adding custom system calls is for learning only. In practice, use ioctls, netlink, or virtual filesystems for new kernel-user interfaces.

---

## Chapter 23: Kernel Data Structures

### 23.1 Linked Lists (list_head)

The kernel uses an **intrusive linked list** — the list node is embedded inside the data structure:

```c
#include <linux/list.h>

struct my_data {
    int value;
    char name[32];
    struct list_head list;  // Embedded list node
};

// Initialize list head
LIST_HEAD(my_list);

// Add elements
struct my_data *item = kmalloc(sizeof(*item), GFP_KERNEL);
item->value = 42;
strcpy(item->name, "test");
list_add(&item->list, &my_list);        // Add to head
list_add_tail(&item->list, &my_list);   // Add to tail

// Iterate
struct my_data *entry;
list_for_each_entry(entry, &my_list, list) {
    printk("Value: %d, Name: %s\n", entry->value, entry->name);
}

// Safe iteration (allows deletion during iteration)
struct my_data *tmp;
list_for_each_entry_safe(entry, tmp, &my_list, list) {
    if (entry->value == 42) {
        list_del(&entry->list);
        kfree(entry);
    }
}
```

### 23.2 Red-Black Trees (rbtree)

Used by CFS scheduler, memory management, etc.:

```c
#include <linux/rbtree.h>

struct my_node {
    struct rb_node node;  // Embedded RB tree node
    int key;
    char *data;
};

struct rb_root my_tree = RB_ROOT;

// Insert
int my_insert(struct rb_root *root, struct my_node *new) {
    struct rb_node **link = &root->rb_node;
    struct rb_node *parent = NULL;

    while (*link) {
        parent = *link;
        struct my_node *entry = rb_entry(parent, struct my_node, node);

        if (new->key < entry->key)
            link = &(*link)->rb_left;
        else if (new->key > entry->key)
            link = &(*link)->rb_right;
        else
            return -EEXIST;
    }
    rb_link_node(&new->node, parent, link);
    rb_insert_color(&new->node, root);
    return 0;
}

// Search
struct my_node *my_search(struct rb_root *root, int key) {
    struct rb_node *node = root->rb_node;
    while (node) {
        struct my_node *entry = rb_entry(node, struct my_node, node);
        if (key < entry->key)
            node = node->rb_left;
        else if (key > entry->key)
            node = node->rb_right;
        else
            return entry;
    }
    return NULL;
}
```

### 23.3 Hash Tables

```c
#include <linux/hashtable.h>

// Define hash table with 2^10 = 1024 buckets
DEFINE_HASHTABLE(my_ht, 10);

struct my_entry {
    int key;
    char data[64];
    struct hlist_node hash;
};

// Add
struct my_entry *e = kmalloc(sizeof(*e), GFP_KERNEL);
e->key = 42;
hash_add(my_ht, &e->hash, e->key);

// Lookup
struct my_entry *found;
hash_for_each_possible(my_ht, found, hash, 42) {
    if (found->key == 42)
        printk("Found: %s\n", found->data);
}

// Delete
hash_del(&e->hash);
kfree(e);
```

### 23.4 Kernel Queues (kfifo)

```c
#include <linux/kfifo.h>

// Static FIFO for 256 bytes
DEFINE_KFIFO(my_fifo, unsigned char, 256);

// Enqueue
unsigned char data[] = "Hello";
kfifo_in(&my_fifo, data, sizeof(data));

// Dequeue
unsigned char out[256];
int len = kfifo_out(&my_fifo, out, sizeof(out));
```

---

## Chapter 24: Kernel Synchronization

### 24.1 Why Kernel Synchronization Is Hard

- **SMP**: Multiple CPUs accessing shared data simultaneously
- **Preemption**: Kernel can be preempted (CONFIG_PREEMPT)
- **Interrupts**: Can occur at any time, accessing shared data

### 24.2 Atomic Operations

```c
#include <linux/atomic.h>

atomic_t counter = ATOMIC_INIT(0);

atomic_inc(&counter);              // counter++
atomic_dec(&counter);              // counter--
atomic_add(5, &counter);          // counter += 5
int val = atomic_read(&counter);   // Read value
atomic_set(&counter, 10);         // Set value

// Test and set
if (atomic_dec_and_test(&counter)) {
    // counter reached zero
}
```

### 24.3 Spinlocks

For short critical sections (don't sleep while holding!):

```c
#include <linux/spinlock.h>

DEFINE_SPINLOCK(my_lock);

// Basic usage
spin_lock(&my_lock);
// Critical section (must be quick, no sleeping!)
spin_unlock(&my_lock);

// In interrupt context
unsigned long flags;
spin_lock_irqsave(&my_lock, flags);    // Disable interrupts + lock
// Critical section
spin_unlock_irqrestore(&my_lock, flags);  // Restore interrupts + unlock
```

### 24.4 Mutexes (Sleeping Locks)

For longer critical sections where sleeping is OK:

```c
#include <linux/mutex.h>

DEFINE_MUTEX(my_mutex);

mutex_lock(&my_mutex);         // Blocks if held (can sleep)
// Critical section (sleeping is OK here)
mutex_unlock(&my_mutex);

// Try lock (non-blocking)
if (mutex_trylock(&my_mutex)) {
    // Got the lock
    mutex_unlock(&my_mutex);
}
```

### 24.5 Read-Write Locks

Multiple readers allowed, exclusive writer:

```c
#include <linux/rwlock.h>

DEFINE_RWLOCK(my_rwlock);

// Reader
read_lock(&my_rwlock);
// Read shared data
read_unlock(&my_rwlock);

// Writer
write_lock(&my_rwlock);
// Modify shared data
write_unlock(&my_rwlock);
```

### 24.6 RCU (Read-Copy-Update)

High-performance synchronization for read-mostly data:

```c
#include <linux/rcupdate.h>

struct my_data {
    int value;
    struct rcu_head rcu;
};

struct my_data __rcu *global_ptr;

// Reader (very fast, no locks!)
rcu_read_lock();
struct my_data *p = rcu_dereference(global_ptr);
use(p->value);  // Safe to read
rcu_read_unlock();

// Writer (allocate new, swap pointer, free old after grace period)
struct my_data *new = kmalloc(sizeof(*new), GFP_KERNEL);
new->value = 42;
struct my_data *old = rcu_dereference_protected(global_ptr, 
                          lockdep_is_held(&update_lock));
rcu_assign_pointer(global_ptr, new);
synchronize_rcu();  // Wait for all readers to finish
kfree(old);
```

### 24.7 Choosing the Right Lock

```
Need to protect shared data?
│
├─ From interrupt context?
│   └─ YES → spinlock_irqsave
│
├─ Very short critical section (< microseconds)?
│   └─ YES → spinlock
│
├─ Need to sleep in critical section?
│   └─ YES → mutex
│
├─ Read-mostly workload?
│   ├─ Can tolerate stale reads briefly? → RCU
│   └─ Need strict consistency? → rwlock or rwsem
│
└─ Simple counter?
    └─ atomic operations
```

---

## Chapter 25: Kernel Memory Management

### 25.1 Kernel Memory Allocators

```mermaid
graph TD
    A[Kernel Memory Request] --> B{Size?}
    B -->|Small, fixed| C["Slab Allocator<br/>(kmem_cache)"]
    B -->|Variable, < page| D["kmalloc()"]
    B -->|Full pages| E["Buddy Allocator<br/>(__get_free_pages)"]
    B -->|Large, virtual| F["vmalloc()"]
    D --> C
```

### 25.2 kmalloc / kfree

```c
#include <linux/slab.h>

// Allocate kernel memory (physically contiguous)
void *ptr = kmalloc(size, GFP_KERNEL);   // Can sleep
void *ptr = kmalloc(size, GFP_ATOMIC);   // Cannot sleep (interrupt context)

// Zero-initialized
void *ptr = kzalloc(size, GFP_KERNEL);

// Free
kfree(ptr);

// GFP flags:
// GFP_KERNEL  - Normal allocation, can sleep
// GFP_ATOMIC  - Cannot sleep (interrupt/spinlock context)
// GFP_DMA     - Memory suitable for DMA (< 16MB on x86)
// GFP_USER    - Allocation for user space
```

### 25.3 Slab Allocator

For frequent allocations of same-size objects:

```c
#include <linux/slab.h>

// Create a cache for your data structure
struct kmem_cache *my_cache;

my_cache = kmem_cache_create("my_objects",       // Name
                              sizeof(struct my_data), // Size
                              0,                      // Alignment
                              SLAB_HWCACHE_ALIGN,    // Flags
                              NULL);                  // Constructor

// Allocate from cache
struct my_data *obj = kmem_cache_alloc(my_cache, GFP_KERNEL);

// Free back to cache
kmem_cache_free(my_cache, obj);

// Destroy cache (when module unloads)
kmem_cache_destroy(my_cache);
```

```bash
# View slab caches
cat /proc/slabinfo
# or
slabtop
```

### 25.4 vmalloc

For large allocations that don't need to be physically contiguous:

```c
#include <linux/vmalloc.h>

void *ptr = vmalloc(1024 * 1024);  // 1MB, virtually contiguous
// Slower than kmalloc, but handles large sizes
vfree(ptr);
```

### 25.5 Buddy Allocator

Manages physical page frames. Allocates in power-of-2 pages:

```bash
# View buddy allocator status
cat /proc/buddyinfo
# Node 0, zone   Normal    123   87   45   23   12    6    3    1    0    0    0
#                          2^0  2^1  2^2  2^3  2^4  2^5  2^6  2^7  2^8  2^9  2^10
#                          4K   8K   16K  32K  64K  128K 256K 512K 1M   2M   4M
```

### 25.6 Per-CPU Variables

Avoid cache line bouncing on SMP systems:

```c
#include <linux/percpu.h>

// Define per-CPU variable
DEFINE_PER_CPU(int, my_counter);

// Access (must disable preemption)
get_cpu();  // Disable preemption, return CPU number
this_cpu_inc(my_counter);
int val = this_cpu_read(my_counter);
put_cpu();  // Re-enable preemption
```

---

## Chapter 26: Device Drivers

### 26.1 Types of Devices

| Type | Description | Example | Access Pattern |
|------|-------------|---------|----------------|
| **Character** | Sequential access, byte stream | Serial port, keyboard | read/write |
| **Block** | Random access, fixed-size blocks | Hard drive, SSD | read/write at offset |
| **Network** | Packet-based | Ethernet, Wi-Fi | send/receive packets |

### 26.2 Character Device Driver

```c
#include <linux/module.h>
#include <linux/fs.h>
#include <linux/cdev.h>
#include <linux/uaccess.h>

#define DEVICE_NAME "mychardev"
#define BUF_SIZE 1024

static dev_t dev_num;
static struct cdev my_cdev;
static struct class *my_class;
static char device_buffer[BUF_SIZE];
static int buffer_len = 0;

static int dev_open(struct inode *inode, struct file *file) {
    printk(KERN_INFO "Device opened\n");
    return 0;
}

static int dev_release(struct inode *inode, struct file *file) {
    printk(KERN_INFO "Device closed\n");
    return 0;
}

static ssize_t dev_read(struct file *file, char __user *buf,
                         size_t count, loff_t *offset) {
    int bytes_to_read = min((int)count, buffer_len - (int)*offset);
    if (bytes_to_read <= 0)
        return 0;
    if (copy_to_user(buf, device_buffer + *offset, bytes_to_read))
        return -EFAULT;
    *offset += bytes_to_read;
    return bytes_to_read;
}

static ssize_t dev_write(struct file *file, const char __user *buf,
                          size_t count, loff_t *offset) {
    int bytes_to_write = min((int)count, BUF_SIZE - 1);
    if (copy_from_user(device_buffer, buf, bytes_to_write))
        return -EFAULT;
    device_buffer[bytes_to_write] = '\0';
    buffer_len = bytes_to_write;
    return bytes_to_write;
}

static const struct file_operations fops = {
    .owner = THIS_MODULE,
    .open = dev_open,
    .release = dev_release,
    .read = dev_read,
    .write = dev_write,
};

static int __init mydev_init(void) {
    // Allocate device number
    alloc_chrdev_region(&dev_num, 0, 1, DEVICE_NAME);

    // Initialize and add cdev
    cdev_init(&my_cdev, &fops);
    cdev_add(&my_cdev, dev_num, 1);

    // Create device class and device node
    my_class = class_create(DEVICE_NAME);
    device_create(my_class, NULL, dev_num, NULL, DEVICE_NAME);

    printk(KERN_INFO "mychardev registered: major=%d\n", MAJOR(dev_num));
    return 0;
}

static void __exit mydev_exit(void) {
    device_destroy(my_class, dev_num);
    class_destroy(my_class);
    cdev_del(&my_cdev);
    unregister_chrdev_region(dev_num, 1);
    printk(KERN_INFO "mychardev unregistered\n");
}

module_init(mydev_init);
module_exit(mydev_exit);
MODULE_LICENSE("GPL");
```

```bash
# Test the driver
sudo insmod mychardev.ko
echo "Hello Driver" | sudo tee /dev/mychardev
sudo cat /dev/mychardev    # Output: Hello Driver
sudo rmmod mychardev
```

### 26.3 Device Tree (Embedded Linux)

On embedded platforms, hardware is described in Device Trees:

```dts
// device-tree snippet
/ {
    my_device@0x40000000 {
        compatible = "mycompany,mydevice";
        reg = <0x40000000 0x1000>;       // Base address, size
        interrupts = <0 45 4>;           // Interrupt spec
        clocks = <&clk_peripheral>;
        status = "okay";
    };
};
```

### 26.4 Platform Drivers

```c
#include <linux/platform_device.h>
#include <linux/of.h>

static int my_probe(struct platform_device *pdev) {
    struct resource *res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    void __iomem *base = devm_ioremap_resource(&pdev->dev, res);
    if (IS_ERR(base))
        return PTR_ERR(base);

    int irq = platform_get_irq(pdev, 0);
    printk(KERN_INFO "Device probed! Base: %p, IRQ: %d\n", base, irq);
    return 0;
}

static int my_remove(struct platform_device *pdev) {
    printk(KERN_INFO "Device removed\n");
    return 0;
}

static const struct of_device_id my_of_match[] = {
    { .compatible = "mycompany,mydevice" },
    { }
};
MODULE_DEVICE_TABLE(of, my_of_match);

static struct platform_driver my_driver = {
    .probe = my_probe,
    .remove = my_remove,
    .driver = {
        .name = "mydevice",
        .of_match_table = my_of_match,
    },
};
module_platform_driver(my_driver);
MODULE_LICENSE("GPL");
```

---

## Chapter 27: Interrupt Handling

### 27.1 What Are Interrupts?

Interrupts are signals from hardware (or software) that tell the CPU to stop what it's doing and handle an event.

```
                    ┌─────────┐
Keyboard press ──→  │         │
Timer tick     ──→  │   CPU   │ ──→ Interrupt Handler
Network packet ──→  │         │     (ISR)
Disk I/O done  ──→  │         │
                    └─────────┘
```

### 27.2 Interrupt Types

| Type | Source | Example |
|------|--------|---------|
| **Hardware (IRQ)** | External devices | Keyboard, timer, network card |
| **Software (Exception)** | CPU instruction | Division by zero, page fault |
| **System call** | User program | `int 0x80` or `syscall` instruction |

### 27.3 Top Half and Bottom Half

Interrupt handlers should be **fast**. Split work into two parts:

```
Interrupt occurs
       │
       ▼
  ┌─────────────┐
  │  TOP HALF   │  ← Runs immediately, interrupts disabled
  │  (fast!)    │     Acknowledge hardware, save data
  └──────┬──────┘
         │ Schedule deferred work
         ▼
  ┌─────────────┐
  │ BOTTOM HALF │  ← Runs later, interrupts enabled
  │  (slow OK)  │     Process data, wake up processes
  └─────────────┘
```

Bottom half mechanisms:
- **Softirqs** — Static, high-performance, per-CPU (network, block)
- **Tasklets** — Dynamic, built on softirqs, simpler API
- **Workqueues** — Runs in process context (can sleep!)
- **Threaded IRQs** — IRQ handler runs as a kernel thread

### 27.4 Registering an Interrupt Handler

```c
#include <linux/interrupt.h>

static irqreturn_t my_irq_handler(int irq, void *dev_id) {
    // Top half — keep it fast!
    unsigned int status = readl(base + STATUS_REG);

    if (!(status & MY_DEVICE_IRQ))
        return IRQ_NONE;  // Not our interrupt

    // Acknowledge interrupt
    writel(status, base + STATUS_REG);

    // Schedule bottom half
    tasklet_schedule(&my_tasklet);

    return IRQ_HANDLED;
}

// In probe function:
int ret = request_irq(irq, my_irq_handler,
                       IRQF_SHARED,        // Shared IRQ line
                       "mydevice",         // Name in /proc/interrupts
                       dev_id);            // Cookie for shared IRQs

// In remove function:
free_irq(irq, dev_id);
```

### 27.5 Tasklets (Bottom Half)

```c
static void my_tasklet_func(unsigned long data) {
    // This runs in softirq context (cannot sleep!)
    // Process the data saved by top half
    process_received_data();
}

DECLARE_TASKLET(my_tasklet, my_tasklet_func, 0);

// In interrupt handler:
tasklet_schedule(&my_tasklet);
```

### 27.6 Workqueues (Bottom Half That Can Sleep)

```c
static void my_work_func(struct work_struct *work) {
    // This runs in process context — CAN sleep!
    kmalloc(size, GFP_KERNEL);  // OK to sleep
    msleep(100);                 // OK to sleep
}

DECLARE_WORK(my_work, my_work_func);

// In interrupt handler:
schedule_work(&my_work);  // Schedule on system workqueue
```

### 27.7 Viewing Interrupts

```bash
cat /proc/interrupts
#            CPU0       CPU1
#   0:         45          0   IO-APIC   2-edge      timer
#   1:        142          0   IO-APIC   1-edge      i8042 (keyboard)
#   8:          1          0   IO-APIC   8-edge      rtc0
#  14:          0          0   IO-APIC  14-edge      ata_piix
#  19:      28451          0   IO-APIC  19-fasteoi   ehci_hcd, nvidia
```

---

## Chapter 28: Kernel Debugging

### 28.1 printk — The Kernel's printf

```c
// Log levels (KERN_EMERG = 0, KERN_DEBUG = 7)
printk(KERN_EMERG   "Emergency: %s\n", msg);    // System is unusable
printk(KERN_ALERT   "Alert: %s\n", msg);         // Action must be taken
printk(KERN_CRIT    "Critical: %s\n", msg);      // Critical conditions
printk(KERN_ERR     "Error: %s\n", msg);         // Error conditions
printk(KERN_WARNING "Warning: %s\n", msg);       // Warning conditions
printk(KERN_NOTICE  "Notice: %s\n", msg);        // Normal but significant
printk(KERN_INFO    "Info: %s\n", msg);           // Informational
printk(KERN_DEBUG   "Debug: %s\n", msg);         // Debug-level messages

// Better alternatives:
pr_info("Info message\n");
pr_err("Error message\n");
pr_debug("Debug message\n");                      // Compiled out unless DEBUG

// Device-specific (includes device name):
dev_info(&pdev->dev, "Device initialized\n");
dev_err(&pdev->dev, "Failed to initialize: %d\n", ret);
```

### 28.2 Dynamic Debug

```bash
# Enable debug messages at runtime (no recompile!)
echo 'module my_module +p' > /sys/kernel/debug/dynamic_debug/control
echo 'file drivers/net/my_driver.c +p' > /sys/kernel/debug/dynamic_debug/control
echo 'func my_function +p' > /sys/kernel/debug/dynamic_debug/control

# View all dynamic debug points
cat /sys/kernel/debug/dynamic_debug/control
```

### 28.3 KGDB (Kernel Debugger)

```bash
# Boot with KGDB enabled
# Add to kernel command line: kgdboc=ttyS0,115200 kgdbwait

# From another machine:
gdb vmlinux
(gdb) target remote /dev/ttyS0
(gdb) break my_function
(gdb) continue
```

### 28.4 ftrace — Function Tracer

```bash
# Enable function tracing
echo function > /sys/kernel/debug/tracing/current_tracer
echo 1 > /sys/kernel/debug/tracing/tracing_on

# Trace specific functions
echo 'sys_open' > /sys/kernel/debug/tracing/set_ftrace_filter

# View trace
cat /sys/kernel/debug/tracing/trace

# Function graph tracer (shows call tree)
echo function_graph > /sys/kernel/debug/tracing/current_tracer
```

### 28.5 perf — Performance Analysis

```bash
# Record CPU samples
perf record -g ./my_program
perf report

# System-wide profiling
perf top

# Trace specific events
perf trace -e 'syscalls:sys_enter_write' -p 1234

# Hardware performance counters
perf stat ./my_program
# Performance counter stats:
#     1,234,567  instructions
#       345,678  cache-misses
#        12.34   msec task-clock
```

### 28.6 Kernel Oops and Panic

```
// A kernel Oops looks like:
BUG: unable to handle page fault for address: 0xdeadbeef
Oops: 0000 [#1] SMP
CPU: 0 PID: 1234 Comm: my_program Not tainted 5.15.0
RIP: 0010:my_buggy_function+0x42/0x100 [my_module]
RSP: 0018:ffffc90000123456
RAX: 0000000000000000 RBX: dead000000000100
...
Call Trace:
 calling_function+0x30/0x50 [my_module]
 sys_ioctl+0x55/0xa0
 do_syscall_64+0x33/0x80
 entry_SYSCALL_64_after_hwframe+0x44/0xae
```

```bash
# Decode oops with addr2line
addr2line -e my_module.ko 0x42
# → /path/to/source.c:42

# Or use scripts/decode_stacktrace.sh from kernel source
```

---

# PART IV: EMBEDDED SYSTEMS & RTOS

---

## Chapter 29: Introduction to Embedded Systems

### 29.1 What Is an Embedded System?

An embedded system is a **computer system designed for a specific function** within a larger system. Unlike general-purpose computers, they are:
- **Dedicated**: Perform one function or a set of closely related functions
- **Resource-constrained**: Limited CPU, memory, power
- **Real-time**: Must respond within defined time constraints
- **Reliable**: Must run continuously without crashes

### 29.2 Examples Everywhere

| Domain | Examples |
|--------|---------|
| **Consumer** | Smart TV, washing machine, microwave, thermostat |
| **Automotive** | Engine control unit (ECU), ABS, infotainment |
| **Medical** | Pacemaker, insulin pump, MRI controller |
| **Industrial** | PLC, robotic arm controller, SCADA |
| **Aerospace** | Flight controller, satellite systems |
| **IoT** | Smart sensors, wearables, smart home |

### 29.3 Embedded System Architecture

```
┌─────────────────────────────────────────────┐
│                SOFTWARE                      │
│  ┌────────┐  ┌──────────┐  ┌────────────┐  │
│  │App Code│  │RTOS/Bare │  │  Drivers   │  │
│  │        │  │  Metal   │  │            │  │
│  └────────┘  └──────────┘  └────────────┘  │
├─────────────────────────────────────────────┤
│              HARDWARE                        │
│  ┌───────────────────────────────────────┐  │
│  │  Microcontroller / Microprocessor     │  │
│  │  ┌─────┐ ┌─────┐ ┌──────┐ ┌──────┐  │  │
│  │  │ CPU │ │ RAM │ │Flash │ │Periph│  │  │
│  │  └─────┘ └─────┘ └──────┘ └──────┘  │  │
│  └───────────────────────────────────────┘  │
│  ┌─────┐ ┌──────┐ ┌─────┐ ┌──────────┐   │
│  │UART │ │ SPI  │ │ I2C │ │   ADC    │   │
│  └─────┘ └──────┘ └─────┘ └──────────┘   │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌─────────┐  │
│  │ GPIO │ │Timer │ │ PWM  │ │Ethernet │  │
│  └──────┘ └──────┘ └──────┘ └─────────┘  │
└─────────────────────────────────────────────┘
```

### 29.4 Development Workflow

```mermaid
graph LR
    A[Write Code<br/>on Host PC] --> B[Cross-Compile<br/>for Target]
    B --> C[Flash/Download<br/>to Target]
    C --> D[Debug<br/>via JTAG/SWD]
    D --> E[Test on<br/>Real Hardware]
    E -->|Bug Found| A
```

### 29.5 Bare Metal vs RTOS vs Embedded Linux

| Feature | Bare Metal | RTOS | Embedded Linux |
|---------|-----------|------|----------------|
| **Complexity** | Simple | Medium | High |
| **RAM Required** | < 1KB | 4KB–256KB | > 4MB |
| **Flash Required** | < 16KB | 32KB–1MB | > 8MB |
| **Boot Time** | Instant | < 10ms | Seconds |
| **Multitasking** | Manual (super-loop) | Preemptive/cooperative | Full |
| **File System** | None | Optional (FatFS) | Full (ext4, etc.) |
| **Networking** | None/minimal | lwIP, basic | Full TCP/IP |
| **Debugging** | JTAG, printf | JTAG, RTOS-aware | GDB, strace, full |
| **Use Case** | Simple sensors | Motor control, IoT | Routers, cameras |

---

## Chapter 30: Microcontrollers vs Microprocessors

### 30.1 Key Differences

```
Microcontroller (MCU)              Microprocessor (MPU)
┌──────────────────────┐           ┌──────────────────────┐
│  ┌─────┐  ┌───────┐ │           │  ┌─────┐             │
│  │ CPU │  │ Flash │ │           │  │ CPU │             │
│  └─────┘  │(64KB- │ │           │  │(GHz)│             │
│  ┌─────┐  │ 2MB)  │ │           │  └─────┘             │
│  │ RAM │  └───────┘ │           │  ┌─────┐             │
│  │(SRAM│  ┌───────┐ │           │  │Cache│             │
│  │ 4KB-│  │Periph.│ │           │  │(L1, │             │
│  │512KB)  │UART   │ │           │  │L2)  │             │
│  └─────┘  │SPI    │ │           │  └─────┘             │
│  ┌─────┐  │I2C    │ │           │                      │
│  │ ADC │  │GPIO   │ │           │  Needs external:     │
│  └─────┘  │Timer  │ │           │  RAM, Flash, Periph. │
│  ┌─────┐  └───────┘ │           │                      │
│  │ DAC │             │           │                      │
│  └─────┘             │           │                      │
└──────────────────────┘           └──────────────────────┘
 All-in-one chip!                   Just the processor
```

### 30.2 Common Microcontroller Families

| Family | Architecture | Speed | RAM | Flash | Use Case |
|--------|-------------|-------|-----|-------|----------|
| **ATmega328** (Arduino) | AVR 8-bit | 16 MHz | 2 KB | 32 KB | Hobby, education |
| **STM32F4** | ARM Cortex-M4 | 168 MHz | 192 KB | 1 MB | Industrial, drones |
| **ESP32** | Xtensa/RISC-V | 240 MHz | 520 KB | 4 MB+ | IoT, Wi-Fi/BLE |
| **nRF52** | ARM Cortex-M4 | 64 MHz | 256 KB | 1 MB | BLE, wearables |
| **STM32H7** | ARM Cortex-M7 | 480 MHz | 1 MB | 2 MB | HMI, audio, motor |
| **RP2040** (Pico) | ARM Cortex-M0+ | 133 MHz | 264 KB | 2 MB | Education, hobby |

### 30.3 ARM Cortex Processor Profiles

```
ARM Cortex Family
├── Cortex-A (Application)    ← Phones, tablets, embedded Linux
│   ├── A53, A55 (efficiency)
│   ├── A72, A76 (performance)
│   └── A78, X2 (high-end)
│
├── Cortex-R (Real-time)      ← Automotive, industrial safety
│   ├── R5 (dual-core, lockstep)
│   └── R52 (virtualization)
│
└── Cortex-M (Microcontroller) ← Embedded, IoT, sensors
    ├── M0/M0+ (ultra-low-power, simple)
    ├── M3 (baseline, no FPU)
    ├── M4 (DSP + FPU)
    ├── M7 (high-performance, dual-issue)
    └── M33 (security: TrustZone)
```

### 30.4 Registers and Memory-Mapped I/O

In embedded systems, peripherals are controlled by reading/writing specific memory addresses:

```c
// Memory-mapped I/O example (STM32)
// GPIO Port A base address: 0x40020000

#define GPIOA_BASE    0x40020000
#define GPIOA_MODER   (*(volatile uint32_t *)(GPIOA_BASE + 0x00))  // Mode register
#define GPIOA_ODR     (*(volatile uint32_t *)(GPIOA_BASE + 0x14))  // Output data register
#define GPIOA_IDR     (*(volatile uint32_t *)(GPIOA_BASE + 0x10))  // Input data register

// Set pin 5 as output
GPIOA_MODER &= ~(0x3 << 10);   // Clear bits 10-11
GPIOA_MODER |=  (0x1 << 10);   // Set bit 10 (01 = output mode)

// Toggle pin 5 (LED)
GPIOA_ODR ^= (1 << 5);

// Read pin 0 (button)
if (GPIOA_IDR & (1 << 0)) {
    // Button pressed
}
```

> [!IMPORTANT]
> The `volatile` keyword is **critical** in embedded programming. It tells the compiler that the value can change at any time (by hardware), so it must always read from memory, never from a cached register value.

### 30.5 The Super-Loop (Bare Metal Architecture)

```c
int main(void) {
    // 1. Initialize hardware
    system_clock_init();
    gpio_init();
    uart_init(115200);
    adc_init();
    timer_init();

    // 2. Super-loop
    while (1) {
        read_sensors();
        process_data();
        update_outputs();
        handle_communication();
        // No OS, no task switching — everything runs sequentially
    }
}

// Interrupts handle time-critical events
void TIM2_IRQHandler(void) {
    // Timer interrupt — runs every 1ms
    millisecond_tick++;
    clear_timer_interrupt();
}
```

---

## Chapter 31: Serial Communication — UART, SPI, I2C

### 31.1 Overview of Serial Protocols

```
┌─────────────────────────────────────────────────────────┐
│              Serial Communication Protocols              │
├────────────┬────────────┬────────────┬──────────────────┤
│    UART    │    SPI     │    I2C     │    Others         │
│ Async      │ Sync       │ Sync       │ CAN, LIN, RS485  │
│ Point-to-  │ Master-    │ Multi-     │ 1-Wire, Ethernet  │
│ Point      │ Slave      │ Master     │ USB               │
│ 2 wires    │ 4+ wires   │ 2 wires   │                   │
│ 9600-      │ 1-100 MHz  │ 100kHz-   │                   │
│ 3Mbaud     │            │ 3.4MHz    │                   │
└────────────┴────────────┴────────────┴──────────────────┘
```

### 31.2 UART (Universal Asynchronous Receiver/Transmitter)

```
Device A                              Device B
┌──────────┐     TX ──────────→ RX   ┌──────────┐
│          │     RX ←────────── TX   │          │
│   UART   │     GND ─────────── GND │   UART   │
└──────────┘                         └──────────┘

UART Frame:
┌─────┬────┬────┬────┬────┬────┬────┬────┬────┬───────┬─────┐
│Start│ D0 │ D1 │ D2 │ D3 │ D4 │ D5 │ D6 │ D7 │Parity│Stop │
│ (0) │    │    │    │    │    │    │    │    │(opt) │ (1) │
└─────┴────┴────┴────┴────┴────┴────┴────┴────┴───────┴─────┘
  ↑                                                      ↑
  Start bit (logic 0)                           Stop bit (logic 1)
```

**UART Configuration (9600 8N1):**
- Baud rate: 9600 bps (bits per second)
- Data bits: 8
- Parity: None
- Stop bits: 1

```c
// STM32 UART initialization (HAL)
UART_HandleTypeDef huart2;

void uart_init(void) {
    huart2.Instance = USART2;
    huart2.Init.BaudRate = 115200;
    huart2.Init.WordLength = UART_WORDLENGTH_8B;
    huart2.Init.StopBits = UART_STOPBITS_1;
    huart2.Init.Parity = UART_PARITY_NONE;
    huart2.Init.Mode = UART_MODE_TX_RX;
    huart2.Init.HwFlowCtl = UART_HWCONTROL_NONE;
    HAL_UART_Init(&huart2);
}

// Transmit
char msg[] = "Hello UART!\r\n";
HAL_UART_Transmit(&huart2, (uint8_t *)msg, strlen(msg), HAL_MAX_DELAY);

// Receive (blocking)
uint8_t rx_buf[10];
HAL_UART_Receive(&huart2, rx_buf, 10, 1000);  // 1 second timeout

// Receive (interrupt-driven)
HAL_UART_Receive_IT(&huart2, rx_buf, 1);  // Receive 1 byte via interrupt

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart) {
    // Called when byte received
    process_byte(rx_buf[0]);
    HAL_UART_Receive_IT(huart, rx_buf, 1);  // Re-arm for next byte
}
```

```c
// Bare-metal UART (register level)
#define USART2_BASE  0x40004400
#define USART2_SR    (*(volatile uint32_t *)(USART2_BASE + 0x00))
#define USART2_DR    (*(volatile uint32_t *)(USART2_BASE + 0x04))
#define USART2_BRR   (*(volatile uint32_t *)(USART2_BASE + 0x08))
#define USART2_CR1   (*(volatile uint32_t *)(USART2_BASE + 0x0C))

void uart_send_byte(uint8_t byte) {
    while (!(USART2_SR & (1 << 7)));   // Wait until TX empty
    USART2_DR = byte;
}

uint8_t uart_receive_byte(void) {
    while (!(USART2_SR & (1 << 5)));   // Wait until RX not empty
    return (uint8_t)USART2_DR;
}

void uart_send_string(const char *str) {
    while (*str) {
        uart_send_byte(*str++);
    }
}
```

### 31.3 SPI (Serial Peripheral Interface)

```
                      Master
                  ┌──────────┐
         SCLK ───│──────────│──→ All Slaves
         MOSI ───│──────────│──→ (Master Out Slave In)
         MISO ←──│──────────│─── (Master In Slave Out)
         SS0  ───│──────────│──→ Slave 0 (active low)
         SS1  ───│──────────│──→ Slave 1
                  └──────────┘

SPI Timing (Mode 0: CPOL=0, CPHA=0):
          ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐
SCLK ─────┘  └──┘  └──┘  └──┘  └──┘  └──┘  └──┘  └──┘  └──
MOSI ═══╤═D7═╤═D6═╤═D5═╤═D4═╤═D3═╤═D2═╤═D1═╤═D0═╤═══════
MISO ═══╤═D7═╤═D6═╤═D5═╤═D4═╤═D3═╤═D2═╤═D1═╤═D0═╤═══════
SS   ┐                                                ┌────
     └────────────────────────────────────────────────┘
```

**SPI Modes:**

| Mode | CPOL | CPHA | Clock Idle | Data Sampled On |
|------|------|------|-----------|-----------------|
| 0 | 0 | 0 | Low | Rising edge |
| 1 | 0 | 1 | Low | Falling edge |
| 2 | 1 | 0 | High | Falling edge |
| 3 | 1 | 1 | High | Rising edge |

```c
// SPI read/write (STM32 HAL)
SPI_HandleTypeDef hspi1;

void spi_init(void) {
    hspi1.Instance = SPI1;
    hspi1.Init.Mode = SPI_MODE_MASTER;
    hspi1.Init.Direction = SPI_DIRECTION_2LINES;
    hspi1.Init.DataSize = SPI_DATASIZE_8BIT;
    hspi1.Init.CLKPolarity = SPI_POLARITY_LOW;    // CPOL = 0
    hspi1.Init.CLKPhase = SPI_PHASE_1EDGE;        // CPHA = 0
    hspi1.Init.NSS = SPI_NSS_SOFT;
    hspi1.Init.BaudRatePrescaler = SPI_BAUDRATEPRESCALER_16;
    hspi1.Init.FirstBit = SPI_FIRSTBIT_MSB;
    HAL_SPI_Init(&hspi1);
}

// Write register of an SPI device (e.g., accelerometer)
void spi_write_reg(uint8_t reg, uint8_t value) {
    uint8_t tx[2] = {reg & 0x7F, value};  // Bit 7 = 0 for write
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);  // CS low
    HAL_SPI_Transmit(&hspi1, tx, 2, HAL_MAX_DELAY);
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);    // CS high
}

// Read register
uint8_t spi_read_reg(uint8_t reg) {
    uint8_t tx[2] = {reg | 0x80, 0x00};   // Bit 7 = 1 for read
    uint8_t rx[2];
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
    HAL_SPI_TransmitReceive(&hspi1, tx, rx, 2, HAL_MAX_DELAY);
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
    return rx[1];  // Data comes in second byte
}
```

### 31.4 I2C (Inter-Integrated Circuit)

```
          ┌────────┐   ┌────────┐   ┌────────┐
          │Master  │   │Slave 1 │   │Slave 2 │
          │(MCU)   │   │Addr:0x48│   │Addr:0x68│
          └──┬──┬──┘   └──┬──┬──┘   └──┬──┬──┘
             │  │         │  │         │  │
    SDA ─────┴──┴─────────┴──┴─────────┴──┴───── (Data)
    SCL ─────┴──┴─────────┴──┴─────────┴──┴───── (Clock)
             │                                    │
            R_p                                  R_p  (Pull-up resistors)
             │                                    │
            VCC                                  VCC

I2C Frame (Write to slave):
┌─────┬──────────┬───┬───┬──────────┬───┬──────────┬───┬─────┐
│Start│ 7-bit    │R/W│ACK│  Data    │ACK│  Data    │ACK│Stop │
│ (S) │ Address  │(0)│   │ Byte 1  │   │ Byte 2  │   │ (P) │
└─────┴──────────┴───┴───┴──────────┴───┴──────────┴───┴─────┘
        From Master         From Master    From Master
                     From Slave      From Slave     From Slave
```

**I2C Speed Modes:**

| Mode | Speed | Use Case |
|------|-------|----------|
| Standard | 100 kHz | General purpose |
| Fast | 400 kHz | Most sensors |
| Fast Plus | 1 MHz | Higher throughput |
| High Speed | 3.4 MHz | Special devices |

```c
// I2C with STM32 HAL
I2C_HandleTypeDef hi2c1;

// Write to slave register
void i2c_write_reg(uint8_t slave_addr, uint8_t reg, uint8_t value) {
    uint8_t data[2] = {reg, value};
    HAL_I2C_Master_Transmit(&hi2c1, slave_addr << 1, data, 2, HAL_MAX_DELAY);
}

// Read from slave register
uint8_t i2c_read_reg(uint8_t slave_addr, uint8_t reg) {
    uint8_t value;
    HAL_I2C_Master_Transmit(&hi2c1, slave_addr << 1, &reg, 1, HAL_MAX_DELAY);
    HAL_I2C_Master_Receive(&hi2c1, slave_addr << 1, &value, 1, HAL_MAX_DELAY);
    return value;
}

// Read accelerometer data (e.g., MPU6050 at address 0x68)
#define MPU6050_ADDR  0x68
#define ACCEL_XOUT_H  0x3B

void read_accelerometer(int16_t *ax, int16_t *ay, int16_t *az) {
    uint8_t data[6];
    uint8_t reg = ACCEL_XOUT_H;
    HAL_I2C_Master_Transmit(&hi2c1, MPU6050_ADDR << 1, &reg, 1, HAL_MAX_DELAY);
    HAL_I2C_Master_Receive(&hi2c1, MPU6050_ADDR << 1, data, 6, HAL_MAX_DELAY);
    *ax = (data[0] << 8) | data[1];
    *ay = (data[2] << 8) | data[3];
    *az = (data[4] << 8) | data[5];
}
```

### 31.5 Protocol Comparison

| Feature | UART | SPI | I2C |
|---------|------|-----|-----|
| **Wires** | 2 (TX, RX) | 4+ (SCLK, MOSI, MISO, SS) | 2 (SDA, SCL) |
| **Speed** | Up to 3 Mbaud | Up to 100 MHz | Up to 3.4 MHz |
| **Duplex** | Full | Full | Half |
| **Multi-device** | No (point-to-point) | Yes (via SS lines) | Yes (via addressing) |
| **Synchronization** | Baud rate agreement | Clock line | Clock line |
| **Acknowledgment** | None built-in | None built-in | ACK/NACK per byte |
| **Complexity** | Low | Medium | Medium |
| **Best for** | Debug, GPS, Bluetooth | Flash, display, ADC | Sensors, EEPROM, RTC |

### 31.6 RS-485 and CAN Bus

```
RS-485 (Multi-drop, differential):
──────────── A (non-inverting) ──────────────
──────────── B (inverting)     ──────────────
    │               │               │
 ┌──┴──┐         ┌──┴──┐         ┌──┴──┐
 │Node1│         │Node2│         │Node3│
 └─────┘         └─────┘         └─────┘

- Up to 32 devices on one bus
- Up to 1200m cable length
- Half-duplex (2 wires) or full-duplex (4 wires)

CAN Bus (Automotive standard):
──────────── CAN_H ──────────────
──────────── CAN_L ──────────────
    │           │           │
 ┌──┴──┐     ┌──┴──┐     ┌──┴──┐
 │ECU 1│     │ECU 2│     │ECU 3│
 └─────┘     └─────┘     └─────┘

- Priority-based arbitration (no collisions)
- Error detection and fault confinement
- Up to 1 Mbps (CAN 2.0), 5 Mbps (CAN FD)
```

---

## Chapter 32: Introduction to RTOS

### 32.1 What Is an RTOS?

A **Real-Time Operating System** guarantees that tasks meet their deadlines. It's not about speed — it's about **predictability**.

```
General Purpose OS                  RTOS
─────────────────                   ────
"Best effort"                       "Guaranteed deadline"
Response: ~1ms to seconds           Response: ~1µs to 1ms
Throughput optimized                Latency optimized
Complex (millions of lines)         Simple (10K-100K lines)
```

### 32.2 Real-Time Categories

| Category | Deadline Miss Consequence | Example |
|----------|--------------------------|---------|
| **Hard Real-Time** | System failure, danger | Airbag deployment, pacemaker |
| **Firm Real-Time** | Result becomes useless | Video frame decoding |
| **Soft Real-Time** | Degraded quality | Audio streaming, UI updates |

### 32.3 Key RTOS Features

1. **Deterministic scheduling** — Known worst-case execution times
2. **Priority-based preemptive scheduling** — Highest priority task always runs
3. **Minimal interrupt latency** — Fast response to hardware events
4. **Task synchronization primitives** — Semaphores, mutexes, queues
5. **Small footprint** — Runs on resource-constrained devices

### 32.4 Popular RTOS Options

| RTOS | License | Min RAM | Features |
|------|---------|---------|----------|
| **FreeRTOS** | MIT | ~4 KB | Most popular, AWS IoT integration |
| **Zephyr** | Apache 2.0 | ~8 KB | Linux Foundation, broad board support |
| **RT-Thread** | Apache 2.0 | ~3 KB | Chinese origin, growing community |
| **ChibiOS** | GPL/Commercial | ~6 KB | Automotive focused |
| **ThreadX (Azure RTOS)** | MIT | ~2 KB | Safety certified, NASA heritage |
| **VxWorks** | Commercial | ~20 KB | Industrial, aerospace, defense |
| **QNX** | Commercial | ~100 KB | Microkernel, automotive |

### 32.5 RTOS vs Bare Metal Decision

```
Your application needs:
│
├── Multiple independent tasks? ──YES──→ Use RTOS
│     └── NO
├── Timing guarantees? ──YES──→ Use RTOS
│     └── NO
├── Complex state machines? ──YES──→ Consider RTOS
│     └── NO
├── Multiple communication protocols? ──YES──→ Consider RTOS
│     └── NO
├── RAM > 8KB available? ──YES──→ RTOS is feasible
│     └── NO → Bare metal
└── Simple sensor reading + actuation? → Bare metal is fine
```

---

## Chapter 33: FreeRTOS Deep Dive

### 33.1 FreeRTOS Architecture

```
┌──────────────────────────────────────────┐
│           Application Tasks              │
│  ┌─────┐  ┌─────┐  ┌─────┐  ┌──────┐  │
│  │Task1│  │Task2│  │Task3│  │Timer │  │
│  │     │  │     │  │     │  │Task  │  │
│  └─────┘  └─────┘  └─────┘  └──────┘  │
├──────────────────────────────────────────┤
│              FreeRTOS Kernel             │
│  ┌───────┐ ┌──────┐ ┌──────┐ ┌───────┐ │
│  │Sched- │ │Queue │ │Sema- │ │Timer  │ │
│  │uler   │ │Mgmt  │ │phore │ │Service│ │
│  └───────┘ └──────┘ └──────┘ └───────┘ │
│  ┌───────┐ ┌──────┐ ┌──────┐           │
│  │Memory │ │Event │ │Stream│           │
│  │Mgmt   │ │Groups│ │Buffer│           │
│  └───────┘ └──────┘ └──────┘           │
├──────────────────────────────────────────┤
│         Hardware Abstraction             │
│         (port.c, portmacro.h)            │
├──────────────────────────────────────────┤
│              Hardware                     │
└──────────────────────────────────────────┘
```

### 33.2 Setting Up FreeRTOS

```c
// FreeRTOSConfig.h — Key configuration
#define configUSE_PREEMPTION            1     // Preemptive scheduling
#define configUSE_IDLE_HOOK             0
#define configUSE_TICK_HOOK             0
#define configCPU_CLOCK_HZ             168000000  // 168 MHz (STM32F4)
#define configTICK_RATE_HZ             1000       // 1ms tick
#define configMAX_PRIORITIES           5
#define configMINIMAL_STACK_SIZE       128        // Words (512 bytes on 32-bit)
#define configTOTAL_HEAP_SIZE          (32 * 1024) // 32 KB heap
#define configMAX_TASK_NAME_LEN        16
#define configUSE_MUTEXES              1
#define configUSE_COUNTING_SEMAPHORES  1
#define configUSE_QUEUE_SETS           1
#define configUSE_TIMERS               1
#define configTIMER_TASK_PRIORITY      (configMAX_PRIORITIES - 1)
#define configTIMER_QUEUE_LENGTH       10
#define configTIMER_TASK_STACK_DEPTH   configMINIMAL_STACK_SIZE
```

### 33.3 Creating Tasks

```c
#include "FreeRTOS.h"
#include "task.h"

// Task function signature
void vLEDTask(void *pvParameters) {
    // Task runs forever (or until deleted)
    while (1) {
        toggle_led();
        vTaskDelay(pdMS_TO_TICKS(500));  // Delay 500ms
    }
}

void vSensorTask(void *pvParameters) {
    TickType_t xLastWakeTime = xTaskGetTickCount();
    while (1) {
        int16_t temp = read_temperature();
        process_temperature(temp);
        // Exact periodic execution (accounts for execution time)
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(100));  // Every 100ms
    }
}

int main(void) {
    // Initialize hardware
    hardware_init();

    // Create tasks
    xTaskCreate(
        vLEDTask,           // Task function
        "LED",              // Name (for debugging)
        128,                // Stack size (words)
        NULL,               // Parameters
        1,                  // Priority (0 = lowest)
        NULL                // Task handle (optional)
    );

    xTaskCreate(
        vSensorTask,
        "Sensor",
        256,
        NULL,
        2,                  // Higher priority than LED task
        NULL
    );

    // Start the scheduler — never returns!
    vTaskStartScheduler();

    // Should never reach here
    while (1);
}
```

### 33.4 Task States in FreeRTOS

```mermaid
stateDiagram-v2
    [*] --> Ready: xTaskCreate()
    Ready --> Running: Scheduler selects<br/>(highest priority)
    Running --> Ready: Preempted by<br/>higher priority task
    Running --> Blocked: vTaskDelay()<br/>xQueueReceive()<br/>xSemaphoreTake()
    Blocked --> Ready: Delay expired<br/>Data available<br/>Semaphore given
    Running --> Suspended: vTaskSuspend()
    Suspended --> Ready: vTaskResume()
    Running --> Deleted: vTaskDelete()
```

### 33.5 How the Scheduler Works

```
Priority 3: ┌──────┐
             │Task A│  ← Runs first (highest priority)
Priority 2: ┌──────┐ ┌──────┐
             │Task B│ │Task C│  ← Round-robin if same priority
Priority 1: ┌──────┐
             │Task D│  ← Runs only when no higher priority task is ready
Priority 0: ┌──────┐
             │ Idle │  ← Runs only when nothing else to do
```

**Rule**: The scheduler ALWAYS runs the highest-priority ready task. If multiple tasks share the same priority, they are time-sliced (round-robin).

---

## Chapter 34: RTOS Task Management

### 34.1 Task Priorities and Preemption

```c
// Create tasks with different priorities
TaskHandle_t xHighTask, xMedTask, xLowTask;

xTaskCreate(vHighPriorityTask, "High", 256, NULL, 3, &xHighTask);
xTaskCreate(vMedPriorityTask,  "Med",  256, NULL, 2, &xMedTask);
xTaskCreate(vLowPriorityTask,  "Low",  256, NULL, 1, &xLowTask);

// Change priority at runtime
vTaskPrioritySet(xLowTask, 4);  // Boost to highest priority!
UBaseType_t prio = uxTaskPriorityGet(xHighTask);  // Read current priority
```

### 34.2 Task Notifications (Lightweight Signaling)

Faster than semaphores for simple task-to-task signaling:

```c
TaskHandle_t xReceiverTask;

// Sender (e.g., from ISR or another task)
void vSenderTask(void *pvParameters) {
    while (1) {
        // Notify the receiver task
        xTaskNotifyGive(xReceiverTask);
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}

// Receiver
void vReceiverTask(void *pvParameters) {
    while (1) {
        // Wait for notification (blocks until notified)
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
        printf("Received notification!\n");
    }
}
```

### 34.3 Stack Overflow Detection

```c
// In FreeRTOSConfig.h
#define configCHECK_FOR_STACK_OVERFLOW  2  // Method 2 (pattern check)

// Callback when stack overflow detected
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName) {
    printf("Stack overflow in task: %s\n", pcTaskName);
    // Reset system or enter safe state
    while (1);
}

// Check remaining stack at runtime
UBaseType_t remaining = uxTaskGetStackHighWaterMark(NULL);  // NULL = current task
printf("Stack remaining: %lu words\n", remaining);
```

### 34.4 Task Information

```c
// Get task info
char stats_buffer[1024];
vTaskList(stats_buffer);  // Requires configUSE_TRACE_FACILITY = 1
printf("Task           State  Priority  Stack  Num\n");
printf("%s\n", stats_buffer);

// Output example:
// LED            R      1         112    1
// Sensor         B      2         198    2
// IDLE           R      0         118    3

// Runtime stats (requires configGENERATE_RUN_TIME_STATS = 1)
vTaskGetRunTimeStats(stats_buffer);
printf("%s\n", stats_buffer);
```

---

## Chapter 35: RTOS Synchronization — Semaphores, Mutexes, Queues

### 35.1 Binary Semaphores

Used for **synchronization** (signaling between tasks or from ISR to task):

```c
#include "semphr.h"

SemaphoreHandle_t xBinarySem;

void setup(void) {
    xBinarySem = xSemaphoreCreateBinary();
    // Starts as "empty" (taken) — must be given before take succeeds
}

// ISR gives the semaphore
void EXTI0_IRQHandler(void) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    xSemaphoreGiveFromISR(xBinarySem, &xHigherPriorityTaskWoken);
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
    clear_interrupt_flag();
}

// Task waits for the semaphore
void vProcessingTask(void *pvParameters) {
    while (1) {
        // Block until ISR signals us
        if (xSemaphoreTake(xBinarySem, portMAX_DELAY) == pdTRUE) {
            process_interrupt_data();
        }
    }
}
```

### 35.2 Counting Semaphores

Control access to a finite number of resources:

```c
SemaphoreHandle_t xCountSem;

void setup(void) {
    xCountSem = xSemaphoreCreateCounting(
        3,   // Maximum count (3 resources available)
        3    // Initial count (all available)
    );
}

void vWorkerTask(void *pvParameters) {
    while (1) {
        if (xSemaphoreTake(xCountSem, pdMS_TO_TICKS(1000)) == pdTRUE) {
            // Acquired a resource (count decremented)
            use_resource();
            xSemaphoreGive(xCountSem);  // Release (count incremented)
        } else {
            // Timeout — no resources available
            printf("Resource busy!\n");
        }
    }
}
```

### 35.3 Mutexes (With Priority Inheritance)

```c
SemaphoreHandle_t xMutex;

void setup(void) {
    xMutex = xSemaphoreCreateMutex();
    // Unlike binary semaphore, mutex starts as "available"
}

// Shared resource access
void vTask1(void *pvParameters) {
    while (1) {
        xSemaphoreTake(xMutex, portMAX_DELAY);
        // Critical section — only one task at a time
        shared_resource_access();
        xSemaphoreGive(xMutex);
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}
```

> [!IMPORTANT]
> **Priority Inheritance**: If a low-priority task holds a mutex and a high-priority task is waiting for it, FreeRTOS temporarily boosts the low-priority task's priority to prevent **priority inversion**.

### 35.4 Priority Inversion Problem

```
Without Priority Inheritance:
────────────────────────────────────
Task H (High):     ████░░░░░░░░░░░████████  ← Blocked waiting for mutex!
Task M (Medium):   ░░░░████████████░░░░░░░░  ← Runs even though H is waiting!
Task L (Low):      ████░░░░░░░░░░░░░░░░████  ← Holds mutex, preempted by M

With Priority Inheritance:
────────────────────────────────────
Task H (High):     ████░░████████████████  ← Waits briefly, then runs
Task M (Medium):   ░░░░░░░░░░░░░░████░░░░  ← Properly delayed
Task L (Low):      ████↑↑░░░░░░░░░░░░░░░░  ← Priority boosted (↑↑) to finish
```

### 35.5 Queues (Message Passing)

The primary IPC mechanism in FreeRTOS:

```c
#include "queue.h"

typedef struct {
    uint8_t sensor_id;
    float value;
    uint32_t timestamp;
} SensorData_t;

QueueHandle_t xSensorQueue;

void setup(void) {
    xSensorQueue = xQueueCreate(
        10,                    // Queue length (10 items)
        sizeof(SensorData_t)   // Item size
    );
}

// Producer task
void vSensorTask(void *pvParameters) {
    SensorData_t data;
    while (1) {
        data.sensor_id = 1;
        data.value = read_temperature();
        data.timestamp = xTaskGetTickCount();

        // Send to queue (block up to 100ms if full)
        if (xQueueSend(xSensorQueue, &data, pdMS_TO_TICKS(100)) != pdPASS) {
            printf("Queue full! Data lost.\n");
        }
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

// Consumer task
void vDisplayTask(void *pvParameters) {
    SensorData_t received;
    while (1) {
        // Block until data available
        if (xQueueReceive(xSensorQueue, &received, portMAX_DELAY) == pdPASS) {
            printf("Sensor %d: %.2f at tick %lu\n",
                   received.sensor_id, received.value, received.timestamp);
        }
    }
}

// From ISR
void ADC_IRQHandler(void) {
    SensorData_t data = {.sensor_id = 0, .value = read_adc()};
    BaseType_t woken = pdFALSE;
    xQueueSendFromISR(xSensorQueue, &data, &woken);
    portYIELD_FROM_ISR(woken);
}
```

### 35.6 Event Groups

Wait for combinations of events:

```c
#include "event_groups.h"

#define WIFI_CONNECTED_BIT   (1 << 0)
#define MQTT_CONNECTED_BIT   (1 << 1)
#define SENSOR_READY_BIT     (1 << 2)

EventGroupHandle_t xEventGroup;

void setup(void) {
    xEventGroup = xEventGroupCreate();
}

// Set individual bits from different tasks
void vWifiTask(void *pvParams) {
    connect_wifi();
    xEventGroupSetBits(xEventGroup, WIFI_CONNECTED_BIT);
    // ...
}

// Wait for ALL required bits
void vAppTask(void *pvParams) {
    EventBits_t bits = xEventGroupWaitBits(
        xEventGroup,
        WIFI_CONNECTED_BIT | MQTT_CONNECTED_BIT | SENSOR_READY_BIT,
        pdFALSE,           // Don't clear on exit
        pdTRUE,            // Wait for ALL bits (AND)
        pdMS_TO_TICKS(30000)  // 30 second timeout
    );

    if ((bits & (WIFI_CONNECTED_BIT | MQTT_CONNECTED_BIT | SENSOR_READY_BIT))
        == (WIFI_CONNECTED_BIT | MQTT_CONNECTED_BIT | SENSOR_READY_BIT)) {
        printf("All systems ready! Starting main application.\n");
    } else {
        printf("Timeout — not all systems initialized!\n");
    }
}
```

---

## Chapter 36: RTOS Memory Management

### 36.1 FreeRTOS Memory Schemes

FreeRTOS provides 5 heap implementations:

| Scheme | File | Features | Best For |
|--------|------|----------|----------|
| **heap_1** | `heap_1.c` | Allocate only, never free | Simple, static systems |
| **heap_2** | `heap_2.c` | Allocate & free, no coalescing | Fixed-size allocations |
| **heap_3** | `heap_3.c` | Wraps standard malloc/free | Systems with good malloc |
| **heap_4** | `heap_4.c` | Allocate & free, with coalescing | **Most recommended** |
| **heap_5** | `heap_5.c` | Like heap_4, spans multiple regions | Non-contiguous RAM |

### 36.2 Static vs Dynamic Allocation

```c
// Dynamic allocation (default)
TaskHandle_t xHandle;
xTaskCreate(vMyTask, "Task", 256, NULL, 1, &xHandle);
// FreeRTOS allocates TCB + stack from heap

// Static allocation (no heap needed!)
// Requires: #define configSUPPORT_STATIC_ALLOCATION 1
StaticTask_t xTaskBuffer;
StackType_t xStack[256];

TaskHandle_t xHandle = xTaskCreateStatic(
    vMyTask,        // Task function
    "Task",         // Name
    256,            // Stack size
    NULL,           // Parameters
    1,              // Priority
    xStack,         // Stack buffer (you provide)
    &xTaskBuffer    // TCB buffer (you provide)
);

// Static queue
StaticQueue_t xQueueBuffer;
uint8_t ucQueueStorage[10 * sizeof(int)];
QueueHandle_t xQueue = xQueueCreateStatic(10, sizeof(int),
                                           ucQueueStorage, &xQueueBuffer);
```

### 36.3 Memory Pool Pattern

```c
// Pre-allocate a pool of fixed-size buffers
#define POOL_SIZE     10
#define BUFFER_SIZE   128

typedef struct {
    uint8_t data[BUFFER_SIZE];
} Buffer_t;

Buffer_t buffer_pool[POOL_SIZE];
QueueHandle_t xFreeBufferQueue;

void init_pool(void) {
    xFreeBufferQueue = xQueueCreate(POOL_SIZE, sizeof(Buffer_t *));
    for (int i = 0; i < POOL_SIZE; i++) {
        Buffer_t *p = &buffer_pool[i];
        xQueueSend(xFreeBufferQueue, &p, 0);
    }
}

// Allocate buffer from pool
Buffer_t *pool_alloc(TickType_t timeout) {
    Buffer_t *buf;
    if (xQueueReceive(xFreeBufferQueue, &buf, timeout) == pdPASS)
        return buf;
    return NULL;  // Pool exhausted
}

// Free buffer back to pool
void pool_free(Buffer_t *buf) {
    xQueueSend(xFreeBufferQueue, &buf, 0);
}
```

### 36.4 Monitoring Heap Usage

```c
// Check remaining heap
size_t free_heap = xPortGetFreeHeapSize();
size_t min_ever = xPortGetMinimumEverFreeHeapSize();
printf("Free heap: %zu bytes, Min ever: %zu bytes\n", free_heap, min_ever);

// Hook called on allocation failure
void vApplicationMallocFailedHook(void) {
    printf("MALLOC FAILED! Free heap: %zu\n", xPortGetFreeHeapSize());
    while (1);  // Halt — this is a serious error
}
```

---

## Chapter 37: RTOS Timers and Interrupts

### 37.1 Software Timers

```c
#include "timers.h"

// One-shot timer callback
void vOneShotCallback(TimerHandle_t xTimer) {
    printf("One-shot timer expired!\n");
}

// Auto-reload (periodic) timer callback
void vPeriodicCallback(TimerHandle_t xTimer) {
    // Get timer ID (user-defined identifier)
    uint32_t id = (uint32_t)pvTimerGetTimerID(xTimer);
    printf("Periodic timer %lu fired!\n", id);
}

void setup(void) {
    // Create one-shot timer (5 second timeout)
    TimerHandle_t xOneShot = xTimerCreate(
        "OneShot",                    // Name
        pdMS_TO_TICKS(5000),          // Period
        pdFALSE,                      // One-shot (not auto-reload)
        (void *)0,                    // Timer ID
        vOneShotCallback              // Callback
    );
    xTimerStart(xOneShot, 0);

    // Create periodic timer (1 second period)
    TimerHandle_t xPeriodic = xTimerCreate(
        "Periodic",
        pdMS_TO_TICKS(1000),
        pdTRUE,                       // Auto-reload
        (void *)1,
        vPeriodicCallback
    );
    xTimerStart(xPeriodic, 0);

    // Change period at runtime
    xTimerChangePeriod(xPeriodic, pdMS_TO_TICKS(2000), 0);

    // Stop timer
    xTimerStop(xPeriodic, 0);

    // Reset timer (restart countdown)
    xTimerReset(xOneShot, 0);
}
```

### 37.2 Interrupt Management in RTOS

```c
// CRITICAL: Use "FromISR" versions of FreeRTOS API in interrupts!

// ✅ CORRECT — in ISR context
void EXTI0_IRQHandler(void) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    xSemaphoreGiveFromISR(xSem, &xHigherPriorityTaskWoken);
    xQueueSendFromISR(xQueue, &data, &xHigherPriorityTaskWoken);
    xTaskNotifyFromISR(xTask, 0, eNoAction, &xHigherPriorityTaskWoken);

    // Yield if a higher priority task was woken
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
    
    clear_interrupt_flag();
}

// ❌ WRONG — NEVER use these in ISR!
// xSemaphoreTake()    — can block!
// xQueueSend()        — can block!
// vTaskDelay()        — definitely blocks!
// printf()            — may block on UART
```

### 37.3 Interrupt Priority Configuration

```c
// On ARM Cortex-M, FreeRTOS manages interrupts at or below a configurable priority

// FreeRTOSConfig.h
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY  5

// Interrupts with priority 0-4: TOO HIGH for FreeRTOS API calls
//   These run even when FreeRTOS critical sections are active
//   CANNOT call any FreeRTOS API functions

// Interrupts with priority 5-15: Can call FreeRTOS "FromISR" functions
//   These are managed by FreeRTOS
//   CAN call xSemaphoreGiveFromISR, etc.

// Example:
NVIC_SetPriority(EXTI0_IRQn, 6);    // OK — can use FreeRTOS API
NVIC_SetPriority(SAFETY_IRQn, 2);   // NOT managed by FreeRTOS (ultra-fast)
```

### 37.4 Watchdog Timer

```c
// Hardware watchdog — resets system if not "fed" periodically
// Used to recover from software lockups

#include "stm32f4xx_hal.h"

IWDG_HandleTypeDef hiwdg;

void watchdog_init(void) {
    hiwdg.Instance = IWDG;
    hiwdg.Init.Prescaler = IWDG_PRESCALER_64;
    hiwdg.Init.Reload = 1000;  // ~2 second timeout
    HAL_IWDG_Init(&hiwdg);
}

// Create a watchdog task
void vWatchdogTask(void *pvParameters) {
    while (1) {
        // Only feed watchdog if all tasks are healthy
        if (check_all_tasks_healthy()) {
            HAL_IWDG_Refresh(&hiwdg);
        }
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}
```

---

## Chapter 38: Embedded Linux

### 38.1 When to Use Embedded Linux

| Use Linux When | Use RTOS/Bare Metal When |
|---------------|-------------------------|
| Need file system, network stack | Hard real-time requirements |
| Complex applications (web server, GUI) | < 1MB RAM available |
| Multi-process isolation needed | Ultra-low power (µA) |
| Rapid development with rich libraries | Sub-millisecond response needed |
| Need standard protocols (HTTP, TLS) | Cost-sensitive (cheap MCU) |

### 38.2 Embedded Linux Components

```
┌──────────────────────────────────────────┐
│            Application Layer             │
│  ┌──────┐  ┌──────┐  ┌──────┐          │
│  │ App1 │  │ App2 │  │ App3 │          │
│  └──────┘  └──────┘  └──────┘          │
├──────────────────────────────────────────┤
│          Root Filesystem                 │
│   /bin  /etc  /lib  /usr  /var          │
├──────────────────────────────────────────┤
│          C Library (musl/glibc)          │
├──────────────────────────────────────────┤
│          Linux Kernel                    │
├──────────────────────────────────────────┤
│          Bootloader (U-Boot)             │
├──────────────────────────────────────────┤
│          Hardware (SoC + peripherals)    │
└──────────────────────────────────────────┘
```

### 38.3 Build Systems

| Build System | Description | Target |
|-------------|-------------|--------|
| **Buildroot** | Simple, menu-driven, fast builds | Minimal systems |
| **Yocto/OpenEmbedded** | Layer-based, very flexible, industry standard | Production products |
| **OpenWrt** | Focused on network devices | Routers, gateways |

### 38.4 Buildroot Example

```bash
# Get Buildroot
git clone https://github.com/buildroot/buildroot.git
cd buildroot

# Configure for a target board
make raspberrypi4_64_defconfig
make menuconfig  # Customize packages, kernel, etc.

# Build everything (cross-compiler, kernel, rootfs, bootloader)
make -j$(nproc)
# Output: output/images/sdcard.img
# Flash to SD card: dd if=output/images/sdcard.img of=/dev/sdX bs=1M
```

### 38.5 U-Boot Bootloader

```bash
# U-Boot interactive commands
U-Boot> printenv                        # Show environment variables
U-Boot> setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait'
U-Boot> setenv bootcmd 'load mmc 0:1 ${kernel_addr_r} zImage; bootz ${kernel_addr_r}'
U-Boot> saveenv                         # Save to flash

# Boot Linux
U-Boot> boot                            # Execute bootcmd

# TFTP boot (development)
U-Boot> setenv serverip 192.168.1.100
U-Boot> tftp ${kernel_addr_r} zImage
U-Boot> bootz ${kernel_addr_r}
```

### 38.6 Device Tree in Practice

```dts
// Board-specific device tree (board.dts)
/dts-v1/;
#include "soc.dtsi"

/ {
    model = "My Custom Board";
    compatible = "mycompany,myboard";

    chosen {
        bootargs = "console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait";
        stdout-path = &uart0;
    };

    memory@80000000 {
        device_type = "memory";
        reg = <0x80000000 0x20000000>;  // 512MB at 0x80000000
    };

    leds {
        compatible = "gpio-leds";
        status-led {
            label = "status";
            gpios = <&gpio1 15 GPIO_ACTIVE_HIGH>;
            linux,default-trigger = "heartbeat";
        };
    };

    // I2C temperature sensor
    &i2c1 {
        status = "okay";
        clock-frequency = <400000>;

        temperature@48 {
            compatible = "ti,tmp102";
            reg = <0x48>;
        };
    };

    // SPI flash
    &spi0 {
        status = "okay";
        flash@0 {
            compatible = "jedec,spi-nor";
            reg = <0>;
            spi-max-frequency = <40000000>;
        };
    };
};
```

### 38.7 Linux GPIO from User Space

```bash
# Modern GPIO interface (character device)
gpiodetect                              # List GPIO chips
gpioinfo gpiochip0                      # List lines on chip
gpioget gpiochip0 15                    # Read GPIO 15
gpioset gpiochip0 15=1                  # Set GPIO 15 high
gpiomon gpiochip0 15                    # Monitor for events

# Legacy sysfs interface (deprecated but still common)
echo 15 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio15/direction
echo 1 > /sys/class/gpio/gpio15/value
cat /sys/class/gpio/gpio15/value
```

```c
// C example using libgpiod
#include <gpiod.h>

int main() {
    struct gpiod_chip *chip = gpiod_chip_open("/dev/gpiochip0");
    struct gpiod_line *line = gpiod_chip_get_line(chip, 15);

    // Output
    gpiod_line_request_output(line, "my-app", 0);
    gpiod_line_set_value(line, 1);  // HIGH
    gpiod_line_set_value(line, 0);  // LOW

    // Input with edge detection
    gpiod_line_request_rising_edge_events(line, "my-app");
    struct gpiod_line_event event;
    gpiod_line_event_wait(line, NULL);
    gpiod_line_event_read(line, &event);

    gpiod_line_release(line);
    gpiod_chip_close(chip);
    return 0;
}
```

---

# PART V: INTEGRATION & ADVANCED TOPICS

---

## Chapter 39: Embedded Networking — TCP/IP, MQTT, CoAP

### 39.1 Networking Stack for Embedded

```
Full Linux Stack              Lightweight Stack (RTOS)
─────────────────             ──────────────────────
- Full TCP/IP                 - lwIP (lightweight IP)
- Full socket API             - Minimal socket API
- Full TLS (OpenSSL)          - mbedTLS (small footprint)
- Full HTTP stack             - Minimal HTTP or MQTT
- ~500KB+ RAM                 - ~40KB RAM
```

### 39.2 lwIP (Lightweight IP Stack)

```c
// lwIP TCP server on FreeRTOS
#include "lwip/sockets.h"

void vTCPServerTask(void *pvParameters) {
    int sock = lwip_socket(AF_INET, SOCK_STREAM, 0);

    struct sockaddr_in addr;
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = INADDR_ANY;
    addr.sin_port = htons(80);

    lwip_bind(sock, (struct sockaddr *)&addr, sizeof(addr));
    lwip_listen(sock, 5);

    while (1) {
        int client = lwip_accept(sock, NULL, NULL);
        char buf[512];
        int n = lwip_recv(client, buf, sizeof(buf) - 1, 0);
        buf[n] = '\0';

        const char *response = "HTTP/1.1 200 OK\r\n"
                                "Content-Type: text/html\r\n\r\n"
                                "<h1>Hello from Embedded!</h1>";
        lwip_send(client, response, strlen(response), 0);
        lwip_close(client);
    }
}
```

### 39.3 MQTT (Message Queuing Telemetry Transport)

MQTT is the **standard protocol for IoT** — lightweight, publish/subscribe:

```
┌──────────┐    publish("sensor/temp", "25.5")    ┌────────────┐
│  Device  │ ──────────────────────────────────→  │            │
│(Publisher)│                                      │   MQTT     │
└──────────┘                                      │   Broker   │
                                                   │(Mosquitto) │
┌──────────┐   subscribe("sensor/temp")           │            │
│Dashboard │ ←──────────────────────────────────  │            │
│(Subscriber)│  receives "25.5"                    └────────────┘
└──────────┘
```

**MQTT QoS Levels:**

| QoS | Name | Guarantee | Use Case |
|-----|------|-----------|----------|
| 0 | At most once | Fire and forget | Sensor data (loss OK) |
| 1 | At least once | Acknowledged, may duplicate | Control commands |
| 2 | Exactly once | 4-way handshake | Financial transactions |

```c
// MQTT client on embedded (using Eclipse Paho)
#include "MQTTClient.h"

MQTTClient client;
Network network;
unsigned char sendbuf[256], readbuf[256];

void mqtt_task(void *pvParameters) {
    NetworkInit(&network);
    NetworkConnect(&network, "broker.example.com", 1883);

    MQTTClientInit(&client, &network, 30000,
                    sendbuf, sizeof(sendbuf),
                    readbuf, sizeof(readbuf));

    MQTTPacket_connectData options = MQTTPacket_connectData_initializer;
    options.clientID.cstring = "embedded_device_01";
    options.keepAliveInterval = 60;
    MQTTConnect(&client, &options);

    // Subscribe
    MQTTSubscribe(&client, "commands/#", QOS1, message_handler);

    // Publish loop
    while (1) {
        MQTTMessage msg;
        char payload[64];
        snprintf(payload, sizeof(payload), "{\"temp\": %.1f}", read_temperature());
        msg.qos = QOS0;
        msg.payload = payload;
        msg.payloadlen = strlen(payload);
        MQTTPublish(&client, "sensor/temperature", &msg);

        MQTTYield(&client, 1000);  // Process incoming messages
        vTaskDelay(pdMS_TO_TICKS(5000));
    }
}
```

### 39.4 CoAP (Constrained Application Protocol)

Like HTTP but for constrained devices — uses UDP, binary format:

```
HTTP Request:                         CoAP Request:
────────────                         ─────────────
GET /temperature HTTP/1.1            GET coap://device/temp
Host: device.local                   (4 bytes header + options)
Accept: application/json
(~200 bytes)                         (~16 bytes total!)
```

### 39.5 TLS/DTLS for Embedded

```c
// mbedTLS — lightweight TLS for embedded
#include "mbedtls/ssl.h"
#include "mbedtls/net_sockets.h"
#include "mbedtls/ctr_drbg.h"
#include "mbedtls/entropy.h"

// Typical mbedTLS memory usage:
// - TLS 1.2 handshake: ~40 KB RAM
// - Ongoing session: ~16 KB RAM
// - With session resumption: Much less for reconnections
```

---

## Chapter 40: System Design for Embedded Linux

### 40.1 Partitioning: What Goes Where?

```
┌─────────────────────────────────────────────┐
│            LINUX (Cortex-A)                  │
│  ┌─────────────────────────────────────┐    │
│  │  Network stack, file system,         │    │
│  │  GUI, cloud connectivity,            │    │
│  │  data logging, OTA updates           │    │
│  └─────────────────────────────────────┘    │
├─────────────── Communication ────────────────┤
│  Shared memory, RPMsg, SPI, UART, Mailbox    │
├──────────────────────────────────────────────┤
│            RTOS (Cortex-M)                   │
│  ┌─────────────────────────────────────┐    │
│  │  Motor control, sensor reading,      │    │
│  │  safety monitoring, hard real-time   │    │
│  │  signal processing                   │    │
│  └─────────────────────────────────────┘    │
└──────────────────────────────────────────────┘
```

### 40.2 Linux User-Space Device Access

```c
// I2C from user space
#include <linux/i2c-dev.h>
#include <sys/ioctl.h>

int fd = open("/dev/i2c-1", O_RDWR);
ioctl(fd, I2C_SLAVE, 0x48);  // Set slave address

// Write register
uint8_t buf[2] = {0x01, 0xFF};  // reg addr, value
write(fd, buf, 2);

// Read register
uint8_t reg = 0x00;
write(fd, &reg, 1);             // Send register address
uint8_t value;
read(fd, &value, 1);            // Read value

// SPI from user space
#include <linux/spi/spidev.h>

int fd = open("/dev/spidev0.0", O_RDWR);
uint32_t speed = 1000000;  // 1 MHz
uint8_t mode = SPI_MODE_0;
ioctl(fd, SPI_IOC_WR_MODE, &mode);
ioctl(fd, SPI_IOC_WR_MAX_SPEED_HZ, &speed);

struct spi_ioc_transfer xfer = {
    .tx_buf = (unsigned long)tx_buf,
    .rx_buf = (unsigned long)rx_buf,
    .len = len,
    .speed_hz = speed,
};
ioctl(fd, SPI_IOC_MESSAGE(1), &xfer);
```

### 40.3 Over-the-Air (OTA) Updates

```
┌───────────────────────────────────────────┐
│          Dual-Bank (A/B) Update           │
│                                           │
│  ┌──────────┐  ┌──────────┐              │
│  │ Bank A   │  │ Bank B   │              │
│  │(Active)  │  │(Standby) │              │
│  │ Kernel   │  │ Kernel   │ ← Download   │
│  │ RootFS   │  │ RootFS   │   new image  │
│  └──────────┘  └──────────┘   here       │
│                      │                    │
│       After successful boot:              │
│       Swap Active/Standby                 │
│                                           │
│  Tools: SWUpdate, RAUC, Mender            │
└───────────────────────────────────────────┘
```

### 40.4 Real-Time Linux (PREEMPT_RT)

For soft real-time on Linux:

```bash
# Apply PREEMPT_RT patch to kernel
# 1. Download matching rt patch
# 2. Apply: patch -p1 < patch-5.15.x-rt.patch
# 3. Configure: CONFIG_PREEMPT_RT=y
# 4. Build and install

# Test latency
cyclictest -m -p 80 -i 1000 -l 10000
# Min: 3 µs  Avg: 8 µs  Max: 45 µs

# Without PREEMPT_RT:
# Min: 3 µs  Avg: 15 µs  Max: 2000+ µs  ← Unpredictable!
```

### 40.5 Power Management

```c
// Linux power management
// CPU frequency scaling
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
echo "powersave" > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
echo "performance" > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

// System suspend
echo "mem" > /sys/power/state     // Suspend to RAM
echo "disk" > /sys/power/state    // Hibernate

// Wakeup sources
cat /sys/devices/.../power/wakeup
echo "enabled" > /sys/devices/.../power/wakeup
```

```c
// RTOS power management
void vIdleHook(void) {
    // Called when no tasks are ready to run
    __WFI();  // Wait For Interrupt — CPU enters low-power mode
    // Wakes up on any interrupt
}

// Deep sleep with RTC wakeup
void enter_deep_sleep(uint32_t seconds) {
    configure_rtc_alarm(seconds);
    // Disable peripherals
    HAL_SPI_DeInit(&hspi1);
    HAL_I2C_DeInit(&hi2c1);
    // Enter STOP mode
    HAL_PWR_EnterSTOPMode(PWR_LOWPOWERREGULATOR_ON, PWR_STOPENTRY_WFI);
    // Execution resumes here after wakeup
    SystemClock_Config();  // Reconfigure clocks
}
```

---

# PART VI: CODING EXERCISES — DO's & DON'Ts

---

## Chapter 41: Coding Questions — What to Do & What NOT to Do

### 🔴 Category 1: C Fundamentals for Systems Programming

---

#### Q1: Volatile Keyword

**Question**: What's wrong with this embedded code?

```c
// ❌ DON'T — Missing volatile
uint32_t *status_reg = (uint32_t *)0x40000000;

while (*status_reg & 0x01 == 0) {
    // Wait for bit 0 to be set
}
```

**Answer:**

```c
// ✅ DO — Use volatile for hardware registers
volatile uint32_t *status_reg = (volatile uint32_t *)0x40000000;

while ((*status_reg & 0x01) == 0) {   // Also fix operator precedence!
    // Compiler MUST read from memory each iteration
}
```

> Without `volatile`, the compiler may optimize away the loop by reading the register once and caching the value in a CPU register.

---

#### Q2: Buffer Overflow

**Question**: Fix this dangerous code:

```c
// ❌ DON'T — Buffer overflow
char buf[10];
void handle_input(const char *user_input) {
    strcpy(buf, user_input);  // No bounds checking!
    printf("Received: %s\n", buf);
}
```

**Answer:**

```c
// ✅ DO — Bounded string operations
char buf[10];
void handle_input(const char *user_input) {
    strncpy(buf, user_input, sizeof(buf) - 1);
    buf[sizeof(buf) - 1] = '\0';  // Ensure null-termination
    printf("Received: %s\n", buf);
}

// Even better in new code:
void handle_input(const char *user_input) {
    size_t len = strlen(user_input);
    if (len >= sizeof(buf)) {
        printf("Input too long (%zu > %zu)\n", len, sizeof(buf) - 1);
        return;
    }
    memcpy(buf, user_input, len + 1);
    printf("Received: %s\n", buf);
}
```

---

#### Q3: Integer Overflow

**Question**: Why does this fail for large values?

```c
// ❌ DON'T — Integer overflow
uint16_t calculate_delay(uint16_t base_ms, uint16_t multiplier) {
    return base_ms * multiplier;  // Can overflow 65535!
}

// Example: calculate_delay(1000, 100) = 100000 → overflows to 34464
```

**Answer:**

```c
// ✅ DO — Check for overflow or use wider type
uint32_t calculate_delay(uint16_t base_ms, uint16_t multiplier) {
    uint32_t result = (uint32_t)base_ms * multiplier;
    if (result > UINT32_MAX) {
        return UINT32_MAX;  // Saturate
    }
    return result;
}
```

---

### 🟡 Category 2: RTOS Programming

---

#### Q4: Calling Blocking APIs from ISR

**Question**: What's wrong here?

```c
// ❌ DON'T — Blocking call in ISR!
void UART_IRQHandler(void) {
    uint8_t data = UART_ReadByte();
    xQueueSend(xQueue, &data, portMAX_DELAY);  // BLOCKS!
    xSemaphoreTake(xMutex, portMAX_DELAY);      // BLOCKS!
    vTaskDelay(pdMS_TO_TICKS(10));               // BLOCKS!
}
```

**Answer:**

```c
// ✅ DO — Use FromISR variants, never block in ISR
void UART_IRQHandler(void) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    uint8_t data = UART_ReadByte();

    // Non-blocking queue send
    xQueueSendFromISR(xQueue, &data, &xHigherPriorityTaskWoken);

    // DO NOT take mutexes in ISR — defer to task
    // DO NOT delay in ISR

    // Context switch if a higher-priority task was woken
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
    
    UART_ClearInterruptFlag();
}
```

---

#### Q5: Priority Inversion

**Question**: Identify the priority inversion bug:

```c
// ❌ DON'T — Using binary semaphore for mutual exclusion
SemaphoreHandle_t xProtect = xSemaphoreCreateBinary();
xSemaphoreGive(xProtect);  // Initialize as available

void vLowPriorityTask(void *p) {
    xSemaphoreTake(xProtect, portMAX_DELAY);
    access_shared_resource();  // Takes 100ms
    xSemaphoreGive(xProtect);
}

void vHighPriorityTask(void *p) {
    // This task is blocked while LOW holds the semaphore
    // AND a MEDIUM priority task can preempt LOW,
    // making HIGH wait even longer!
    xSemaphoreTake(xProtect, portMAX_DELAY);
    access_shared_resource();
    xSemaphoreGive(xProtect);
}
```

**Answer:**

```c
// ✅ DO — Use mutex (has priority inheritance)
SemaphoreHandle_t xProtect = xSemaphoreCreateMutex();
// Mutex automatically handles priority inheritance:
// When High waits for mutex held by Low,
// Low's priority is temporarily raised to High's level.
// Medium can no longer preempt Low, so High gets the mutex faster.
```

---

#### Q6: Stack Overflow

**Question**: Why does this task crash randomly?

```c
// ❌ DON'T — Insufficient stack + deep recursion + large local arrays
void vTask(void *p) {
    char buffer[512];  // 512 bytes on a 256-word (1024 byte) stack!
    process(buffer);
}

xTaskCreate(vTask, "Small", 256, NULL, 1, NULL);  // 256 words = 1024 bytes
```

**Answer:**

```c
// ✅ DO — Properly size stacks, avoid large local variables
// Use static or heap allocation for large buffers

static char buffer[512];  // Static — not on stack

void vTask(void *p) {
    process(buffer);
}

// OR allocate from heap
void vTask(void *p) {
    char *buffer = pvPortMalloc(512);
    if (buffer == NULL) { /* handle error */ return; }
    process(buffer);
    vPortFree(buffer);
}

// Generous stack size + monitoring
xTaskCreate(vTask, "Safe", 512, NULL, 1, NULL);  // 512 words = 2048 bytes

// Enable stack checking
#define configCHECK_FOR_STACK_OVERFLOW 2
```

---

#### Q7: Deadlock in RTOS

**Question**: These two tasks will deadlock. Fix them:

```c
// ❌ DON'T — Inconsistent lock ordering
SemaphoreHandle_t xMutexA, xMutexB;

void vTask1(void *p) {
    xSemaphoreTake(xMutexA, portMAX_DELAY);
    vTaskDelay(1);  // Makes deadlock more likely
    xSemaphoreTake(xMutexB, portMAX_DELAY);
    // ... work ...
    xSemaphoreGive(xMutexB);
    xSemaphoreGive(xMutexA);
}

void vTask2(void *p) {
    xSemaphoreTake(xMutexB, portMAX_DELAY);   // Opposite order!
    vTaskDelay(1);
    xSemaphoreTake(xMutexA, portMAX_DELAY);   // DEADLOCK!
    // ... work ...
    xSemaphoreGive(xMutexA);
    xSemaphoreGive(xMutexB);
}
```

**Answer:**

```c
// ✅ DO — Always acquire locks in the same order
void vTask1(void *p) {
    xSemaphoreTake(xMutexA, portMAX_DELAY);  // Always A first
    xSemaphoreTake(xMutexB, portMAX_DELAY);  // Then B
    // ... work ...
    xSemaphoreGive(xMutexB);                 // Release in reverse
    xSemaphoreGive(xMutexA);
}

void vTask2(void *p) {
    xSemaphoreTake(xMutexA, portMAX_DELAY);  // Same order: A first
    xSemaphoreTake(xMutexB, portMAX_DELAY);  // Then B
    // ... work ...
    xSemaphoreGive(xMutexB);
    xSemaphoreGive(xMutexA);
}

// ✅ ALTERNATIVE — Use timeout to detect potential deadlock
if (xSemaphoreTake(xMutexB, pdMS_TO_TICKS(1000)) != pdTRUE) {
    // Timeout! Release A and retry later
    xSemaphoreGive(xMutexA);
    vTaskDelay(pdMS_TO_TICKS(100));
    continue;
}
```

---

### 🟢 Category 3: Linux Kernel Programming

---

#### Q8: Sleeping in Atomic Context

**Question**: What's catastrophically wrong here?

```c
// ❌ DON'T — Sleeping while holding spinlock
spinlock_t my_lock;

void my_function(void) {
    spin_lock(&my_lock);
    
    void *ptr = kmalloc(4096, GFP_KERNEL);  // GFP_KERNEL can sleep!
    copy_from_user(buf, user_buf, len);      // Can sleep (page fault)!
    msleep(100);                              // Obviously sleeps!
    
    spin_unlock(&my_lock);
}
```

**Answer:**

```c
// ✅ DO — Use GFP_ATOMIC under spinlock, or use mutex if you need to sleep
spinlock_t my_lock;

// Option 1: Use atomic allocation
void my_function_atomic(void) {
    spin_lock(&my_lock);
    void *ptr = kmalloc(4096, GFP_ATOMIC);  // Won't sleep
    if (!ptr) {
        spin_unlock(&my_lock);
        return;  // Handle failure
    }
    // Do fast work only
    spin_unlock(&my_lock);
}

// Option 2: Use mutex if you need to sleep
DEFINE_MUTEX(my_mutex);

void my_function_sleeping(void) {
    mutex_lock(&my_mutex);
    void *ptr = kmalloc(4096, GFP_KERNEL);  // OK — mutex allows sleeping
    copy_from_user(buf, user_buf, len);       // OK
    mutex_unlock(&my_mutex);
}
```

---

#### Q9: User-Space Memory Access

**Question**: Fix the security vulnerability:

```c
// ❌ DON'T — Direct dereference of user pointer
static ssize_t my_read(struct file *file, char __user *buf,
                        size_t count, loff_t *offset) {
    // SECURITY BUG: directly accessing user pointer
    memcpy(buf, kernel_buffer, count);  // Can crash or corrupt memory!
    
    // This is also wrong:
    char *user_str = (char *)buf;  // Casting away __user is a bug!
    printk("%s\n", user_str);      // Accessing user memory directly!
    
    return count;
}
```

**Answer:**

```c
// ✅ DO — Always use copy_to_user/copy_from_user
static ssize_t my_read(struct file *file, char __user *buf,
                        size_t count, loff_t *offset) {
    // Validate count
    if (count > sizeof(kernel_buffer))
        count = sizeof(kernel_buffer);
    
    // Safe copy to user space
    if (copy_to_user(buf, kernel_buffer, count)) {
        return -EFAULT;  // Bad user address
    }
    
    return count;
}

static ssize_t my_write(struct file *file, const char __user *buf,
                         size_t count, loff_t *offset) {
    if (count > sizeof(kernel_buffer) - 1)
        count = sizeof(kernel_buffer) - 1;
    
    if (copy_from_user(kernel_buffer, buf, count)) {
        return -EFAULT;
    }
    kernel_buffer[count] = '\0';
    
    return count;
}
```

---

#### Q10: Kernel Module Memory Leak

**Question**: Find the memory leaks:

```c
// ❌ DON'T — Resource leaks on error paths
static int __init my_init(void) {
    dev_t dev;
    struct cdev *cdev;
    struct class *cls;
    
    alloc_chrdev_region(&dev, 0, 1, "mydev");
    
    cdev = cdev_alloc();
    if (!cdev)
        return -ENOMEM;  // LEAK: dev region not unregistered!
    
    cdev_add(cdev, dev, 1);
    
    cls = class_create("mydev");
    if (IS_ERR(cls))
        return PTR_ERR(cls);  // LEAK: cdev and dev region not cleaned up!
    
    device_create(cls, NULL, dev, NULL, "mydev");
    
    return 0;
}
```

**Answer:**

```c
// ✅ DO — Clean up on error paths (goto pattern)
static int __init my_init(void) {
    int ret;
    
    ret = alloc_chrdev_region(&dev, 0, 1, "mydev");
    if (ret < 0)
        return ret;
    
    cdev = cdev_alloc();
    if (!cdev) {
        ret = -ENOMEM;
        goto err_cdev;
    }
    cdev_add(cdev, dev, 1);
    
    cls = class_create("mydev");
    if (IS_ERR(cls)) {
        ret = PTR_ERR(cls);
        goto err_class;
    }
    
    device = device_create(cls, NULL, dev, NULL, "mydev");
    if (IS_ERR(device)) {
        ret = PTR_ERR(device);
        goto err_device;
    }
    
    return 0;

err_device:
    class_destroy(cls);
err_class:
    cdev_del(cdev);
err_cdev:
    unregister_chrdev_region(dev, 1);
    return ret;
}

// ✅ DO — Also properly clean up in exit
static void __exit my_exit(void) {
    device_destroy(cls, dev);
    class_destroy(cls);
    cdev_del(cdev);
    unregister_chrdev_region(dev, 1);
}
```

> [!TIP]
> The `goto` cleanup pattern is the **standard and recommended** pattern in the Linux kernel. It's cleaner than deeply nested if-else blocks.

---

### 🔵 Category 4: Serial Communication

---

#### Q11: UART Ring Buffer

**Question**: Implement a proper interrupt-driven UART receive buffer:

```c
// ❌ DON'T — Losing data with single byte buffer
volatile uint8_t rx_byte;
volatile uint8_t rx_ready = 0;

void UART_IRQHandler(void) {
    rx_byte = UART_DR;     // If task hasn't read previous byte, it's LOST!
    rx_ready = 1;
}
```

**Answer:**

```c
// ✅ DO — Ring buffer for interrupt-driven UART
#define RX_BUF_SIZE 256  // Must be power of 2

typedef struct {
    volatile uint8_t buffer[RX_BUF_SIZE];
    volatile uint16_t head;  // Write position (ISR writes here)
    volatile uint16_t tail;  // Read position (task reads from here)
} RingBuffer_t;

RingBuffer_t rx_ring = {.head = 0, .tail = 0};

// ISR — add byte to ring buffer
void UART_IRQHandler(void) {
    uint8_t data = UART_DR;
    uint16_t next_head = (rx_ring.head + 1) & (RX_BUF_SIZE - 1);
    
    if (next_head != rx_ring.tail) {  // Not full
        rx_ring.buffer[rx_ring.head] = data;
        rx_ring.head = next_head;
    }
    // If full, byte is dropped (log overflow in production)
    UART_CLEAR_IRQ();
}

// Task — read from ring buffer
int uart_read(uint8_t *data) {
    if (rx_ring.head == rx_ring.tail)
        return 0;  // Empty
    
    *data = rx_ring.buffer[rx_ring.tail];
    rx_ring.tail = (rx_ring.tail + 1) & (RX_BUF_SIZE - 1);
    return 1;
}

// Task — read multiple bytes
int uart_read_bytes(uint8_t *buf, int max_len) {
    int count = 0;
    while (count < max_len && rx_ring.head != rx_ring.tail) {
        buf[count++] = rx_ring.buffer[rx_ring.tail];
        rx_ring.tail = (rx_ring.tail + 1) & (RX_BUF_SIZE - 1);
    }
    return count;
}
```

---

#### Q12: I2C Error Handling

**Question**: This I2C code will hang. Fix it:

```c
// ❌ DON'T — No error handling, infinite hang possible
void read_sensor(uint8_t *data) {
    HAL_I2C_Master_Transmit(&hi2c1, SENSOR_ADDR << 1, &reg, 1, HAL_MAX_DELAY);
    HAL_I2C_Master_Receive(&hi2c1, SENSOR_ADDR << 1, data, 6, HAL_MAX_DELAY);
}
```

**Answer:**

```c
// ✅ DO — Timeout, error handling, bus recovery
#define I2C_TIMEOUT_MS  100
#define I2C_MAX_RETRIES 3

typedef enum {
    SENSOR_OK = 0,
    SENSOR_TIMEOUT,
    SENSOR_BUS_ERROR,
    SENSOR_NACK,
} SensorStatus_t;

SensorStatus_t read_sensor(uint8_t *data) {
    HAL_StatusTypeDef status;

    for (int retry = 0; retry < I2C_MAX_RETRIES; retry++) {
        status = HAL_I2C_Master_Transmit(&hi2c1, SENSOR_ADDR << 1,
                                          &reg, 1, I2C_TIMEOUT_MS);
        if (status != HAL_OK) {
            if (status == HAL_TIMEOUT) {
                i2c_bus_recovery();  // Toggle SCL to unstick bus
                HAL_I2C_DeInit(&hi2c1);
                HAL_I2C_Init(&hi2c1);
                continue;
            }
            return SENSOR_BUS_ERROR;
        }

        status = HAL_I2C_Master_Receive(&hi2c1, SENSOR_ADDR << 1,
                                         data, 6, I2C_TIMEOUT_MS);
        if (status == HAL_OK) {
            return SENSOR_OK;
        }
    }
    return SENSOR_TIMEOUT;
}

// I2C bus recovery: toggle SCL manually to free stuck slave
void i2c_bus_recovery(void) {
    // Configure SCL as GPIO output
    GPIO_InitTypeDef gpio = {
        .Pin = GPIO_PIN_6,
        .Mode = GPIO_MODE_OUTPUT_OD,
        .Pull = GPIO_PULLUP,
        .Speed = GPIO_SPEED_FREQ_LOW,
    };
    HAL_GPIO_Init(GPIOB, &gpio);

    // Toggle SCL 9 times
    for (int i = 0; i < 9; i++) {
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_6, GPIO_PIN_RESET);
        delay_us(5);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_6, GPIO_PIN_SET);
        delay_us(5);
    }

    // Reconfigure as I2C
    HAL_I2C_MspInit(&hi2c1);
}
```

---

#### Q13: SPI Chip Select Management

**Question**: Fix the SPI chip select issue:

```c
// ❌ DON'T — Chip select not properly managed
uint8_t spi_transfer(uint8_t data) {
    // CS not asserted — slave ignores everything!
    HAL_SPI_TransmitReceive(&hspi1, &data, &rx, 1, HAL_MAX_DELAY);
    return rx;
}

// ❌ DON'T — CS toggled between each byte of multi-byte transaction
void read_multi(uint8_t reg, uint8_t *buf, int len) {
    for (int i = 0; i < len; i++) {
        HAL_GPIO_WritePin(CS_PORT, CS_PIN, GPIO_PIN_RESET);
        // Slave sees this as separate single-byte transactions!
        HAL_SPI_TransmitReceive(&hspi1, &reg, &buf[i], 1, HAL_MAX_DELAY);
        HAL_GPIO_WritePin(CS_PORT, CS_PIN, GPIO_PIN_SET);
    }
}
```

**Answer:**

```c
// ✅ DO — Proper CS management for multi-byte transactions
void spi_read_multi(uint8_t reg, uint8_t *buf, int len) {
    uint8_t tx_reg = reg | 0x80;  // Read flag

    // CS LOW for entire transaction
    HAL_GPIO_WritePin(CS_PORT, CS_PIN, GPIO_PIN_RESET);

    // Send register address
    HAL_SPI_Transmit(&hspi1, &tx_reg, 1, HAL_MAX_DELAY);

    // Read all data bytes in one transaction
    HAL_SPI_Receive(&hspi1, buf, len, HAL_MAX_DELAY);

    // CS HIGH — transaction complete
    HAL_GPIO_WritePin(CS_PORT, CS_PIN, GPIO_PIN_SET);
}

// ✅ DO — Thread-safe SPI with mutex (RTOS)
SemaphoreHandle_t xSpiMutex;

void spi_safe_transfer(uint8_t cs_pin, uint8_t *tx, uint8_t *rx, int len) {
    xSemaphoreTake(xSpiMutex, portMAX_DELAY);  // Lock SPI bus

    HAL_GPIO_WritePin(CS_PORT, cs_pin, GPIO_PIN_RESET);
    HAL_SPI_TransmitReceive(&hspi1, tx, rx, len, HAL_MAX_DELAY);
    HAL_GPIO_WritePin(CS_PORT, cs_pin, GPIO_PIN_SET);

    xSemaphoreGive(xSpiMutex);  // Unlock SPI bus
}
```

---

### 🟣 Category 5: Linux Systems Programming

---

#### Q14: Fork Bomb Prevention

**Question**: Explain why this is dangerous and how to prevent it:

```c
// ☠️ DO NOT RUN THIS — Fork bomb
// :(){ :|:& };:
// Equivalent C:
int main() {
    while (1) fork();
}
```

**Answer:**

```bash
# ✅ DO — Set process limits to prevent fork bombs
# /etc/security/limits.conf
*    hard    nproc    4096     # Max 4096 processes per user
root hard    nproc    unlimited

# Or per-session:
ulimit -u 1024  # Max 1024 processes

# With systemd cgroups:
# /etc/systemd/system/user-.slice.d/limits.conf
[Slice]
TasksMax=512

# Verify limits:
ulimit -a
cat /proc/self/limits
```

---

#### Q15: Proper Signal Handling

**Question**: Fix this signal handler:

```c
// ❌ DON'T — Unsafe signal handler
volatile sig_atomic_t running = 1;

void handler(int sig) {
    printf("Caught signal %d\n", sig);    // printf NOT async-signal-safe!
    free(some_ptr);                        // free NOT async-signal-safe!
    running = 0;
}
```

**Answer:**

```c
// ✅ DO — Minimal, async-signal-safe handler
volatile sig_atomic_t running = 1;

void handler(int sig) {
    running = 0;  // Only set a flag — that's it!
    // sig_atomic_t write is guaranteed atomic
}

int main() {
    struct sigaction sa;
    sa.sa_handler = handler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;
    sigaction(SIGINT, &sa, NULL);
    sigaction(SIGTERM, &sa, NULL);

    while (running) {
        do_work();
    }
    
    // Clean up OUTSIDE the signal handler
    printf("Shutting down gracefully...\n");
    free(some_ptr);
    return 0;
}
```

> [!IMPORTANT]
> Only a handful of functions are safe to call from signal handlers (async-signal-safe functions). These include `write()`, `_exit()`, `signal()`, and a few others. See `man 7 signal-safety`.

---

#### Q16: File Descriptor Leak

**Question**: Fix the file descriptor leak:

```c
// ❌ DON'T — FD leak on error path
int process_file(const char *path) {
    int fd = open(path, O_RDONLY);
    if (fd < 0) return -1;

    char buf[4096];
    ssize_t n = read(fd, buf, sizeof(buf));
    if (n < 0) return -1;   // LEAK: fd not closed!

    int result = parse(buf, n);
    if (result < 0) return -1;  // LEAK: fd not closed!

    close(fd);
    return 0;
}
```

**Answer:**

```c
// ✅ DO — Always close FDs, even on error
int process_file(const char *path) {
    int ret = -1;
    int fd = open(path, O_RDONLY);
    if (fd < 0) return -1;

    char buf[4096];
    ssize_t n = read(fd, buf, sizeof(buf));
    if (n < 0) goto out;

    int result = parse(buf, n);
    if (result < 0) goto out;

    ret = 0;
out:
    close(fd);
    return ret;
}

// ✅ EVEN BETTER — Use RAII pattern with cleanup attribute (GCC extension)
__attribute__((cleanup(close_fd)))
int fd = open(path, O_RDONLY);

static void close_fd(int *fd) {
    if (*fd >= 0) close(*fd);
}
```

---

#### Q17: Race Condition with Check-Then-Act

**Question**: Why is this code vulnerable?

```c
// ❌ DON'T — TOCTOU (Time-of-Check-to-Time-of-Use) race
if (access("/tmp/config", R_OK) == 0) {
    // Between access() and open(), an attacker could
    // replace the file with a symlink to /etc/shadow!
    int fd = open("/tmp/config", O_RDONLY);
    read(fd, buf, sizeof(buf));
    close(fd);
}
```

**Answer:**

```c
// ✅ DO — Open first, then check
int fd = open("/tmp/config", O_RDONLY | O_NOFOLLOW);  // Refuse symlinks
if (fd < 0) {
    perror("open");
    return -1;
}

// Verify file properties AFTER opening
struct stat st;
fstat(fd, &st);  // fstat uses fd, not path — no TOCTOU!
if (!S_ISREG(st.st_mode) || st.st_uid != getuid()) {
    close(fd);
    return -1;
}

read(fd, buf, sizeof(buf));
close(fd);
```

---

### 🟤 Category 6: Memory Management

---

#### Q18: Use-After-Free

**Question**: Find the bug:

```c
// ❌ DON'T — Use after free
struct sensor {
    int id;
    float value;
    struct sensor *next;
};

void remove_sensor(struct sensor *node, struct sensor **head) {
    // Remove from linked list
    struct sensor *prev = find_prev(*head, node);
    if (prev) prev->next = node->next;
    else *head = node->next;
    
    free(node);
    
    printf("Removed sensor %d\n", node->id);  // USE AFTER FREE!
}
```

**Answer:**

```c
// ✅ DO — Save needed data before freeing
void remove_sensor(struct sensor *node, struct sensor **head) {
    int saved_id = node->id;  // Save before free!

    struct sensor *prev = find_prev(*head, node);
    if (prev) prev->next = node->next;
    else *head = node->next;
    
    free(node);
    node = NULL;  // Good practice: nullify after free
    
    printf("Removed sensor %d\n", saved_id);  // Safe!
}
```

---

#### Q19: Double Free

**Question**: Spot the double free:

```c
// ❌ DON'T — Double free
void cleanup(char *buf1, char *buf2) {
    free(buf1);
    free(buf2);
    free(buf1);  // DOUBLE FREE — undefined behavior, security vulnerability!
}

// More subtle version:
char *global_ptr;
void func_a() { global_ptr = malloc(100); }
void func_b() { free(global_ptr); }
void func_c() { free(global_ptr); }  // Nobody tracks that B already freed it!
```

**Answer:**

```c
// ✅ DO — Set pointers to NULL after free, check before free
void cleanup(char **buf1, char **buf2) {
    if (*buf1) { free(*buf1); *buf1 = NULL; }
    if (*buf2) { free(*buf2); *buf2 = NULL; }
}

// ✅ DO — Use ownership patterns
// Rule: One owner, one free. Use reference counting for shared ownership.
struct resource {
    int ref_count;
    void *data;
};

void resource_get(struct resource *r) {
    r->ref_count++;
}

void resource_put(struct resource *r) {
    if (--r->ref_count == 0) {
        free(r->data);
        free(r);
    }
}
```

---

#### Q20: Memory Alignment

**Question**: Why does this struct waste memory?

```c
// ❌ DON'T — Poor struct packing (32-bit system)
struct bad_layout {
    char a;        // 1 byte + 3 padding
    int  b;        // 4 bytes
    char c;        // 1 byte + 1 padding
    short d;       // 2 bytes
    char e;        // 1 byte + 3 padding
    int  f;        // 4 bytes
};  // Total: 20 bytes (only 13 bytes of data!)
```

**Answer:**

```c
// ✅ DO — Order fields by size (largest first)
struct good_layout {
    int   b;       // 4 bytes
    int   f;       // 4 bytes
    short d;       // 2 bytes
    char  a;       // 1 byte
    char  c;       // 1 byte
    char  e;       // 1 byte + 1 padding
};  // Total: 14 bytes (13 bytes of data, only 1 byte padding!)

// Or use packed attribute (careful: may cause unaligned access penalties!)
struct __attribute__((packed)) packed_layout {
    char a;
    int  b;        // Potentially unaligned!
    char c;
    short d;
    char e;
    int  f;
};  // Total: 13 bytes (no padding, but slower access on some architectures)
```

> [!WARNING]
> `__attribute__((packed))` can cause **bus faults** on ARM Cortex-M0 which doesn't support unaligned access! Use only when you understand the implications.

---

### 🔶 Category 7: Practical Embedded Challenges

---

#### Q21: Debouncing a Button

**Question**: Why does one press register multiple times?

```c
// ❌ DON'T — No debouncing
void EXTI0_IRQHandler(void) {
    button_pressed++;  // Mechanical switch bounces cause 5-50 extra triggers!
    EXTI_ClearITPendingBit(EXTI_Line0);
}
```

**Answer:**

```c
// ✅ DO — Software debouncing
#define DEBOUNCE_MS 50
volatile uint32_t last_press_time = 0;

void EXTI0_IRQHandler(void) {
    uint32_t now = HAL_GetTick();
    if ((now - last_press_time) > DEBOUNCE_MS) {
        button_pressed++;
        last_press_time = now;
    }
    EXTI_ClearITPendingBit(EXTI_Line0);
}

// ✅ ALTERNATIVE — Timer-based debouncing (better)
void EXTI0_IRQHandler(void) {
    // Disable button interrupt
    HAL_NVIC_DisableIRQ(EXTI0_IRQn);
    // Start debounce timer (50ms)
    xTimerStartFromISR(xDebounceTimer, NULL);
    EXTI_ClearITPendingBit(EXTI_Line0);
}

void debounce_timer_callback(TimerHandle_t xTimer) {
    if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET) {
        button_pressed++;  // Confirmed press
    }
    // Re-enable button interrupt
    HAL_NVIC_EnableIRQ(EXTI0_IRQn);
}
```

---

#### Q22: Fixed-Point Arithmetic

**Question**: You can't use float on a microcontroller without FPU. Implement temperature conversion:

```c
// ❌ DON'T on MCU without FPU — Very slow software floating point
float celsius_to_fahrenheit(float c) {
    return c * 1.8f + 32.0f;   // Software FP takes 100+ cycles
}
```

**Answer:**

```c
// ✅ DO — Fixed-point arithmetic (Q16.16 format)
// Q16.16: 16 bits integer, 16 bits fraction
// Multiply by 65536 (1 << 16) to convert to fixed point

typedef int32_t fixed_t;
#define FIXED_SHIFT  16
#define FLOAT_TO_FIXED(f)  ((fixed_t)((f) * (1 << FIXED_SHIFT)))
#define FIXED_TO_INT(f)    ((f) >> FIXED_SHIFT)
#define FIXED_MUL(a, b)    ((fixed_t)(((int64_t)(a) * (b)) >> FIXED_SHIFT))

fixed_t celsius_to_fahrenheit_fixed(fixed_t celsius) {
    // 1.8 in Q16.16 = 1.8 * 65536 = 117964
    // 32 in Q16.16 = 32 * 65536 = 2097152
    return FIXED_MUL(celsius, FLOAT_TO_FIXED(1.8)) + FLOAT_TO_FIXED(32.0);
}

// Usage:
fixed_t temp_c = FLOAT_TO_FIXED(25.5);  // 25.5°C
fixed_t temp_f = celsius_to_fahrenheit_fixed(temp_c);
int temp_f_int = FIXED_TO_INT(temp_f);   // 77°F
```

---

#### Q23: Watchdog Timer Best Practices

**Question**: Why is this watchdog implementation inadequate?

```c
// ❌ DON'T — Feeding watchdog unconditionally
void main_loop(void) {
    while (1) {
        read_sensors();
        process_data();
        send_data();
        feed_watchdog();  // Always fed — won't detect stuck tasks!
    }
}
```

**Answer:**

```c
// ✅ DO — Task health monitoring with watchdog
#define NUM_TASKS 3
volatile uint32_t task_alive_flags = 0;

// Each task sets its bit periodically
void vSensorTask(void *p) {
    while (1) {
        read_sensors();
        task_alive_flags |= (1 << 0);  // I'm alive!
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

void vCommTask(void *p) {
    while (1) {
        handle_communication();
        task_alive_flags |= (1 << 1);  // I'm alive!
        vTaskDelay(pdMS_TO_TICKS(200));
    }
}

// Watchdog task — only feeds if ALL tasks reported alive
void vWatchdogTask(void *p) {
    while (1) {
        if (task_alive_flags == ((1 << NUM_TASKS) - 1)) {
            HAL_IWDG_Refresh(&hiwdg);  // Feed only if all tasks alive
            task_alive_flags = 0;       // Reset for next check
        } else {
            // Some task is stuck! Let watchdog expire → system reset
            printf("Task stuck! Flags: 0x%lx\n", task_alive_flags);
        }
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}
```

---

#### Q24: DMA Transfer Management

**Question**: Why does DMA sometimes return corrupted data?

```c
// ❌ DON'T — Using DMA buffer before transfer completes
uint8_t rx_buffer[256];

void start_receive(void) {
    HAL_UART_Receive_DMA(&huart2, rx_buffer, 256);
}

void process(void) {
    // BUG: DMA may still be writing to rx_buffer!
    for (int i = 0; i < 256; i++) {
        process_byte(rx_buffer[i]);
    }
}
```

**Answer:**

```c
// ✅ DO — Double buffering with DMA
uint8_t rx_buffer[2][256];  // Two buffers
volatile uint8_t active_buffer = 0;
volatile uint8_t buffer_ready = 0;

void start_receive(void) {
    HAL_UART_Receive_DMA(&huart2, rx_buffer[active_buffer], 256);
}

// Called by HAL when DMA transfer complete
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart) {
    buffer_ready = active_buffer;          // Mark current buffer as ready
    active_buffer = 1 - active_buffer;     // Swap to other buffer
    HAL_UART_Receive_DMA(huart, rx_buffer[active_buffer], 256);  // Restart DMA
}

void vProcessTask(void *p) {
    while (1) {
        if (buffer_ready != 0xFF) {
            // Safe to process — DMA is writing to the OTHER buffer
            process_data(rx_buffer[buffer_ready], 256);
            buffer_ready = 0xFF;
        }
        vTaskDelay(pdMS_TO_TICKS(1));
    }
}
```

---

#### Q25: Endianness Pitfalls

**Question**: Why does network data appear corrupted?

```c
// ❌ DON'T — Ignoring endianness
// Network sends 0x12345678 (big-endian)
// ARM (little-endian) reads as 0x78563412!

uint32_t value;
memcpy(&value, network_buffer, 4);
printf("Value: 0x%08X\n", value);  // Wrong on little-endian!
```

**Answer:**

```c
// ✅ DO — Always convert between network and host byte order
#include <arpa/inet.h>  // For ntohl, htonl, ntohs, htons

uint32_t network_value;
memcpy(&network_value, network_buffer, 4);
uint32_t host_value = ntohl(network_value);  // Network-to-Host Long

// For sending:
uint32_t send_value = htonl(host_value);  // Host-to-Network Long
memcpy(send_buffer, &send_value, 4);

// ✅ DO — Or parse byte-by-byte (portable, no endian issues)
uint32_t parse_u32_be(const uint8_t *buf) {
    return ((uint32_t)buf[0] << 24) |
           ((uint32_t)buf[1] << 16) |
           ((uint32_t)buf[2] << 8)  |
           ((uint32_t)buf[3]);
}

void write_u32_be(uint8_t *buf, uint32_t val) {
    buf[0] = (val >> 24) & 0xFF;
    buf[1] = (val >> 16) & 0xFF;
    buf[2] = (val >> 8) & 0xFF;
    buf[3] = val & 0xFF;
}
```

---

### 🏁 BONUS: Quick Reference Cheat Sheets

---

#### Embedded "Do's" Checklist

- [x] Use `volatile` for all hardware registers and ISR-shared variables
- [x] Check return values of EVERY function call
- [x] Use bounded string operations (strncpy, snprintf)
- [x] Disable interrupts when accessing shared data (or use proper sync)
- [x] Use `FromISR` variants of RTOS APIs in interrupt handlers
- [x] Implement watchdog timers for safety-critical systems
- [x] Test edge cases: buffer full, resource unavailable, communication timeout
- [x] Profile stack usage and set appropriate stack sizes
- [x] Use static analysis tools (cppcheck, Coverity, PC-lint)
- [x] Document hardware register interactions
- [x] Handle endianness explicitly in protocol implementations
- [x] Debounce mechanical inputs
- [x] Implement error recovery for communication buses

#### Embedded "Don'ts" Checklist

- [ ] Never use `malloc`/`free` in hard real-time code (use pools or static allocation)
- [ ] Never call blocking functions from ISRs
- [ ] Never ignore compiler warnings
- [ ] Never use `float` on MCU without FPU (use fixed-point)
- [ ] Never busy-wait in RTOS tasks (use `vTaskDelay` or blocking primitives)
- [ ] Never leave unused interrupts enabled
- [ ] Never assume memory is initialized to zero
- [ ] Never cast away `volatile` or `const`
- [ ] Never use `printf` in production ISRs
- [ ] Never hard-code hardware addresses without `#define`
- [ ] Never forget to handle the error path

---

> [!NOTE]
> **Congratulations!** You've completed all 41 chapters. This tutorial has covered:
> - Operating System fundamentals (processes, scheduling, memory, file systems)
> - Linux internals (boot process, networking, security, systemd)
> - Linux kernel development (modules, drivers, synchronization, debugging)
> - Embedded systems (microcontrollers, serial protocols, RTOS, FreeRTOS)
> - Advanced topics (embedded networking, embedded Linux, system design)
> - 25 practical coding exercises with Do's and Don'ts
>
> **Next steps to become the king:**
> 1. Set up a real STM32 or ESP32 board and practice
> 2. Build a custom Linux kernel module
> 3. Create a FreeRTOS project with multiple tasks
> 4. Implement a sensor-to-cloud pipeline using MQTT
> 5. Contribute to open-source embedded projects
> 6. Read "Linux Device Drivers, 3rd Edition" (free online)
> 7. Read "The Art of Readable Code" for writing clean embedded C

---

*Tutorial created for the aspiring embedded + kernel + OS king. 👑*
