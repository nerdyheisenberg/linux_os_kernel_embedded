# Chapter 25: Kernel Memory Management

---

## 25.1 Memory Allocation in the Kernel

The kernel has its own memory allocators — no `malloc()`/`free()`!

## 25.2 Page Allocator (Buddy System)

The lowest-level allocator. Allocates memory in power-of-2 page blocks:

```c
#include <linux/gfp.h>
#include <linux/mm.h>

// Allocate 2^order contiguous pages
struct page *pages = alloc_pages(GFP_KERNEL, order);
void *addr = page_address(pages);     // Get virtual address

// Free
__free_pages(pages, order);

// Convenience: allocate and get virtual address directly
unsigned long addr = __get_free_pages(GFP_KERNEL, order);
free_pages(addr, order);

// Single page
struct page *p = alloc_page(GFP_KERNEL);
void *va = page_address(p);
__free_page(p);
```

### GFP Flags (Get Free Pages)

| Flag | When to Use |
|------|------------|
| `GFP_KERNEL` | Normal kernel allocation (can sleep, most common) |
| `GFP_ATOMIC` | Cannot sleep (interrupt context, spinlock held) |
| `GFP_NOIO` | Don't initiate I/O (in I/O path, avoid recursion) |
| `GFP_USER` | Allocation for user-space (can sleep, may fail) |
| `GFP_DMA` | Allocate from DMA-capable zone |
| `GFP_HIGHUSER` | User pages, can use high memory |

## 25.3 kmalloc / kfree

Allocates physically contiguous, arbitrarily-sized chunks (uses slab internally):

```c
#include <linux/slab.h>

// Allocate
void *ptr = kmalloc(size, GFP_KERNEL);
if (!ptr)
    return -ENOMEM;

// Allocate and zero-fill
void *ptr = kzalloc(size, GFP_KERNEL);

// Allocate array (with overflow check!)
void *arr = kmalloc_array(n, sizeof(struct my_struct), GFP_KERNEL);

// Reallocate
ptr = krealloc(ptr, new_size, GFP_KERNEL);

// Free
kfree(ptr);
```

### kmalloc Size Limits

`kmalloc` uses slab caches internally. Typical size limits:
- Minimum: 8 bytes (smallest slab)
- Maximum: usually 4MB (or 128KB in older kernels)
- For larger allocations, use `vmalloc()`

## 25.4 vmalloc / vfree

Allocates virtually contiguous memory (may be physically scattered):

```c
#include <linux/vmalloc.h>

void *buf = vmalloc(1024 * 1024);  // 1MB, may be physically non-contiguous
// Cannot use for DMA! Physical pages may not be contiguous.
vfree(buf);

// vmalloc with zeroing
void *buf = vzalloc(size);
```

| Feature | kmalloc | vmalloc |
|---------|---------|---------|
| **Physical contiguity** | Yes | No |
| **Max size** | ~4MB | Much larger (limited by address space) |
| **Performance** | Faster (no page table setup) | Slower (needs page table manipulation) |
| **DMA usable** | Yes | No |
| **Use case** | Default choice, device I/O | Large buffers, module loading |

## 25.5 Slab Allocator

Optimized for allocating many objects of the same size:

```c
#include <linux/slab.h>

// Create a slab cache for your struct
static struct kmem_cache *my_cache;

my_cache = kmem_cache_create(
    "my_objects",                // Name (visible in /proc/slabinfo)
    sizeof(struct my_object),    // Object size
    0,                           // Alignment (0 = default)
    SLAB_HWCACHE_ALIGN,         // Flags (align to cache line)
    NULL                        // Constructor (called on each new object)
);

// Allocate from cache (very fast — pre-allocated!)
struct my_object *obj = kmem_cache_alloc(my_cache, GFP_KERNEL);

// Free back to cache (not freed to system — stays in cache for reuse)
kmem_cache_free(my_cache, obj);

// Destroy cache when done (module cleanup)
kmem_cache_destroy(my_cache);
```

```bash
# View slab usage
cat /proc/slabinfo
# name            <active_objs> <num_objs> <objsize> ...
# task_struct          234       240       7680     ...
# dentry              14500     14580      192     ...
# inode_cache          8500      8600      608     ...

# Better view with slabtop
sudo slabtop
```

## 25.6 Per-CPU Variables

Avoid locking by giving each CPU its own copy:

```c
#include <linux/percpu.h>

DEFINE_PER_CPU(int, my_counter);

// Access — must disable preemption!
get_cpu();                          // Disable preemption, get CPU id
this_cpu_inc(my_counter);           // Increment this CPU's counter
put_cpu();                          // Re-enable preemption

// Read all CPUs
int total = 0;
int cpu;
for_each_online_cpu(cpu) {
    total += per_cpu(my_counter, cpu);
}
```

## 25.7 User-Kernel Data Transfer

```c
#include <linux/uaccess.h>

// Copy FROM user space TO kernel
char kbuf[256];
if (copy_from_user(kbuf, user_ptr, len))
    return -EFAULT;  // Bad user pointer!

// Copy FROM kernel TO user space
if (copy_to_user(user_ptr, kbuf, len))
    return -EFAULT;

// NEVER directly dereference user pointers!
// *user_ptr = 5;  // WRONG! Security vulnerability + crash risk!
```

> [!CAUTION]
> **NEVER dereference user-space pointers directly!** Always use `copy_from_user()` / `copy_to_user()`. Direct access bypasses SMAP/SMEP security features and can crash the kernel or create exploitable vulnerabilities.

## 25.8 Exercises

1. Write a kernel module that allocates memory with `kmalloc`, `vmalloc`, and a slab cache. Print the addresses and compare them.
2. Create a slab cache for a custom struct, allocate 1000 objects, free them, and observe `/proc/slabinfo`.
3. Write a module that accepts a string from user space via `/proc` write (using `copy_from_user`) and returns it on `/proc` read.

---

**Next**: [Chapter 26: Device Drivers →](./26_Device_Drivers.md)
