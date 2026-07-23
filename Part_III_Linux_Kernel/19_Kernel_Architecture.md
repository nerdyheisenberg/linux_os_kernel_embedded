# Chapter 19: Kernel Architecture and Source Tree

---

## 19.1 Linux Kernel Source Layout

```
linux/
├── arch/           Architecture-specific code (x86, ARM, RISC-V)
│   ├── x86/        x86/x86_64 specific
│   │   ├── boot/   Boot code (bzImage creation)
│   │   ├── entry/  System call entry points
│   │   ├── kernel/ Core x86 kernel code
│   │   └── mm/     x86 memory management
│   ├── arm/        32-bit ARM
│   └── arm64/      64-bit ARM (AArch64)
├── block/          Block I/O layer (request queues, schedulers)
├── crypto/         Cryptographic API (AES, SHA, etc.)
├── Documentation/  Kernel documentation (RST format)
├── drivers/        Device drivers (~60% of kernel source!)
│   ├── char/       Character device drivers
│   ├── gpu/        GPU drivers (DRM subsystem)
│   ├── i2c/        I2C bus drivers
│   ├── net/        Network device drivers
│   ├── spi/        SPI bus drivers
│   ├── tty/        Terminal/serial drivers
│   ├── usb/        USB drivers
│   └── watchdog/   Watchdog timer drivers
├── fs/             File system implementations
│   ├── ext4/       ext4 filesystem
│   ├── xfs/        XFS filesystem
│   ├── btrfs/      btrfs filesystem
│   ├── proc/       /proc virtual filesystem
│   └── sysfs/      /sys virtual filesystem
├── include/        Kernel header files
│   ├── linux/      Core kernel headers
│   ├── asm-generic/ Architecture-independent asm headers
│   └── uapi/       User-space API headers
├── init/           Kernel initialization
│   └── main.c      start_kernel() — where it all begins!
├── ipc/            Inter-process communication (SysV IPC)
├── kernel/         Core kernel subsystems
│   ├── sched/      CPU scheduler (CFS, RT, deadline)
│   ├── locking/    Lock implementations (mutex, spinlock)
│   ├── irq/        IRQ handling framework
│   ├── time/       Timekeeping and timers
│   └── trace/      Tracing infrastructure (ftrace)
├── lib/            Kernel library functions (sort, string, crc)
├── mm/             Memory management
│   ├── page_alloc.c   Buddy allocator
│   ├── slab.c         Slab allocator
│   ├── mmap.c         Memory mapping
│   ├── oom_kill.c     OOM killer
│   └── vmalloc.c      vmalloc implementation
├── net/            Networking subsystem
│   ├── core/       Core networking
│   ├── ipv4/       IPv4 implementation
│   ├── ipv6/       IPv6 implementation
│   ├── netfilter/  Firewall framework
│   └── socket.c    Socket layer
├── scripts/        Build and helper scripts
├── security/       Security modules
│   ├── selinux/    SELinux
│   └── apparmor/   AppArmor
├── sound/          Sound subsystem (ALSA)
├── tools/          User-space tools (perf, bpf, etc.)
├── Kconfig         Top-level configuration
├── Kbuild          Build system
├── Makefile        Top-level Makefile
└── COPYING         License (GPLv2)
```

---

## 19.2 Kernel Configuration System (Kconfig)

The kernel has **thousands** of configuration options. Kconfig manages them:

```bash
# Configuration methods
make menuconfig          # Terminal UI (ncurses-based, most common)
make xconfig             # Qt-based GUI
make nconfig             # Modern terminal UI
make defconfig           # Default config for your architecture
make oldconfig           # Update .config for new kernel version
make allnoconfig         # Start with everything disabled
make allyesconfig        # Enable everything (huge kernel!)
make localmodconfig      # Configure based on currently loaded modules

# The resulting .config file:
cat .config | grep -v '^#' | head -20
# CONFIG_SMP=y                    → Built into kernel image
# CONFIG_EXT4_FS=m                → Built as loadable module
# # CONFIG_XFS_FS is not set      → Disabled
# CONFIG_DEFAULT_HOSTNAME="(none)"→ String value
# CONFIG_HZ=250                   → Integer value

# Search for a config option
make menuconfig  # Then press '/' to search
```

### Config Option Types

| Type | Example | Meaning |
|------|---------|---------|
| `bool` | `CONFIG_SMP=y` | Yes or no |
| `tristate` | `CONFIG_EXT4_FS=m` | Yes, module, or no |
| `int` | `CONFIG_HZ=250` | Integer value |
| `string` | `CONFIG_DEFAULT_HOSTNAME="(none)"` | Text value |

### Dependencies

