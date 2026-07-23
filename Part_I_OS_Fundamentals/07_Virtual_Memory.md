# Chapter 7: Virtual Memory

> *"We can solve any problem by introducing an extra level of indirection."* — David Wheeler

---

## 7.1 The Core Idea

Virtual memory allows processes to use more memory than physically available by using disk as an extension of RAM. Only the **active** portions of a process are kept in physical memory; the rest is stored on disk (swap space).

```
Process sees:     4 GB virtual address space
Physical RAM:     1 GB
Swap on disk:     8 GB

The OS transparently moves pages between RAM and disk as needed.
The process doesn't know (or care) whether a page is in RAM or on disk.
```

### Benefits
1. **Larger address spaces** — Process can use more memory than available RAM
2. **Isolation** — Each process has its own virtual address space
3. **Memory-mapped files** — Files can be accessed as if they were in memory
4. **Shared memory** — Multiple processes can map the same physical frame
5. **Copy-on-write** — Efficient fork() implementation

---

## 7.2 Demand Paging

Pages are loaded into memory **only when accessed** (lazy loading):

```
Process starts:
  All pages marked as "not present" in page table
  No physical memory allocated yet!

Process accesses page 3:
  1. CPU checks page table → page 3 not present!
  2. PAGE FAULT generated (hardware trap)
  3. OS page fault handler runs:
     a. Find the page on disk (swap or executable file)
     b. Find a free frame in RAM
     c. Load page from disk into the frame
     d. Update page table: page 3 → frame X, present=1
     e. Restart the instruction that caused the fault
  4. Process continues, unaware anything happened
```

---

## 7.3 Page Table Entry (PTE) Bits

Each page table entry contains more than just a frame number:

```
┌──────────────────────────────────────────────────────┐
│ Frame Number │ NX │ G │ D │ A │ U/S │ R/W │ P      │
│  (20+ bits)  │    │   │   │   │     │     │        │
└──────────────────────────────────────────────────────┘

P   (Present)      — 1 = page is in memory, 0 = not present (page fault on access)
R/W (Read/Write)   — 0 = read-only, 1 = writable
U/S (User/Super)   — 0 = kernel only, 1 = user accessible
A   (Accessed)     — Set by hardware when page is read
D   (Dirty)        — Set by hardware when page is written
G   (Global)       — Page survives TLB flush (kernel pages)
NX  (No Execute)   — 1 = cannot execute code from this page (security!)
```

---

## 7.4 Page Fault Handling in Detail

```
CPU executes instruction that accesses memory
       │
       ▼
  ┌──────────────┐
  │ Check PTE    │
  │ Present bit  │
  └──────┬───────┘
         │
    ┌────┴────┐
    │         │
 Present   Not Present
    │         │
    ▼         ▼
 Normal    PAGE FAULT!
 access       │
              ▼
      ┌───────────────────┐
      │ Is address valid? │
      │ (in VMA list?)    │
      └───────┬───────────┘
         ┌────┴────┐
         │         │
       Valid    Invalid
         │         │
         ▼         ▼
    Load page  SIGSEGV!
    from disk  (Segfault)
         │
         ▼
   ┌──────────────────┐
   │ Free frame        │
   │ available?        │
   └────────┬──────────┘
       ┌────┴────┐
       │         │
      YES       NO
       │         │
       ▼         ▼
   Allocate   Page Replacement
   frame      (choose victim)
       │         │
       └────┬────┘
            │
            ▼
   Load page into frame
   Update page table
   Restart instruction
```

### Types of Page Faults

| Type | Cause | Cost |
|------|-------|------|
| **Minor (Soft)** | Page exists in memory but PTE not updated (e.g., COW) | ~microseconds |
| **Major (Hard)** | Page must be loaded from disk | ~milliseconds (1000x slower!) |
| **Invalid** | Address not in process's address space | SIGSEGV sent to process |

```bash
# Monitor page faults
ps -o min_flt,maj_flt,cmd -p <PID>
# min_flt = minor faults
# maj_flt = major faults (disk I/O)

# Or use perf
perf stat -e page-faults,minor-faults,major-faults ./my_program
```

---

## 7.5 Page Replacement Algorithms

When memory is full and a new page is needed, we must **evict** a page. Which one?

### FIFO (First In First Out)
Replace the oldest page:
```
Reference: 7 0 1 2 0 3 0 4 2 3 0 3 2  (3 frames)

7: [7,-,-]     F    (F = fault)
0: [7,0,-]     F
1: [7,0,1]     F
2: [2,0,1]     F    (evict 7, oldest)
0: [2,0,1]     H    (H = hit)
3: [2,3,1]     F    (evict 0)
0: [2,3,0]     F    (evict 1)
4: [4,3,0]     F    (evict 2)
2: [4,2,0]     F    (evict 3)
3: [4,2,3]     F    (evict 0)
0: [0,2,3]     F    (evict 4)
3: [0,2,3]     H
2: [0,2,3]     H

Total faults: 10
```

**Belady's anomaly**: With FIFO, more frames can sometimes mean MORE page faults! (This is counterintuitive and doesn't happen with LRU or OPT.)

### Optimal (OPT / MIN)
Replace the page that won't be used for the longest time in the future. Impossible to implement (requires future knowledge) but useful as a benchmark.

