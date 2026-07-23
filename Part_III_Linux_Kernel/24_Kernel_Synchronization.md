# Chapter 24: Kernel Synchronization

---

## 24.1 Why Kernel Synchronization Is Harder

In kernel space, you must worry about:
- **SMP**: Multiple CPUs accessing shared data simultaneously
- **Preemption**: Kernel can be preempted (`CONFIG_PREEMPT`)
- **Interrupts**: Hardware interrupts can fire at any time
- **Softirqs/Tasklets**: Deferred work can race with process context

## 24.2 Atomic Operations

For simple counters and flags — no locking needed:

```c
#include <linux/atomic.h>

atomic_t counter = ATOMIC_INIT(0);

atomic_inc(&counter);                    // counter++
atomic_dec(&counter);                    // counter--
atomic_add(5, &counter);                // counter += 5
int val = atomic_read(&counter);         // Read
atomic_set(&counter, 10);               // Set

if (atomic_dec_and_test(&counter))       // Decrement and check if zero
    pr_info("Counter reached zero!\n");

// 64-bit version
atomic64_t big_counter = ATOMIC64_INIT(0);
atomic64_inc(&big_counter);
```

## 24.3 Spinlocks

For short critical sections. The waiting CPU **spins** (busy-waits):

```c
#include <linux/spinlock.h>

DEFINE_SPINLOCK(my_lock);

// Basic usage (process context, no interrupts involved)
spin_lock(&my_lock);
// Critical section — MUST be quick, CANNOT sleep!
spin_unlock(&my_lock);

// When shared data is also accessed from interrupt handlers:
unsigned long flags;
spin_lock_irqsave(&my_lock, flags);     // Disable IRQs + acquire lock
// Critical section
spin_unlock_irqrestore(&my_lock, flags); // Restore IRQs + release lock

// When shared with softirq (bottom half):
spin_lock_bh(&my_lock);                 // Disable bottom halves + lock
// Critical section
spin_unlock_bh(&my_lock);
```

> [!IMPORTANT]
> **NEVER sleep while holding a spinlock!** This means no `kmalloc(GFP_KERNEL)`, no `copy_from_user()`, no `msleep()`, no `mutex_lock()`.

## 24.4 Mutexes (Sleeping Locks)

For longer critical sections where sleeping is acceptable:

```c
#include <linux/mutex.h>

DEFINE_MUTEX(my_mutex);

mutex_lock(&my_mutex);           // Acquire — may sleep if held
// Critical section — sleeping IS allowed here
// kmalloc(GFP_KERNEL) — OK
// copy_from_user() — OK
// msleep() — OK
mutex_unlock(&my_mutex);

// Try lock (non-blocking)
if (mutex_trylock(&my_mutex)) {
    // Got it
    mutex_unlock(&my_mutex);
} else {
    // Already held
}

// Interruptible (can be interrupted by signals)
if (mutex_lock_interruptible(&my_mutex) == -EINTR)
    return -ERESTARTSYS;  // Tell kernel to retry after signal
```

## 24.5 Read-Write Locks

Allow multiple simultaneous readers, exclusive writer:

```c
#include <linux/rwlock.h>

DEFINE_RWLOCK(my_rwlock);

// Reader (many can hold simultaneously)
read_lock(&my_rwlock);
// Read shared data
read_unlock(&my_rwlock);

// Writer (exclusive access)
write_lock(&my_rwlock);
// Modify shared data
write_unlock(&my_rwlock);

// Read-write semaphore (sleeping version)
#include <linux/rwsem.h>
DECLARE_RWSEM(my_rwsem);
down_read(&my_rwsem);     // Reader — may sleep
up_read(&my_rwsem);
down_write(&my_rwsem);    // Writer — may sleep
up_write(&my_rwsem);
```

## 24.6 RCU (Read-Copy-Update)

The highest-performance synchronization for **read-mostly** data. Readers pay almost zero overhead:

```c
#include <linux/rcupdate.h>

struct my_data {
    int value;
    char name[32];
    struct rcu_head rcu;  // For deferred freeing
};

struct my_data __rcu *global_ptr;

// READER — extremely fast, no actual locking!
rcu_read_lock();                    // Disable preemption (near-zero cost)
struct my_data *p = rcu_dereference(global_ptr);  // Safe pointer read
if (p)
    use(p->value, p->name);         // Safe to read
rcu_read_unlock();

// WRITER — creates a new copy, swaps pointer, frees old after grace period
struct my_data *old, *new;
new = kmalloc(sizeof(*new), GFP_KERNEL);
new->value = 42;
strcpy(new->name, "updated");

spin_lock(&update_lock);           // Writers must synchronize among themselves
old = rcu_dereference_protected(global_ptr, lockdep_is_held(&update_lock));
rcu_assign_pointer(global_ptr, new);  // Atomically swap pointer
spin_unlock(&update_lock);

synchronize_rcu();                 // Wait for all readers to finish with old data
kfree(old);                        // Now safe to free
// OR: call_rcu(&old->rcu, my_free_callback);  // Asynchronous free
```

## 24.7 Choosing the Right Lock

```
Need to protect shared data?
│
├─ From interrupt context?
│   └─ YES → spin_lock_irqsave()
│
├─ From softirq/bottom half?
│   └─ YES → spin_lock_bh()
│
├─ Very short critical section (no sleeping)?
│   └─ YES → spin_lock()
│
├─ Need to sleep in critical section?
│   └─ YES → mutex_lock()
│
├─ Many readers, few writers?
│   ├─ Can tolerate slightly stale data? → RCU
│   └─ Need strict consistency? → rwsem
│
└─ Simple counter/flag?
    └─ atomic operations
```

## 24.8 Exercises

1. Write a kernel module with a global counter protected by a spinlock. Create a `/proc` file that reads and increments it.
2. Modify the above to use an atomic variable instead. Compare the code complexity.
3. Explain why you cannot use `mutex_lock()` inside an interrupt handler.

---

**Next**: [Chapter 25: Kernel Memory Management →](./25_Kernel_Memory_Management.md)
