# Chapter 1: What Is an Operating System?

> *"An operating system is a collection of things that don't fit inside a language. There shouldn't be one."* — Dan Ingalls

---

## 1.1 The Big Picture

Imagine you just bought a computer. It has a CPU, some RAM, a hard drive, a keyboard, a mouse, a display, and a network card. Now imagine trying to write a program that reads a file from the hard drive. You'd need to:

1. Know the exact hardware protocol for your specific hard drive controller
2. Send low-level commands to read specific sectors
3. Understand the file system format to find your file
4. Manage the memory where the file data will be stored
5. Handle errors like bad sectors or disconnected drives
6. Make sure no other program is writing to the same file simultaneously

That's an enormous amount of work just to open a file! And every program would need to do all of this from scratch.

This is exactly the problem an **Operating System (OS)** solves. It sits between your applications and the hardware, providing a clean, abstract interface:

```
┌──────────────────────────────────────────────────────┐
│                    YOUR PROGRAMS                      │
│                                                      │
│  "Hey OS, read file 'notes.txt' for me"              │
│  "Hey OS, send this data over the network"           │
│  "Hey OS, show this image on screen"                 │
│                                                      │
├──────────────────────────────────────────────────────┤
│                  OPERATING SYSTEM                     │
│                                                      │
│  Translates high-level requests into                 │
│  low-level hardware operations                       │
│                                                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐            │
│  │ Process  │ │  Memory  │ │   File   │            │
│  │ Manager  │ │ Manager  │ │  System  │            │
│  └──────────┘ └──────────┘ └──────────┘            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐            │
│  │   I/O    │ │ Network  │ │ Security │            │
│  │ Manager  │ │  Stack   │ │ Module   │            │
│  └──────────┘ └──────────┘ └──────────┘            │
├──────────────────────────────────────────────────────┤
│                    HARDWARE                           │
│                                                      │
│  CPU    RAM    Disk    NIC    GPU    USB    Display  │
└──────────────────────────────────────────────────────┘
```

---

## 1.2 Why Do We Need an OS?

### The Three Core Responsibilities

An operating system has three fundamental jobs:

#### 1. Abstraction
Hide the ugly details of hardware. Instead of knowing that your specific NVMe drive uses a PCIe register at address `0xFEDC0000`, you just call `open("file.txt")`.

```c
// Without an OS (bare metal):
volatile uint32_t *nvme_reg = (volatile uint32_t *)0xFEDC0000;
nvme_reg[0x14] = 0x00460001;  // Submit read command to submission queue
// ... 50 more lines of register manipulation ...

// With an OS:
int fd = open("file.txt", O_RDONLY);  // One line! The OS handles everything.
read(fd, buffer, 1024);
close(fd);
```

#### 2. Resource Management
Fairly share limited resources (CPU time, memory, disk, network) among multiple programs running simultaneously.

Think about it: your computer might be running a web browser, a music player, a code editor, and a download manager all at the same time. But you might only have 4 CPU cores. The OS decides who gets to use the CPU and for how long.

```
CPU Time Distribution (example):
┌────────────────────────────────────────────────┐
│ Chrome ██████████████░░░░░░░░░░░░░░░░░░░ 40%  │
│ VS Code █████████░░░░░░░░░░░░░░░░░░░░░░ 25%   │
│ Spotify ████░░░░░░░░░░░░░░░░░░░░░░░░░░░ 10%   │
│ System  ████████░░░░░░░░░░░░░░░░░░░░░░░ 20%   │
│ Idle    ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  5%   │
└────────────────────────────────────────────────┘
```

#### 3. Protection and Security
Prevent programs from interfering with each other or with the OS itself.

- Process A cannot read Process B's memory
- A user program cannot directly access hardware
- A regular user cannot modify system files
- A crashed program cannot bring down the entire system

---

## 1.3 Key Functions of an OS

Let's look at each major function in detail:

| Function | What It Does | Example |
|----------|-------------|---------|
| **Process Management** | Create, schedule, and terminate programs | Running `ls` creates a process, the scheduler gives it CPU time, it prints output and exits |
| **Memory Management** | Allocate and protect memory regions | Each process gets its own virtual address space; `malloc()` requests more memory |
| **File System** | Organize data persistently on storage | Creating folders, reading files, setting permissions |
| **I/O Management** | Control all input/output devices | Keyboard input, screen output, printer, USB devices |
| **Networking** | Implement network protocols | TCP/IP stack, socket API, routing |
| **Security** | Authentication, authorization, access control | Login, file permissions, encryption |
| **Inter-Process Communication** | Let processes talk to each other | Pipes, shared memory, message queues |

