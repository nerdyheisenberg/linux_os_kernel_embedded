# Chapter 3: CPU Scheduling

> *"The key to making programs run fast is to make them do practically nothing."* — Mike Haertel (creator of GNU grep)

---

## 3.1 Why Scheduling Matters

Your computer has a limited number of CPUs (say 4 cores), but might be running 200+ processes. The **CPU scheduler** decides which processes get to run on which cores, and for how long.

A good scheduler must balance competing goals:

| Goal | Description | Who Cares? |
|------|-------------|------------|
| **CPU Utilization** | Keep the CPU busy (not idle) | System administrators |
| **Throughput** | Maximize processes completed per time unit | Batch processing |
| **Turnaround Time** | Minimize total time from submission to completion | Batch users |
| **Waiting Time** | Minimize time spent in the ready queue | Everyone |
| **Response Time** | Minimize time from request to first output | Interactive users |
| **Fairness** | Give every process a fair share of CPU | Everyone |

> [!NOTE]
> These goals often conflict! Optimizing for throughput might hurt response time. The scheduler must make tradeoffs based on the system's purpose.

---

## 3.2 CPU Burst and I/O Burst

Processes alternate between:
- **CPU bursts**: Periods of computation (crunching numbers)
- **I/O bursts**: Periods of waiting for I/O (disk, network, keyboard)

```
Process lifecycle:
[CPU burst] → [I/O burst] → [CPU burst] → [I/O burst] → ... → [CPU burst] → exit

CPU-bound process:  ████████░████████░████████░████████   (long CPU bursts)
I/O-bound process:  ██░░░░░██░░░░░██░░░░░██░░░░░██       (short CPU, long I/O)
```

**I/O-bound processes** spend most of their time waiting for I/O. They need the CPU only briefly but frequently. Give them **high priority** so they can quickly process their I/O completion and go back to waiting.

**CPU-bound processes** use long CPU bursts. They can tolerate waiting a bit longer.

---

## 3.3 Preemptive vs Non-Preemptive Scheduling

### Non-Preemptive (Cooperative)
Once a process gets the CPU, it runs until it:
- Voluntarily yields (calls `yield()`)
- Terminates
- Blocks on I/O

The OS **cannot** take the CPU away.

**Problem**: A badly written process can hog the CPU forever (and nobody else can run, including the OS!)

### Preemptive
The OS can **forcibly take the CPU** from a running process (via a timer interrupt) and give it to another process.

**All modern general-purpose OSes use preemptive scheduling.**

```
Non-Preemptive:
CPU: |----Process A (20ms)----|--B (5ms)--|--C (8ms)--|
     A runs until it's done. B waits 20ms even though it's short.

Preemptive (quantum = 5ms):
CPU: |A 5ms|B 5ms|C 5ms|A 5ms|B done|C 3ms|A 5ms|A 5ms|
     Everyone gets fair turns. B finishes much sooner!
```

---

## 3.4 Scheduling Algorithms

### First Come First Served (FCFS)

The simplest algorithm: processes run in the order they arrive.

```
Process  Arrival Time  Burst Time
P1       0             24
P2       0              3
P3       0              3

FCFS Order: P1, P2, P3

Gantt Chart:
|----------P1----------|--P2--|--P3--|
0                      24    27     30

Waiting Time:
  P1: 0    (started immediately)
  P2: 24   (waited for P1 to finish)
  P3: 27   (waited for P1 and P2)

Average Waiting Time = (0 + 24 + 27) / 3 = 17.0
```

**Convoy Effect**: Short processes stuck behind a long one, like being stuck behind a slow truck on a single-lane road.

If we rearrange: P2, P3, P1:
```
|P2|P3|----------P1----------|
0  3  6                      30

Average Waiting Time = (6 + 0 + 3) / 3 = 3.0   ← Much better!
```

### Shortest Job First (SJF)

Always run the process with the shortest CPU burst next.

```
Process  Burst Time
P1       6
P2       8
P3       7
P4       3

SJF Order: P4(3) → P1(6) → P3(7) → P2(8)

|--P4--|----P1----|-----P3-----|-------P2--------|
0      3          9           16                 24

Waiting Time:
  P4: 0
  P1: 3
  P3: 9
  P2: 16

Average Waiting Time = (0 + 3 + 9 + 16) / 4 = 7.0
```