### LRU (Least Recently Used)
Replace the page that hasn't been used for the longest time:

```
Reference: 7 0 1 2 0 3 0 4 2 3 0 3 2  (3 frames)

7: [7,-,-]     F
0: [7,0,-]     F
1: [7,0,1]     F
2: [2,0,1]     F  (7 is LRU → evict)
0: [2,0,1]     H
3: [2,0,3]     F  (1 is LRU → evict)
0: [2,0,3]     H
4: [4,0,3]     F  (2 is LRU → evict)
2: [4,0,2]     F  (3 is LRU → evict)
3: [3,0,2]     F  (4 is LRU → evict)
0: [3,0,2]     H
3: [3,0,2]     H
2: [3,0,2]     H

Total faults: 8  (better than FIFO's 10!)
```

### Clock Algorithm (Second Chance)
Practical approximation of LRU:
```
Pages arranged in circular buffer with reference bits:

  ┌──→ [A, ref=1] → set ref=0, move on
  │    [B, ref=0] ← EVICT THIS ONE!
  │    [C, ref=1]
  └─── [D, ref=1]
       (clock hand)

When a page is accessed, its reference bit is set to 1.
When looking for a victim:
  - If ref=1: give second chance, set ref=0, advance clock hand
  - If ref=0: evict this page
```

Linux uses a **two-list variant**: Active List and Inactive List, similar to enhanced clock algorithm.

---

## 7.6 Thrashing

When a process doesn't have enough frames, it page-faults constantly — spending more time swapping than executing.

```
CPU utilization vs degree of multiprogramming:

CPU  │        ╭──────╮
Util │      ╭─╯      ╰─╮
     │    ╭─╯           ╰─── Thrashing!
     │  ╭─╯                   (everyone page faulting)
     │╭─╯
     │╯
     └───────────────────────
           # of processes

Adding more processes initially helps (more work to do).
But eventually, each process gets too few frames → thrashing → CPU drops.
```

**Solution: Working Set Model**
Track the **working set** of each process — the set of pages it uses over a recent time window. Ensure each process has enough frames for its working set.

---

## 7.7 Memory-Mapped Files (mmap)

Map a file directly into the process's address space:

```c
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int main() {
    int fd = open("data.txt", O_RDWR);
    struct stat sb;
    fstat(fd, &sb);

    // Map file into memory
    char *map = mmap(NULL, sb.st_size,
                     PROT_READ | PROT_WRITE,  // Read + write access
                     MAP_SHARED,               // Changes visible to other mappings & written to file
                     fd, 0);
    if (map == MAP_FAILED) { perror("mmap"); return 1; }

    // Now access the file as if it's an array in memory!
    printf("First 10 chars: %.10s\n", map);

    // Modify the file by modifying memory
    memcpy(map, "HELLO!", 6);

    // Sync changes to disk
    msync(map, sb.st_size, MS_SYNC);

    munmap(map, sb.st_size);
    close(fd);
    return 0;
}
```

### mmap flags

| Flag | Description |
|------|-------------|
| `MAP_SHARED` | Changes written back to file, visible to other processes |
| `MAP_PRIVATE` | Copy-on-write, changes NOT written to file |
| `MAP_ANONYMOUS` | Not backed by a file (like malloc for large allocations) |
| `MAP_FIXED` | Map at exact address (dangerous!) |

---

## 7.8 Copy-on-Write (COW)

When `fork()` is called, the child doesn't get a full copy of memory. Instead, parent and child **share** the same physical pages (marked read-only). Only when one of them tries to **write** is a copy made:

```
After fork() — sharing pages:
Parent: Page 0 ──→ Frame 5 (read-only) ←── Page 0 :Child
Parent: Page 1 ──→ Frame 8 (read-only) ←── Page 1 :Child
Parent: Page 2 ──→ Frame 3 (read-only) ←── Page 2 :Child

Parent writes to Page 1:
1. Page fault! (page is read-only)
2. OS detects COW situation
3. Copies Frame 8 to new Frame 12
4. Parent's Page 1 → Frame 12 (read-write)
5. Child's Page 1 → Frame 8 (can be read-write now, only one user)

After write:
Parent: Page 0 ──→ Frame 5 (shared, read-only) ←── Page 0 :Child
Parent: Page 1 ──→ Frame 12 (parent's copy, read-write)
                   Frame 8  (child's copy, read-write) ←── Page 1 :Child
Parent: Page 2 ──→ Frame 3 (shared, read-only) ←── Page 2 :Child
```

This is why `fork()` is fast even for large processes — most pages are never copied.

---

## 7.9 Exercises

1. Trace through the Clock algorithm with reference string: 1 2 3 4 1 2 5 1 2 3 4 5 using 3 frames.
2. Calculate page faults for FIFO, LRU, and OPT with reference string: 1 2 3 4 2 1 5 6 2 1 2 3 7 6 3 and 4 frames.
3. Write a program that uses `mmap` to implement a simple file-based shared memory between two processes.
4. Demonstrate copy-on-write: fork a child, modify a variable in the child, and show that the parent's value is unchanged.
5. Create a program that deliberately causes thrashing by allocating more memory than available and accessing it randomly. Observe with `vmstat`.

---

**Next Chapter**: [Chapter 8: File Systems →](./08_File_Systems.md)
