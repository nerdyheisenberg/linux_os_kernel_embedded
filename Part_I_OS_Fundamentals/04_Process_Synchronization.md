# Chapter 4: Process Synchronization

> *"Concurrency is not parallelism, but it enables parallelism."* — Rob Pike

---

## 4.1 The Problem: Race Conditions

When multiple threads or processes access **shared data** concurrently, the result depends on the **timing** of their execution. This unpredictable behavior is called a **race condition**.

### A Simple Example

```c
// Two threads incrementing a shared counter
int counter = 0;  // Shared between threads

void *increment(void *arg) {
    for (int i = 0; i < 1000000; i++) {
        counter++;  // NOT atomic! This is actually 3 operations:
        // 1. LOAD counter from memory into register
        // 2. ADD 1 to register
        // 3. STORE register back to memory
    }
    return NULL;
}

int main() {
    pthread_t t1, t2;
    pthread_create(&t1, NULL, increment, NULL);
    pthread_create(&t2, NULL, increment, NULL);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);

    printf("Counter = %d (expected 2000000)\n", counter);
    // Actual output: 1324876, 1567432, 1892341, ... (different every time!)
    return 0;
}
```

### Why Does This Happen?

```
Thread A                    Thread B                 counter (in memory)
────────                    ────────                 ──────────────────
                                                     counter = 0
LOAD counter (0)                                     
                            LOAD counter (0)         
ADD 1 (register = 1)                                
                            ADD 1 (register = 1)    
STORE counter (1)                                    counter = 1
                            STORE counter (1)        counter = 1
                                                     
Expected: 2, Got: 1 ← RACE CONDITION!

Both threads loaded 0, both incremented to 1, both stored 1.
One increment was LOST.
```

This is called a **lost update** problem. In real systems, race conditions can cause:
- Corrupted data
- Security vulnerabilities (TOCTOU attacks)
- System crashes
- Incorrect financial transactions
- Rocket failures (Therac-25 radiation overdose, 1985-1987)

---

## 4.2 The Critical Section Problem

A **critical section** is a segment of code where shared data is accessed. The **critical section problem** is designing a protocol so that processes can cooperate correctly.

### Requirements for a Solution

Any valid solution must satisfy ALL three properties:

1. **Mutual Exclusion**: At most one process can be in its critical section at any time.

2. **Progress**: If no process is in the critical section and some processes wish to enter, the selection cannot be postponed indefinitely.

3. **Bounded Waiting**: There exists a bound on the number of times other processes can enter their critical section after a process has made a request and before it is granted.

### General Structure

```c
while (true) {
    // ENTRY SECTION — request permission to enter
    enter_critical_section();

    // CRITICAL SECTION — access shared data
    shared_data++;  // Only one thread here at a time!

    // EXIT SECTION — release permission
    exit_critical_section();

    // REMAINDER SECTION — non-critical work
    do_other_work();
}
```

---

## 4.3 Peterson's Algorithm (Software Solution)

An elegant solution for two processes using only shared memory:

```c
// Peterson's Algorithm — for two processes (P0 and P1)
volatile int flag[2] = {0, 0};  // flag[i] = 1 means Pi wants to enter
volatile int turn;               // Whose turn it is

void enter_critical_section(int i) {
    int j = 1 - i;          // The other process
    flag[i] = 1;            // I want to enter
    turn = j;               // Give the other process a chance
    while (flag[j] && turn == j) {
        // Busy wait — spin until it's safe to enter
    }
}

void exit_critical_section(int i) {
    flag[i] = 0;            // I'm done
}

// Process 0:
void process0() {
    while (1) {
        enter_critical_section(0);
        // Critical section
        counter++;
        exit_critical_section(0);
        // Remainder section
    }
}

// Process 1:
void process1() {
    while (1) {
        enter_critical_section(1);
        // Critical section
        counter++;
        exit_critical_section(1);
        // Remainder section
    }
}
```

