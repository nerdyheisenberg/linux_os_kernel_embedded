# Chapter 5: Deadlocks

> *"The only way to avoid deadlocks is to not have resources."* — Unknown Kernel Developer

---

## 5.1 What Is a Deadlock?

A **deadlock** is a situation where two or more processes are **permanently blocked**, each waiting for a resource held by another process in the group. No process can proceed.

### Real-World Analogy
Imagine a narrow bridge that can only fit one car. Car A enters from the left, Car B enters from the right. They meet in the middle. Neither can move forward (the other car is blocking), and neither can reverse (too narrow). They're stuck forever — that's a deadlock.

```
Thread A                    Thread B
────────                    ────────
lock(mutex_1)    ✓          
                            lock(mutex_2)    ✓
lock(mutex_2)    BLOCKED ←──── mutex_2 held by B
                            lock(mutex_1)    BLOCKED ←── mutex_1 held by A
                            
DEADLOCK — A waits for B, B waits for A, neither can proceed.
```

### Deadlock in Code

```c
pthread_mutex_t lock_a = PTHREAD_MUTEX_INITIALIZER;
pthread_mutex_t lock_b = PTHREAD_MUTEX_INITIALIZER;

void *thread_1(void *arg) {
    pthread_mutex_lock(&lock_a);
    printf("Thread 1 got lock_a\n");
    sleep(1);  // Makes deadlock almost guaranteed
    printf("Thread 1 waiting for lock_b...\n");
    pthread_mutex_lock(&lock_b);  // BLOCKS — thread_2 holds lock_b
    printf("Thread 1 got both locks\n");
    pthread_mutex_unlock(&lock_b);
    pthread_mutex_unlock(&lock_a);
    return NULL;
}

void *thread_2(void *arg) {
    pthread_mutex_lock(&lock_b);
    printf("Thread 2 got lock_b\n");
    sleep(1);
    printf("Thread 2 waiting for lock_a...\n");
    pthread_mutex_lock(&lock_a);  // BLOCKS — thread_1 holds lock_a
    printf("Thread 2 got both locks\n");
    pthread_mutex_unlock(&lock_a);
    pthread_mutex_unlock(&lock_b);
    return NULL;
}
// Both threads will hang forever!
```

---

## 5.2 Coffman Conditions (Four Necessary Conditions)

A deadlock can occur **if and only if** ALL four conditions hold simultaneously:

| Condition | Description | Example |
|-----------|-------------|---------|
| **Mutual Exclusion** | At least one resource is non-sharable | Only one thread can hold a mutex |
| **Hold and Wait** | A process holds resource(s) while waiting for more | Thread holds lock_a, waits for lock_b |
| **No Preemption** | Resources cannot be forcibly taken | OS can't take a mutex from a thread |
| **Circular Wait** | A cycle exists in the wait-for graph | A→B→C→A |

```
Circular Wait Example:
              ┌───────────────────┐
              ▼                   │
         ┌─────────┐        ┌─────────┐
         │Thread A  │───────→│Thread B  │
         │holds R1  │waits   │holds R2  │
         │waits R2  │for R2  │waits R1  │
         └─────────┘        └─────────┘
              │                   ▲
              └───────────────────┘
                   waits for R1
```

---

## 5.3 Deadlock Prevention

Break one or more of the four Coffman conditions:

### Break Mutual Exclusion
Make resources sharable. Example: Use read-write locks instead of exclusive locks — multiple readers can proceed simultaneously.

```c
// Instead of exclusive mutex for read-only data:
pthread_rwlock_t rwlock;
pthread_rwlock_rdlock(&rwlock);  // Multiple readers OK
// read shared data...
pthread_rwlock_unlock(&rwlock);
```

Limitation: Some resources (printers, write access) are inherently non-sharable.

### Break Hold and Wait
Require processes to request ALL resources at once before starting:

```c
// Request all locks at once (or none)
void acquire_all_or_none(pthread_mutex_t *locks[], int n) {
    while (1) {
        int got_all = 1;
        for (int i = 0; i < n; i++) {
            if (pthread_mutex_trylock(locks[i]) != 0) {
                // Failed to get lock i — release all previous locks
                for (int j = 0; j < i; j++) {
                    pthread_mutex_unlock(locks[j]);
                }
                got_all = 0;
                break;
            }
        }
        if (got_all) return;  // Got all locks!
        usleep(1000);         // Back off and retry
    }
}
```

Limitation: Reduces concurrency; processes may request resources they don't actually need yet.

### Break No Preemption
If a process can't get a resource, force it to release what it already holds:

```c
// Try to get lock_b. If fails, release lock_a and retry.
while (1) {
    pthread_mutex_lock(&lock_a);
    if (pthread_mutex_trylock(&lock_b) == 0) {
        break;  // Got both!
    }
    pthread_mutex_unlock(&lock_a);  // Release and retry
    usleep(rand() % 1000);          // Random backoff
}
```

### Break Circular Wait (Most Practical!)
Impose a **total ordering** on resources. Always acquire locks in the same order:

```c
// DEFINE AN ORDER: lock_a (order 1) < lock_b (order 2)

// Thread 1: Always acquire in order
pthread_mutex_lock(&lock_a);   // Lower order first
pthread_mutex_lock(&lock_b);   // Higher order second
// ... work ...
pthread_mutex_unlock(&lock_b);
pthread_mutex_unlock(&lock_a);

// Thread 2: SAME order!
pthread_mutex_lock(&lock_a);   // Lower order first
pthread_mutex_lock(&lock_b);   // Higher order second
// ... work ...
pthread_mutex_unlock(&lock_b);
pthread_mutex_unlock(&lock_a);

// No circular wait possible!
```