SJF is provably **optimal** for average waiting time. But there's a catch: **how do you know the burst time in advance?** You don't! You can only estimate it.

**Exponential Moving Average** prediction:
```
τ(n+1) = α × t(n) + (1 - α) × τ(n)

Where:
  τ(n+1) = predicted next burst
  t(n)   = actual last burst
  τ(n)   = previous prediction
  α      = weight (typically 0.5)

Example:
  τ(0) = 10 (initial guess)
  t(0) = 6  (actual was 6)
  τ(1) = 0.5 × 6 + 0.5 × 10 = 8
  t(1) = 4  (actual was 4)
  τ(2) = 0.5 × 4 + 0.5 × 8 = 6
```

### Shortest Remaining Time First (SRTF)

Preemptive version of SJF. If a new process arrives with a shorter remaining burst than the current process, preempt!

```
Process  Arrival  Burst
P1       0        8
P2       1        4
P3       2        9
P4       3        5

Time 0: P1 arrives (burst 8), only process → runs
Time 1: P2 arrives (burst 4). P1 has 7 remaining. 4 < 7 → PREEMPT P1, run P2
Time 2: P3 arrives (burst 9). P2 has 3 remaining. 3 < 9 → P2 continues
Time 3: P4 arrives (burst 5). P2 has 2 remaining. 2 < 5 → P2 continues
Time 5: P2 finishes. Ready: P1(7), P3(9), P4(5). Shortest is P4(5) → run P4
Time 10: P4 finishes. Ready: P1(7), P3(9). Shortest is P1(7) → run P1
Time 17: P1 finishes. Run P3(9)
Time 26: P3 finishes

|P1|---P2---|----P4----|------P1------|--------P3--------|
0  1        5         10            17                  26

Average Waiting Time = ((10-1) + (1-1) + (17-2) + (5-3)) / 4
                     = (9 + 0 + 15 + 2) / 4 = 6.5
```

### Round Robin (RR)

Each process gets a fixed **time quantum** (e.g., 4ms). After the quantum expires, the process is preempted and placed at the end of the ready queue.

```
Process  Burst Time    (Quantum = 4)
P1       24
P2       3
P3       3

|P1 |P2 |P3 |P1 |P1 |P1 |P1 |P1 |
0   4   7  10  14  18  22  26  30

P2 finishes at time 7  (burst was 3, less than quantum)
P3 finishes at time 10 (burst was 3, less than quantum)
P1 finishes at time 30 (needed 24ms total, ran in 4ms chunks)

Waiting Time:
  P1: (0) + (10-4) + ... = 6 total time in ready queue
  P2: 4
  P3: 7

Average Waiting Time = (6 + 4 + 7) / 3 = 5.67
```

**Quantum size matters enormously:**

| Quantum | Effect |
|---------|--------|
| Very large (∞) | Degenerates to FCFS |
| Very small (→0) | Too much context switch overhead (every few µs!) |
| Typical | 10-100 ms |

> [!TIP]
> Rule of thumb: The quantum should be large enough that ~80% of CPU bursts complete within one quantum.

### Priority Scheduling

Each process has a priority number. The highest-priority process runs first.

```
Process  Burst  Priority (lower = higher priority)
P1       10     3
P2        1     1  ← Highest priority
P3        2     4
P4        1     5
P5        5     2

Order: P2(1) → P5(2) → P1(3) → P3(4) → P4(5)

|P2|----P5----|--------P1--------|--P3--|P4|
0  1          6                 16     18  19
```

**Problem: Starvation!** Low-priority processes may never run if high-priority processes keep arriving.

**Solution: Aging** — Gradually increase the priority of waiting processes. If a process waits long enough, it eventually becomes the highest priority.

```
Time 0:   P_low priority = 10
Time 10:  P_low priority = 9   (aged by 1)
Time 20:  P_low priority = 8
...
Time 100: P_low priority = 0   (now highest priority!)
```

### Multilevel Queue Scheduling

Different types of processes in different queues, each with its own scheduling algorithm:

```
┌──────────────────────────────────────────┐
│ Queue 1: System Processes (highest)      │ ← Priority scheduling
│   [init] [kernel threads]                │
├──────────────────────────────────────────┤
│ Queue 2: Interactive Processes           │ ← Round Robin (small quantum)
│   [text editor] [shell]                  │
├──────────────────────────────────────────┤
│ Queue 3: Batch Processes (lowest)        │ ← FCFS
│   [compiler] [data processing]           │
└──────────────────────────────────────────┘

Higher-priority queue always runs first.
Lower queues only run when all higher queues are empty.
```