> [!WARNING]
> Peterson's algorithm requires **sequential consistency** in memory ordering. On modern CPUs with out-of-order execution and store buffers, you need **memory barriers** (or just use proper synchronization primitives).

---

## 4.4 Hardware Solutions

### Test-and-Set (Atomic Instruction)

```c
// Hardware provides an ATOMIC test-and-set instruction
// This is done in a SINGLE, uninterruptible CPU instruction
bool test_and_set(bool *target) {
    bool old = *target;
    *target = true;
    return old;
    // All three operations happen ATOMICALLY
}

// Using test-and-set for mutual exclusion:
volatile bool lock = false;

void enter_critical_section() {
    while (test_and_set(&lock)) {
        // Busy wait (spin) until lock is false
    }
    // We set lock to true — we're in!
}

void exit_critical_section() {
    lock = false;
}
```

### Compare-and-Swap (CAS)

More flexible than test-and-set:

```c
// Atomically: if *ptr == expected, set *ptr = new_value; return old value
int compare_and_swap(int *ptr, int expected, int new_value) {
    int old = *ptr;
    if (old == expected) {
        *ptr = new_value;
    }
    return old;
    // All of the above happens ATOMICALLY
}

// Lock-free counter increment using CAS:
void atomic_increment(int *counter) {
    int old_val, new_val;
    do {
        old_val = *counter;
        new_val = old_val + 1;
    } while (compare_and_swap(counter, old_val, new_val) != old_val);
    // Retry if another thread changed the value between read and CAS
}
```

On x86, this is the `CMPXCHG` instruction. On ARM, it's `LDREX`/`STREX` (Load-Linked/Store-Conditional).

---

## 4.5 Mutex (Mutual Exclusion Lock)

A **mutex** is a synchronization primitive that provides mutual exclusion. Only one thread can hold the mutex at a time.

```c
#include <pthread.h>
#include <stdio.h>

pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
int shared_counter = 0;

void *increment(void *arg) {
    for (int i = 0; i < 1000000; i++) {
        pthread_mutex_lock(&lock);       // ACQUIRE — blocks if held by another
        shared_counter++;                 // CRITICAL SECTION
        pthread_mutex_unlock(&lock);     // RELEASE — wake up waiters
    }
    return NULL;
}

int main() {
    pthread_t t1, t2;
    pthread_create(&t1, NULL, increment, NULL);
    pthread_create(&t2, NULL, increment, NULL);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    printf("Counter = %d (expected 2000000)\n", shared_counter);
    // Output: Counter = 2000000 ✓ CORRECT!
    return 0;
}
```

### Mutex Properties