> [!TIP]
> **Resource ordering** is the most widely used deadlock prevention technique in practice. The Linux kernel uses it extensively (with lockdep to verify at runtime).

---

## 5.4 Deadlock Avoidance: Banker's Algorithm

Instead of preventing deadlocks structurally, **avoid** them dynamically by checking if granting a request keeps the system in a **safe state**.

### Safe State
A state is **safe** if there exists a sequence in which ALL processes can finish (even if each requests its maximum remaining resources).

```
Available: A=3, B=3, C=2

Process  Allocation  Max     Need (= Max - Allocation)
         A  B  C     A B C    A B C
P0       0  1  0     7 5 3    7 4 3
P1       2  0  0     3 2 2    1 2 2
P2       3  0  2     9 0 2    6 0 0
P3       2  1  1     2 2 2    0 1 1
P4       0  0  2     4 3 3    4 3 1

Can we find a safe sequence?
1. P1 needs (1,2,2) ≤ Available (3,3,2) ✓ → Run P1, release (2,0,0) → Available (5,3,2)
2. P3 needs (0,1,1) ≤ Available (5,3,2) ✓ → Run P3, release (2,1,1) → Available (7,4,3)
3. P4 needs (4,3,1) ≤ Available (7,4,3) ✓ → Run P4, release (0,0,2) → Available (7,4,5)
4. P2 needs (6,0,0) ≤ Available (7,4,5) ✓ → Run P2, release (3,0,2) → Available (10,4,7)
5. P0 needs (7,4,3) ≤ Available (10,4,7) ✓ → Run P0

Safe sequence: <P1, P3, P4, P2, P0> → System is SAFE!
```

### Algorithm Implementation

```c
#define N_PROCESSES 5
#define N_RESOURCES 3

int available[N_RESOURCES] = {3, 3, 2};
int maximum[N_PROCESSES][N_RESOURCES] = {
    {7,5,3}, {3,2,2}, {9,0,2}, {2,2,2}, {4,3,3}
};
int allocation[N_PROCESSES][N_RESOURCES] = {
    {0,1,0}, {2,0,0}, {3,0,2}, {2,1,1}, {0,0,2}
};
int need[N_PROCESSES][N_RESOURCES]; // = maximum - allocation

int is_safe() {
    int work[N_RESOURCES];
    int finish[N_PROCESSES];
    memcpy(work, available, sizeof(available));
    memset(finish, 0, sizeof(finish));

    int count = 0;
    while (count < N_PROCESSES) {
        int found = 0;
        for (int i = 0; i < N_PROCESSES; i++) {
            if (!finish[i]) {
                int can_run = 1;
                for (int j = 0; j < N_RESOURCES; j++) {
                    if (need[i][j] > work[j]) {
                        can_run = 0;
                        break;
                    }
                }
                if (can_run) {
                    for (int j = 0; j < N_RESOURCES; j++)
                        work[j] += allocation[i][j];
                    finish[i] = 1;
                    found = 1;
                    count++;
                    printf("Process P%d can finish\n", i);
                }
            }
        }
        if (!found) return 0; // UNSAFE!
    }
    return 1; // SAFE
}
```

---

## 5.5 Deadlock Detection and Recovery

If prevention and avoidance are too costly, allow deadlocks to occur and **detect** them:

### Wait-For Graph
```
No deadlock:             Deadlock (cycle!):
P1 → P2 → P3            P1 → P2
                          ↑     ↓
                         P4 ← P3
```

Build a wait-for graph and check for cycles periodically.

### Recovery Strategies

| Strategy | Description | Drawback |
|----------|-------------|----------|
| **Kill all deadlocked processes** | Drastic but simple | All work lost |
| **Kill one process at a time** | Less drastic, re-check after each kill | Slow |
| **Resource preemption** | Take resource from one process | May corrupt state |
| **Rollback** | Save checkpoints, roll back to safe state | Expensive |

---

## 5.6 Deadlocks in the Linux Kernel

Linux uses **lockdep** — a runtime lock dependency validator:

```bash
# Enable in kernel config:
CONFIG_PROVE_LOCKING=y
CONFIG_DEBUG_LOCK_ALLOC=y
CONFIG_LOCKDEP=y

# lockdep detects:
# - Inconsistent lock ordering
# - Lock acquired in wrong order
# - Recursive locking of non-recursive locks
# - Locks held across sleep operations

# View lockdep output:
dmesg | grep lockdep
cat /proc/lockdep_stats
```

When lockdep detects a potential deadlock, it prints a detailed report including the lock chain that would cause the deadlock.

---

## 5.7 Exercises

1. Given processes P1-P4 and resources R1-R3 with the following allocation, determine if a deadlock exists using the wait-for graph method.
2. Implement the Banker's algorithm in C. Test it with the example from section 5.4.
3. Modify the deadlock example in section 5.1 to prevent deadlock using resource ordering.
4. Research a real-world deadlock incident (databases, operating systems, or distributed systems) and write a short report on what caused it and how it was fixed.

---

**Next Chapter**: [Chapter 6: Memory Management →](./06_Memory_Management.md)