```
config EXT4_FS
    tristate "The Extended 4 (ext4) filesystem"
    depends on BLOCK               # Requires block layer
    select CRC16                   # Auto-enables CRC16
    select CRYPTO                  # Auto-enables crypto
    help
      This is the fourth extended filesystem...
```

---

## 19.3 The Kernel Build System (Kbuild)

```makefile
# How kernel Makefiles work:
# Each directory has a Makefile that specifies what to build

# obj-y: Always compile and link into vmlinux
obj-y += core.o sched/ mm/

# obj-m: Compile as a loadable module (.ko)
obj-m += my_driver.o

# obj-$(CONFIG_FOO): Compile based on config
obj-$(CONFIG_EXT4_FS) += ext4/

# Multi-file modules:
obj-$(CONFIG_MY_DRIVER) += my_driver.o
my_driver-objs := my_driver_main.o my_driver_hw.o my_driver_ioctl.o
```

---

## 19.4 Key Kernel Concepts

| Concept | Description |
|---------|-------------|
| **Monolithic** | All core functionality runs in kernel space (single address space) |
| **Modular** | Device drivers can be loaded/unloaded at runtime as `.ko` modules |
| **Preemptible** | Kernel code can be preempted by higher-priority tasks (`CONFIG_PREEMPT`) |
| **SMP-safe** | All kernel code must handle multi-CPU access correctly |
| **Portable** | Runs on 30+ architectures (x86, ARM, RISC-V, MIPS, PowerPC...) |
| **GPLv2** | All code linked into the kernel must be GPL-compatible |
| **No libc** | Kernel cannot use standard C library — has its own implementations |
| **No FPU** | Floating-point math is not available in kernel context |
| **Fixed stack** | Each kernel thread has a small, fixed-size stack (typically 8KB-16KB) |

### Kernel vs User Space Programming Differences

| Feature | User Space | Kernel Space |
|---------|-----------|-------------|
| **Libraries** | Full libc, libm, etc. | Kernel's own lib/ (printk, kmalloc, etc.) |
| **Memory allocation** | malloc/free (can fail gracefully) | kmalloc/kfree (failure = serious) |
| **Floating point** | Available | NOT available (use integer math) |
| **Stack size** | 8MB default (configurable) | 8-16KB (FIXED!) |
| **Sleeping** | Always allowed | Only in process context (NOT in interrupt!) |
| **Error handling** | exit(), exceptions | Return error codes, must not crash! |
| **Debugging** | gdb, valgrind, printf | printk, ftrace, kgdb, crash dumps |
| **Concurrency** | Optional | Mandatory (SMP, interrupts, preemption) |

---

## 19.5 The Kernel Entry Point

```c
// init/main.c — simplified start_kernel()
asmlinkage __visible void __init start_kernel(void)
{
    // Early initialization
    setup_arch(&command_line);          // Architecture-specific setup
    setup_log_buf(0);                   // Kernel log buffer
    
    // Core subsystem initialization
    trap_init();                        // Exception handlers
    mm_init();                          // Memory management
    sched_init();                       // Scheduler
    
    // Enable interrupts
    local_irq_enable();
    
    // Initialize more subsystems
    time_init();                        // Timekeeping
    console_init();                     // Console output
    vfs_caches_init();                  // VFS caches
    
    // Final setup
    signals_init();                     // Signal handling
    proc_root_init();                   // /proc filesystem
    
    // Start the rest of the system
    rest_init();                        // Creates PID 1 (init)
}

static noinline void __init_refok rest_init(void)
{
    // Create kernel thread for PID 1
    kernel_thread(kernel_init, NULL, CLONE_FS);
    
    // Current thread becomes the idle thread (PID 0)
    cpu_startup_entry(CPUHP_ONLINE);
}

static int __ref kernel_init(void *unused)
{
    // Try to execute init
    if (!try_to_run_init_process("/sbin/init"))    // systemd
        return 0;
    if (!try_to_run_init_process("/etc/init"))
        return 0;
    if (!try_to_run_init_process("/bin/init"))
        return 0;
    if (!try_to_run_init_process("/bin/sh"))        // Last resort
        return 0;
    
    panic("No working init found.");
}
```

---

## 19.6 Exercises

1. Clone the Linux kernel source and explore the directory structure. How many lines of code are in `drivers/`?
2. Run `make menuconfig` and explore the configuration options. Find settings for your specific hardware.
3. Look at `init/main.c` — trace through `start_kernel()` and identify the initialization order.
4. What does `CONFIG_PREEMPT` vs `CONFIG_PREEMPT_NONE` vs `CONFIG_PREEMPT_VOLUNTARY` control?

---

**Next**: [Chapter 20: Building the Linux Kernel →](./20_Building_The_Kernel.md)