### Multilevel Feedback Queue (MLFQ)

The most sophisticated algorithm — processes can **move between queues** based on behavior:

```
Queue 0 (Highest Priority) ── Round Robin, quantum = 8ms
   │
   │ If process uses full quantum → demote to Queue 1
   │ (it's CPU-bound, lower its priority)
   │
Queue 1 ── Round Robin, quantum = 16ms
   │
   │ If process uses full quantum → demote to Queue 2
   │
Queue 2 (Lowest Priority) ── FCFS
   │
   └── Periodic boost: move ALL processes to Queue 0
       (prevents starvation)

I/O-bound processes:
  - They give up CPU before quantum expires (I/O wait)
  - They STAY in high-priority queues
  - They get good response time ✓

CPU-bound processes:
  - They use full quantum
  - They get demoted to lower queues
  - They still get CPU time, just less frequently
```

---

## 3.5 Linux CFS (Completely Fair Scheduler)

Since Linux 2.6.23 (2007), the default scheduler is **CFS** — Completely Fair Scheduler. It doesn't use fixed time quanta or priority queues in the traditional sense.

### Core Concept: Virtual Runtime (vruntime)

CFS tracks how much CPU time each task has received using **virtual runtime** (`vruntime`). The task with the **smallest vruntime** is chosen to run next.

```
vruntime increases when a task runs:
  delta_vruntime = delta_exec × (NICE_0_WEIGHT / task_weight)

Higher-priority tasks (lower nice) have higher weight,
  → their vruntime increases SLOWER
  → they get MORE CPU time before another task has lower vruntime

Lower-priority tasks (higher nice) have lower weight,
  → their vruntime increases FASTER
  → they get LESS CPU time
```

### Nice Values and Weights

```bash
# Nice values range from -20 (highest priority) to +19 (lowest priority)
# Default is 0

nice -n 10 ./my_program      # Start with lower priority
renice -n -5 -p 1234         # Change running process priority

# Weight table (simplified):
# Nice -20: weight = 88761  (gets ~88x more CPU than nice 0)
# Nice -10: weight = 9548
# Nice   0: weight = 1024   (baseline)
# Nice  10: weight = 110
# Nice  19: weight = 15     (gets ~1/68 of nice 0)
```

### Red-Black Tree

CFS stores all runnable tasks in a **red-black tree** (self-balancing BST) keyed by `vruntime`:

```
            vruntime=50
           /          \
    vruntime=30     vruntime=70
       /    \          /    \
   vr=20  vr=40    vr=60  vr=80

Leftmost node (vruntime=20) = next task to run
Insertion: O(log n)
Removal: O(log n)
Finding minimum: O(1) — cached
```

```c
// Simplified CFS pick_next_task
struct task_struct *pick_next_task_fair(struct rq *rq) {
    struct cfs_rq *cfs_rq = &rq->cfs;
    struct sched_entity *se;

    // Get the leftmost (minimum vruntime) node in the red-black tree
    se = __pick_first_entity(cfs_rq);  // O(1) — cached

    return task_of(se);
}
```

### CFS Time Slice Calculation

CFS doesn't use fixed time slices. Instead, it calculates a **target latency** and divides it among all runnable tasks proportional to their weights:

```
Target Latency = max(6ms, nr_running × 0.75ms)

Example with 4 tasks (all nice 0):
  Target Latency = max(6ms, 4 × 0.75ms) = 6ms
  Each task gets: 6ms / 4 = 1.5ms

Example with 4 tasks (different nice values):
  Task A (nice -5): weight = 3121
  Task B (nice  0): weight = 1024
  Task C (nice  5): weight = 335
  Task D (nice 10): weight = 110
  Total weight = 4590

  Task A gets: 6ms × (3121/4590) = 4.08ms
  Task B gets: 6ms × (1024/4590) = 1.34ms
  Task C gets: 6ms × (335/4590)  = 0.44ms
  Task D gets: 6ms × (110/4590)  = 0.14ms
```

---

## 3.6 Real-Time Scheduling in Linux

Linux supports real-time scheduling policies alongside CFS:

| Policy | Type | Description |
|--------|------|-------------|
| `SCHED_OTHER` | Normal | CFS (default) |
| `SCHED_BATCH` | Normal | CFS, optimized for batch (no preemption bonus) |
| `SCHED_IDLE` | Normal | Runs only when nothing else needs CPU |
| `SCHED_FIFO` | Real-time | Fixed priority, runs until it blocks or yields |
| `SCHED_RR` | Real-time | Fixed priority, with Round Robin among same-priority |
| `SCHED_DEADLINE` | Real-time | Earliest Deadline First (EDF) |

Real-time tasks (SCHED_FIFO/RR) **always** preempt normal tasks (SCHED_OTHER).

```c
#include <sched.h>

// Set real-time priority
struct sched_param param;
param.sched_priority = 50;  // 1-99 (99 = highest)
sched_setscheduler(0, SCHED_FIFO, &param);  // 0 = current process

// Check scheduling policy
int policy = sched_getscheduler(0);
```

```bash
# Run a process with real-time priority
sudo chrt -f 50 ./my_realtime_program     # SCHED_FIFO, priority 50
sudo chrt -r 50 ./my_realtime_program     # SCHED_RR, priority 50

# Check scheduling info
chrt -p <PID>
```

---

## 3.7 Multiprocessor Scheduling

Modern systems have multiple CPUs/cores. This adds complexity:

### CPU Affinity
Bind a process to specific CPUs:

```c
#include <sched.h>

cpu_set_t cpuset;
CPU_ZERO(&cpuset);
CPU_SET(0, &cpuset);    // Allow CPU 0
CPU_SET(2, &cpuset);    // Allow CPU 2

sched_setaffinity(0, sizeof(cpuset), &cpuset);  // 0 = current process
```

```bash
# Set CPU affinity
taskset -c 0,2 ./my_program       # Run on CPUs 0 and 2 only
taskset -p -c 0-3 <PID>           # Set running process to CPUs 0-3
```

### Load Balancing
The scheduler periodically checks if CPUs have uneven loads and **migrates** tasks between them.

### NUMA (Non-Uniform Memory Access)
On multi-socket systems, each CPU socket has its own local memory. Accessing remote memory is slower:

```
┌─────────────────┐        ┌─────────────────┐
│    Socket 0     │        │    Socket 1     │
│  ┌───┐ ┌───┐   │        │  ┌───┐ ┌───┐   │
│  │C0 │ │C1 │   │        │  │C2 │ │C3 │   │
│  └───┘ └───┘   │        │  └───┘ └───┘   │
│  ┌───────────┐  │ Inter- │  ┌───────────┐  │
│  │ Local RAM │  │connect │  │ Local RAM │  │
│  │   (fast)  │←─┼────────┼─→│   (fast)  │  │
│  └───────────┘  │ (slow) │  └───────────┘  │
└─────────────────┘        └─────────────────┘

C0 accessing local RAM: ~100 ns
C0 accessing remote RAM: ~200 ns (2x slower!)
```

The scheduler tries to keep tasks on the same NUMA node as their memory.

---

## 3.8 Exercises

### Calculation Problems

**Problem 1**: Given these processes with FCFS scheduling, calculate average waiting time and turnaround time:

| Process | Arrival Time | Burst Time |
|---------|-------------|-----------|
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 8 |
| P4 | 3 | 6 |

**Problem 2**: Repeat Problem 1 with SJF (non-preemptive) and SRTF (preemptive).

**Problem 3**: Repeat Problem 1 with Round Robin (quantum = 3).

**Problem 4**: Calculate CFS time slices for 3 tasks with nice values -5, 0, and +5, target latency = 6ms.

### Coding Exercises

**Exercise 1**: Write a program that simulates FCFS, SJF, and Round Robin scheduling. It should:
- Accept process burst times as input
- Display the Gantt chart
- Calculate average waiting time and turnaround time

**Exercise 2**: Write a C program that creates two threads: one I/O-bound (mostly sleeping) and one CPU-bound (tight loop). Use `nice` or `sched_setscheduler` to observe how scheduling priority affects their execution.

### Hands-On

```bash
# Observe the scheduler in action
watch -n 1 'cat /proc/loadavg'     # System load average
vmstat 1 10                         # CPU usage over 10 seconds
mpstat -P ALL 1                     # Per-CPU utilization
pidstat 1                           # Per-process CPU usage
```

---

**Next Chapter**: [Chapter 4: Process Synchronization →](./04_Process_Synchronization.md)