| Property | Description |
|----------|-------------|
| **Ownership** | Only the thread that locked can unlock |
| **Non-recursive** (default) | Same thread locking twice = deadlock! |
| **Blocking** | Waiting thread sleeps (doesn't spin) |

```c
// Recursive mutex — same thread can lock multiple times
pthread_mutex_t rmutex;
pthread_mutexattr_t attr;
pthread_mutexattr_init(&attr);
pthread_mutexattr_settype(&attr, PTHREAD_MUTEX_RECURSIVE);
pthread_mutex_init(&rmutex, &attr);

// Now this is safe:
pthread_mutex_lock(&rmutex);
pthread_mutex_lock(&rmutex);   // Same thread — OK! Lock count = 2
// ...
pthread_mutex_unlock(&rmutex); // Lock count = 1
pthread_mutex_unlock(&rmutex); // Lock count = 0 — actually unlocked

// Trylock — non-blocking
if (pthread_mutex_trylock(&lock) == 0) {
    // Got the lock
    // ... critical section ...
    pthread_mutex_unlock(&lock);
} else {
    // Lock was held — do something else
}
```

---

## 4.6 Semaphores

Invented by Edsger Dijkstra in 1965. A semaphore is an integer variable with two atomic operations:

```c
// P (wait/down/acquire) — originally "proberen" (Dutch: to test)
wait(S) {
    while (S <= 0) {
        // block (sleep)
    }
    S--;
}

// V (signal/up/release) — originally "verhogen" (Dutch: to increment)
signal(S) {
    S++;
    // wake up one blocked process if any
}
```

### Binary Semaphore (value 0 or 1)
Acts like a mutex (but without ownership — any thread can signal):

```c
#include <semaphore.h>

sem_t binary_sem;
sem_init(&binary_sem, 0, 1);  // Initial value = 1 (unlocked)

// Thread A:
sem_wait(&binary_sem);    // Value: 1 → 0 (enters)
// Critical section
sem_post(&binary_sem);    // Value: 0 → 1 (exits)

// Thread B:
sem_wait(&binary_sem);    // If value is 0, BLOCKS until Thread A posts
// Critical section
sem_post(&binary_sem);
```

### Counting Semaphore
Controls access to a resource with multiple instances:

```c
sem_t pool_sem;
sem_init(&pool_sem, 0, 5);  // 5 database connections available

void *worker(void *arg) {
    sem_wait(&pool_sem);       // Acquire a connection (decrements)
    // If 5 threads are using connections, 6th thread blocks here

    use_database_connection();

    sem_post(&pool_sem);       // Release connection (increments)
    return NULL;
}
```

### Semaphore vs Mutex — When to Use Which?

| Feature | Mutex | Semaphore |
|---------|-------|-----------|
| **Ownership** | Yes — only locker can unlock | No — any thread can signal |
| **Purpose** | Mutual exclusion | Signaling / counting |
| **Count** | 0 or 1 | 0 to N |
| **Priority inheritance** | Yes (in some implementations) | No |
| **Use case** | Protecting shared data | Producer-consumer, rate limiting |

---

## 4.7 Classic Synchronization Problems

### Producer-Consumer (Bounded Buffer)

A classic problem: one thread produces data, another consumes it, with a fixed-size buffer between them.

```c
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>
#include <semaphore.h>
#include <unistd.h>

#define BUFFER_SIZE 5

int buffer[BUFFER_SIZE];
int in = 0, out = 0;

sem_t empty_slots;   // Counts available empty slots
sem_t full_slots;    // Counts available full slots
pthread_mutex_t mutex;  // Protects buffer access

void *producer(void *arg) {
    int id = *(int *)arg;
    for (int i = 0; i < 10; i++) {
        int item = rand() % 100;

        sem_wait(&empty_slots);          // Wait for an empty slot
        pthread_mutex_lock(&mutex);      // Lock buffer access

        buffer[in] = item;
        printf("Producer %d: put %d at position %d\n", id, item, in);
        in = (in + 1) % BUFFER_SIZE;

        pthread_mutex_unlock(&mutex);    // Unlock buffer
        sem_post(&full_slots);           // Signal that a slot is full

        usleep(rand() % 500000);        // Random delay
    }
    return NULL;
}

void *consumer(void *arg) {
    int id = *(int *)arg;
    for (int i = 0; i < 10; i++) {
        sem_wait(&full_slots);           // Wait for a full slot
        pthread_mutex_lock(&mutex);

        int item = buffer[out];
        printf("Consumer %d: got %d from position %d\n", id, item, out);
        out = (out + 1) % BUFFER_SIZE;

        pthread_mutex_unlock(&mutex);
        sem_post(&empty_slots);          // Signal that a slot is empty

        usleep(rand() % 800000);
    }
    return NULL;
}

int main() {
    sem_init(&empty_slots, 0, BUFFER_SIZE);  // All slots empty initially
    sem_init(&full_slots, 0, 0);             // No items initially
    pthread_mutex_init(&mutex, NULL);

    int ids[] = {1, 2};
    pthread_t prod1, prod2, cons1, cons2;

    pthread_create(&prod1, NULL, producer, &ids[0]);
    pthread_create(&prod2, NULL, producer, &ids[1]);
    pthread_create(&cons1, NULL, consumer, &ids[0]);
    pthread_create(&cons2, NULL, consumer, &ids[1]);

    pthread_join(prod1, NULL);
    pthread_join(prod2, NULL);
    pthread_join(cons1, NULL);
    pthread_join(cons2, NULL);

    sem_destroy(&empty_slots);
    sem_destroy(&full_slots);
    pthread_mutex_destroy(&mutex);
    return 0;
}
```

### Readers-Writers Problem

Multiple readers can read simultaneously, but a writer needs exclusive access.

```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

int shared_data = 0;
int reader_count = 0;

pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;        // Protects reader_count
pthread_mutex_t rw_lock = PTHREAD_MUTEX_INITIALIZER;      // Writer lock

void *reader(void *arg) {
    int id = *(int *)arg;
    while (1) {
        pthread_mutex_lock(&mutex);
        reader_count++;
        if (reader_count == 1) {
            pthread_mutex_lock(&rw_lock);    // First reader locks out writers
        }
        pthread_mutex_unlock(&mutex);

        // === READING (multiple readers can be here simultaneously) ===
        printf("Reader %d reads: %d (total readers: %d)\n",
               id, shared_data, reader_count);

        pthread_mutex_lock(&mutex);
        reader_count--;
        if (reader_count == 0) {
            pthread_mutex_unlock(&rw_lock);  // Last reader lets writers in
        }
        pthread_mutex_unlock(&mutex);

        usleep(100000);
    }
    return NULL;
}

void *writer(void *arg) {
    int id = *(int *)arg;
    while (1) {
        pthread_mutex_lock(&rw_lock);    // Exclusive access
        
        // === WRITING (only one writer, no readers) ===
        shared_data++;
        printf("Writer %d wrote: %d\n", id, shared_data);
        
        pthread_mutex_unlock(&rw_lock);
        
        usleep(200000);
    }
    return NULL;
}
```

> [!WARNING]
> The above solution is **reader-preferred** — continuous readers can starve writers. A **writer-preferred** variant uses an additional semaphore to give priority to waiting writers.

### Dining Philosophers Problem

5 philosophers sit at a table. Each needs 2 forks (shared with neighbors) to eat. Classic deadlock scenario!

```
       P0
    f4    f0
  P4        P1
    f3    f1
       P3
      f2
       P2
```

```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

#define N 5
pthread_mutex_t forks[N];

void *philosopher(void *arg) {
    int id = *(int *)arg;
    int left = id;
    int right = (id + 1) % N;

    while (1) {
        printf("Philosopher %d is thinking\n", id);
        usleep(rand() % 1000000);

        // To prevent deadlock: one philosopher picks up forks in reverse order
        if (id == N - 1) {
            // Last philosopher picks right fork first (breaks circular wait)
            pthread_mutex_lock(&forks[right]);
            pthread_mutex_lock(&forks[left]);
        } else {
            pthread_mutex_lock(&forks[left]);
            pthread_mutex_lock(&forks[right]);
        }

        printf("Philosopher %d is eating 🍝\n", id);
        usleep(rand() % 500000);

        pthread_mutex_unlock(&forks[left]);
        pthread_mutex_unlock(&forks[right]);
    }
    return NULL;
}
```

---

## 4.8 Condition Variables

Condition variables allow threads to **wait for a specific condition** to become true, rather than busy-waiting or using semaphores.

```c
#include <pthread.h>
#include <stdio.h>
#include <stdbool.h>

pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;
bool data_ready = false;
int shared_data = 0;

void *producer(void *arg) {
    for (int i = 0; i < 5; i++) {
        sleep(1);

        pthread_mutex_lock(&mutex);
        shared_data = i * 10;
        data_ready = true;
        printf("Producer: data = %d, signaling...\n", shared_data);
        pthread_cond_signal(&cond);      // Wake up ONE waiting thread
        // pthread_cond_broadcast(&cond); // Wake up ALL waiting threads
        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}

void *consumer(void *arg) {
    for (int i = 0; i < 5; i++) {
        pthread_mutex_lock(&mutex);

        // MUST use while, not if! (spurious wakeups can occur)
        while (!data_ready) {
            // Atomically: unlock mutex + sleep on condition
            // When woken: re-acquire mutex automatically
            pthread_cond_wait(&cond, &mutex);
        }

        printf("Consumer: got data = %d\n", shared_data);
        data_ready = false;

        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}
```

> [!IMPORTANT]
> **Always use `while` (not `if`) around `pthread_cond_wait`!** Spurious wakeups can occur — the thread may wake up even though no one called `signal()`. The `while` loop re-checks the condition.

---

## 4.9 Barriers

A barrier makes threads wait until ALL threads have reached the same point:

```c
#include <pthread.h>
#include <stdio.h>

pthread_barrier_t barrier;

void *worker(void *arg) {
    int id = *(int *)arg;

    // Phase 1: Compute
    printf("Thread %d: computing...\n", id);
    sleep(id);  // Different work times

    // Wait for all threads to finish phase 1
    printf("Thread %d: waiting at barrier...\n", id);
    pthread_barrier_wait(&barrier);

    // Phase 2: All threads continue together
    printf("Thread %d: continuing after barrier!\n", id);
    return NULL;
}

int main() {
    int NUM_THREADS = 4;
    pthread_barrier_init(&barrier, NULL, NUM_THREADS);

    pthread_t threads[4];
    int ids[] = {0, 1, 2, 3};
    for (int i = 0; i < 4; i++)
        pthread_create(&threads[i], NULL, worker, &ids[i]);
    for (int i = 0; i < 4; i++)
        pthread_join(threads[i], NULL);

    pthread_barrier_destroy(&barrier);
    return 0;
}
```

---

## 4.10 Spinlocks vs Mutexes

| Feature | Spinlock | Mutex |
|---------|---------|-------|
| **Waiting behavior** | Busy-waits (spins) | Sleeps (blocks) |
| **CPU usage while waiting** | 100% (wasting cycles) | 0% (thread sleeps) |
| **Context switch** | None (stays on CPU) | Yes (wake/sleep overhead) |
| **Best for** | Very short critical sections | Longer critical sections |
| **Works in interrupt context?** | Yes | No (cannot sleep in ISR!) |

```c
// Spinlock
pthread_spinlock_t spinlock;
pthread_spin_init(&spinlock, PTHREAD_PROCESS_PRIVATE);
pthread_spin_lock(&spinlock);
// Very short critical section (< 1 microsecond)
pthread_spin_unlock(&spinlock);

// Mutex (sleeping lock)
pthread_mutex_t mutex;
pthread_mutex_init(&mutex, NULL);
pthread_mutex_lock(&mutex);
// Can do longer work here
pthread_mutex_unlock(&mutex);
```

---

## 4.11 Exercises

### Conceptual Questions
1. What is a race condition? Give a real-world analogy.
2. Explain the three requirements for a solution to the critical section problem.
3. What is the difference between a binary semaphore and a mutex?
4. Why should you use `while` instead of `if` with condition variables?
5. When would you choose a spinlock over a mutex?

### Coding Exercises

**Exercise 1**: Fix this code to be thread-safe:
```c
struct account { int balance; };
void transfer(struct account *from, struct account *to, int amount) {
    if (from->balance >= amount) {
        from->balance -= amount;
        to->balance += amount;
    }
}
```

**Exercise 2**: Implement a thread-safe bounded queue using mutexes and condition variables.

**Exercise 3**: Implement the Dining Philosophers problem with at least 2 different deadlock-prevention strategies.

**Exercise 4**: Create a Read-Write lock from scratch using only mutexes and condition variables.

---

**Next Chapter**: [Chapter 5: Deadlocks →](./05_Deadlocks.md)