---

## 1.4 Types of Operating Systems

### Batch Operating Systems (1950s-1960s)
The earliest type. Jobs were submitted on punch cards, loaded into the computer in batches, and executed one by one. No interaction — you'd submit your job and come back hours later for the result.

```
Job Queue:   [Job1] → [Job2] → [Job3] → [Job4]
CPU:         |---Job1---|---Job2---|---Job3---|---Job4---|
              No interaction possible while running
```

### Time-Sharing / Multitasking OS (1960s-present)
The CPU rapidly switches between multiple users/programs, giving the illusion that everyone has their own computer.

```
CPU Time Slicing:
|--P1--|--P2--|--P3--|--P1--|--P2--|--P3--|--P1--|
  10ms   10ms   10ms   10ms   10ms   10ms   10ms

Each process runs for a small time quantum (e.g., 10ms)
Switching happens so fast that users don't notice
```

**Examples**: Unix, Linux, Windows, macOS

### Real-Time Operating Systems (RTOS)
Guarantees that tasks complete within strict time deadlines. It's not about speed — it's about **predictability**. A task that must complete within 1ms will ALWAYS complete within 1ms.

```
Hard Real-Time:
  Task A deadline: 5ms  → Must finish by 5ms or SYSTEM FAILURE
  Task B deadline: 10ms → Must finish by 10ms or SYSTEM FAILURE

Soft Real-Time:
  Video frame: 16.7ms → Should finish on time, occasional miss is OK
  Audio sample: 5ms   → Should finish on time, but won't crash if late
```

**Examples**: FreeRTOS, VxWorks, QNX, Zephyr

### Distributed Operating Systems
Multiple computers connected by a network that appear as a single system to the user.

**Examples**: Google's Borg, Apache Mesos

### Embedded Operating Systems
Designed for resource-constrained devices with specific purposes.

**Examples**: Embedded Linux, Android (modified Linux), Zephyr

### Mobile Operating Systems
Designed for smartphones and tablets with touch interfaces, power management, and cellular connectivity.

**Examples**: Android, iOS

---

## 1.5 Kernel: The Heart of the OS

The **kernel** is the core component of the OS. It's the software that runs in **privileged mode** with full access to hardware. Everything else (applications, utilities) runs in **user mode** with restricted access.

### Kernel vs User Space

```
┌────────────────────────────────────────────────────┐
│                  USER SPACE                         │
│                                                    │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │ bash │  │ gcc  │  │chrome│  │ vim  │         │
│  └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘         │
│     │         │         │         │              │
│  Applications can only access hardware             │
│  through SYSTEM CALLS to the kernel                │
│     │         │         │         │              │
│─────┼─────────┼─────────┼─────────┼──────────────│
│     ▼         ▼         ▼         ▼              │
│         SYSTEM CALL INTERFACE                     │
│    open() read() write() fork() mmap() ioctl()   │
│─────────────────────────────────────────────────│
│                  KERNEL SPACE                     │
│                                                   │
│  The kernel runs with FULL hardware access:       │
│  - Can execute ANY CPU instruction               │
│  - Can access ANY memory address                 │
│  - Can control ANY hardware device               │
│                                                   │
│  ┌─────────────────────────────────────────┐     │
│  │ Scheduler │ MM │ VFS │ Network │ IPC    │     │
│  └─────────────────────────────────────────┘     │
│  ┌─────────────────────────────────────────┐     │
│  │           Device Drivers                 │     │
│  └─────────────────────────────────────────┘     │
│                                                   │
├───────────────────────────────────────────────────┤
│                  HARDWARE                         │
│  CPU(s) │ RAM │ Storage │ NIC │ GPU │ USB │ ...  │
└───────────────────────────────────────────────────┘
```

### Protection Rings (x86 Architecture)

Modern CPUs support multiple privilege levels called "rings":

```
        ┌───────────────────────────┐
        │      Ring 3 (User)        │  ← Applications run here
        │  ┌───────────────────┐    │     - Cannot access hardware
        │  │   Ring 2          │    │     - Cannot access kernel memory
        │  │  ┌─────────────┐  │    │     - Limited instructions
        │  │  │  Ring 1      │  │    │
        │  │  │  ┌───────┐   │  │    │
        │  │  │  │Ring 0 │   │  │    │  ← Kernel runs here
        │  │  │  │Kernel │   │  │    │     - Full hardware access
        │  │  │  └───────┘   │  │    │     - All instructions available
        │  │  └─────────────┘  │    │     - All memory accessible
        │  └───────────────────┘    │
        └───────────────────────────┘

Most OSes use only Ring 0 (kernel) and Ring 3 (user).
Rings 1 and 2 are rarely used (some hypervisors use them).
```

When a user program tries to execute a privileged instruction (like accessing a hardware register), the CPU generates a **trap/exception**, and the kernel handles it (usually by killing the offending process).

---

## 1.6 Monolithic Kernel vs Microkernel

This is one of the most important architectural decisions in OS design.

### Monolithic Kernel

Everything runs in kernel space: file systems, device drivers, networking, etc.

```
┌──────────────────────────────────────────┐
│              USER SPACE                   │
│    App1    App2    App3    App4           │
├──────────────────────────────────────────┤
│              KERNEL SPACE                 │
│  ┌──────────────────────────────────┐    │
│  │  Scheduler                       │    │
│  │  Memory Manager                  │    │
│  │  File Systems (ext4, XFS, etc.)  │    │  ALL in kernel
│  │  Network Stack (TCP/IP)          │    │  Same address space
│  │  Device Drivers                  │    │  Fast internal calls
│  │  IPC                            │    │
│  │  Security Modules               │    │
│  └──────────────────────────────────┘    │
├──────────────────────────────────────────┤
│              HARDWARE                     │
└──────────────────────────────────────────┘
```

**Pros:**
- Fast! No context switch needed for kernel services to communicate
- Efficient — direct function calls between subsystems

**Cons:**
- One bug in ANY driver can crash the entire kernel
- Harder to maintain (millions of lines of code)
- Harder to secure (large attack surface)

**Examples:** Linux, FreeBSD, older Windows versions

### Microkernel

Only the bare minimum in kernel space. Everything else (drivers, file systems, networking) runs in user space as separate services.

```
┌──────────────────────────────────────────────┐
│                USER SPACE                     │
│                                              │
│   App1   App2   FS Server   Network Server   │
│                  Driver1     Driver2          │
│    ↑       ↑       ↑           ↑             │
│    │       │       │           │             │
│    └───────┴───────┴───────────┘             │
│         All communicate via IPC (messages)    │
├──────────────────────────────────────────────┤
│              KERNEL SPACE                     │
│  ┌──────────────────────────────────────┐    │
│  │  Minimal kernel:                     │    │  Very small
│  │  - Address space management          │    │  < 10,000 LOC
│  │  - Thread scheduling                │    │
│  │  - Inter-process communication (IPC) │    │
│  └──────────────────────────────────────┘    │
├──────────────────────────────────────────────┤
│              HARDWARE                         │
└──────────────────────────────────────────────┘
```

**Pros:**
- More reliable — a crashed driver doesn't crash the kernel
- More secure — smaller trusted code base
- Easier to verify and certify (important for safety-critical systems)

**Cons:**
- Slower — IPC overhead for every service communication
- More complex communication patterns

**Examples:** MINIX 3, QNX (used in cars), L4 family, seL4 (formally verified!)

### Hybrid Kernel

A compromise: some services in kernel space for performance, some in user space for reliability.

**Examples:** Windows NT kernel, macOS XNU kernel

### Where Does Linux Fit?

Linux is a **monolithic kernel with modular capabilities**:
- Core subsystems (scheduler, memory, VFS) are compiled in
- Device drivers can be compiled as **loadable kernel modules** (`.ko` files)
- Modules can be loaded/unloaded at runtime without rebooting
- This gives the performance of monolithic with some flexibility of microkernel

```bash
# List loaded kernel modules
lsmod

# Load a module
sudo modprobe usb_storage

# Unload a module
sudo modprobe -r usb_storage

# Module info
modinfo ext4
```

---

## 1.7 How System Calls Work

System calls are the **gateway** between user space and kernel space. When your program calls `open()`, here's what actually happens:

### Step by Step (on x86-64 Linux)

```
Your C Program                    C Library (glibc)              Kernel
─────────────                    ────────────────              ──────

fd = open("/tmp/f", O_RDONLY)
        │
        └──→ glibc open() wrapper
              │
              ├── Place syscall number (2) in RAX register
              ├── Place arg1 ("/tmp/f") in RDI register
              ├── Place arg2 (O_RDONLY) in RSI register
              │
              ├── Execute 'syscall' instruction ─────────────→
              │                                                │
              │   CPU switches to kernel mode (Ring 0)         │
              │                                                ▼
              │                                    Kernel entry point
              │                                    Look up sys_call_table[2]
              │                                    → calls do_sys_open()
              │                                    │
              │                                    ├── Validate arguments
              │                                    ├── Check permissions
              │                                    ├── Look up file in VFS
              │                                    ├── Open file, create fd
              │                                    │
              │   CPU switches back to user mode ←─┤ Return fd in RAX
              │                                     
              ├── Check return value
              ├── If negative, set errno
              └── Return fd to your program
```

### Common System Calls by Category

```c
// Process management
fork()      // Create child process
exec()      // Replace process image  
wait()      // Wait for child process
exit()      // Terminate process
getpid()    // Get process ID

// File operations
open()      // Open a file
read()      // Read from file descriptor
write()     // Write to file descriptor
close()     // Close file descriptor
lseek()     // Move file pointer
stat()      // Get file metadata

// Memory management
mmap()      // Map memory/files
munmap()    // Unmap memory
brk()       // Adjust data segment size

// Network
socket()    // Create a socket
bind()      // Bind address to socket
listen()    // Listen for connections
accept()    // Accept a connection
connect()   // Connect to remote
send()      // Send data
recv()      // Receive data

// Miscellaneous
ioctl()     // Device-specific operations
time()      // Get current time
```

You can count system calls with `strace`:

```bash
# Count all system calls made by 'ls'
strace -c ls /tmp 2>&1 | tail -20

# Trace specific calls
strace -e trace=open,read,write cat /etc/hostname
```

---

## 1.8 OS vs Firmware vs Bootloader

These terms are often confused. Let's clarify:

| Component | What It Is | Where It Lives | Example |
|-----------|-----------|---------------|---------|
| **Firmware** | Low-level software burned into hardware | ROM/Flash on the motherboard | BIOS, UEFI |
| **Bootloader** | Program that loads the OS | Boot partition or flash | GRUB, U-Boot |
| **OS Kernel** | Core of the operating system | Loaded from disk into RAM | Linux, Windows NT |
| **OS User Space** | Libraries, utilities, apps | Root filesystem on disk | glibc, systemd, bash |

Boot sequence:
```
Power On → Firmware (UEFI) → Bootloader (GRUB) → Kernel → Init (systemd) → User Apps
```

---

## 1.9 Historical Timeline

```
1956  GM-NAA I/O     — First operating system (batch processing)
1964  Multics         — Time-sharing, hierarchical file system
1969  Unix            — Ken Thompson & Dennis Ritchie at Bell Labs
1971  Unix rewritten in C — First OS written in a high-level language!
1983  GNU Project     — Richard Stallman starts free software movement
1987  MINIX           — Andrew Tanenbaum's teaching OS (microkernel)
1991  Linux 0.01      — Linus Torvalds releases first Linux kernel
1993  Windows NT 3.1  — Microsoft's first 32-bit OS
1996  Linux 2.0       — SMP support
2003  Android         — Based on Linux kernel
2007  iPhone OS       — Based on Darwin/XNU (Mach microkernel + BSD)
2011  Linux 3.0       — Used in 95% of supercomputers
2015  Windows 10      — Includes WSL (Windows Subsystem for Linux)
2020  Linux 5.x       — Runs on everything from watches to supercomputers
2024  Linux 6.x       — Rust language support in kernel
```

---

## 1.10 Exercises

### Conceptual Questions
1. Explain the difference between kernel mode and user mode. Why do we need this separation?
2. What would happen if applications could directly access hardware without going through the OS?
3. Compare monolithic and microkernel architectures. When would you choose each?
4. Why is Linux called "monolithic with modular capabilities"?

### Hands-On Tasks

```bash
# Exercise 1: Explore your OS
uname -a                          # What kernel are you running?
cat /etc/os-release               # What distribution?
cat /proc/version                 # Kernel version details

# Exercise 2: Count system calls
strace -c ls /tmp 2>&1            # How many system calls does 'ls' make?
strace -c cat /etc/hostname 2>&1  # How about 'cat'?

# Exercise 3: Explore kernel modules
lsmod | wc -l                     # How many modules are loaded?
lsmod | head -20                  # What are the first 20?

# Exercise 4: View kernel log
dmesg | head -50                  # What happened during boot?
```

### Thinking Exercise
Design a simple OS for a smart thermostat. It needs to:
- Read temperature from a sensor every second
- Display temperature on a small LCD
- Accept button presses to set target temperature
- Control a heater relay (on/off)
- Connect to Wi-Fi to report data

Would you use a monolithic kernel, microkernel, RTOS, or bare metal? Justify your answer.

---

**Next Chapter**: [Chapter 2: Processes and Threads →](./02_Processes_And_Threads.md)
