# Chapter 28: Kernel Debugging

---

## 28.1 printk — The Kernel's printf

```c
// printk log levels (0 = most critical, 7 = debug)
pr_emerg("System is unusable\n");      // Level 0
pr_alert("Immediate action needed\n"); // Level 1
pr_crit("Critical condition\n");       // Level 2
pr_err("Error condition\n");           // Level 3
pr_warn("Warning condition\n");        // Level 4
pr_notice("Normal but noteworthy\n");  // Level 5
pr_info("Informational\n");           // Level 6
pr_debug("Debug (only if DEBUG defined)\n"); // Level 7

// Device-specific (includes device name automatically)
dev_err(&pdev->dev, "Probe failed: %d\n", ret);
dev_info(&pdev->dev, "Device initialized\n");
dev_dbg(&pdev->dev, "Register value: 0x%08x\n", val);

// Rate-limited (avoid flooding logs)
pr_info_ratelimited("Packet received\n");

// Print once (useful in loops)
pr_info_once("Initialized\n");
```

```bash
# View kernel messages
dmesg                      # All kernel messages
dmesg -T                   # Human-readable timestamps
dmesg -w                   # Follow (like tail -f)
dmesg -l err,warn          # Only errors and warnings

# Control log level
echo 7 > /proc/sys/kernel/printk    # Show all messages
echo 4 > /proc/sys/kernel/printk    # Warnings and above

# Dynamic debug — enable debug messages at runtime
echo 'module my_driver +p' > /sys/kernel/debug/dynamic_debug/control
echo 'file my_file.c +p' > /sys/kernel/debug/dynamic_debug/control
echo 'func my_function +p' > /sys/kernel/debug/dynamic_debug/control
```

## 28.2 ftrace — Function Tracer

```bash
# Navigate to tracing directory
cd /sys/kernel/debug/tracing

# List available tracers
cat available_tracers
# function function_graph nop

# Trace all function calls
echo function > current_tracer
echo 1 > tracing_on
# ... do something ...
echo 0 > tracing_on
cat trace | head -50

# Function graph tracer (shows call depth)
echo function_graph > current_tracer
echo 1 > tracing_on
cat trace
#  1)               |  do_sys_open() {
#  1)               |    getname() {
#  1)   0.854 us    |      kmem_cache_alloc();
#  1)   2.345 us    |    }
#  1)               |    do_filp_open() {
#  1)  12.678 us    |    }
#  1)  18.234 us    |  }

# Filter to specific function
echo do_sys_open > set_ftrace_filter
echo function > current_tracer
echo 1 > tracing_on

# Reset
echo nop > current_tracer
echo > set_ftrace_filter
```

## 28.3 perf — Performance Profiling

```bash
# CPU profiling
perf top                          # Real-time function hotspots
perf record -g ./my_program       # Record profile with call graphs
perf report                       # Analyze recorded data

# System-wide
perf stat -a sleep 10             # System-wide stats for 10 seconds
perf record -a -g sleep 10        # Record system-wide

# Specific events
perf stat -e cache-misses,cache-references,instructions,cycles ./program
perf stat -e page-faults ./program
```

## 28.4 KGDB — Kernel GDB

```bash
# Enable in kernel config
# CONFIG_KGDB=y
# CONFIG_KGDB_SERIAL_CONSOLE=y

# Boot parameter: kgdboc=ttyS0,115200 kgdbwait

# On host machine:
gdb vmlinux
(gdb) target remote /dev/ttyS0
(gdb) break my_driver_probe
(gdb) continue
```

## 28.5 Oops and Panic Analysis

When the kernel crashes, it prints an **Oops** (recoverable) or **Panic** (unrecoverable):

```
BUG: unable to handle page fault for address: 0xdeadbeef0000
Oops: 0000 [#1] SMP
CPU: 2 PID: 1234 Comm: my_program Tainted: G        OE
RIP: 0010:my_driver_read+0x42/0x100 [my_module]    ← FAULT LOCATION
RSP: 0018:ffffb9c8c3e5be60
...
Call Trace:
 vfs_read+0x9e/0x1c0
 ksys_read+0x67/0xe0
 do_syscall_64+0x56/0xa0
 entry_SYSCALL_64_after_hwframe+0x44/0xa9
```

```bash
# Decode the faulting address
# RIP: my_driver_read+0x42/0x100 means:
#   Function: my_driver_read
#   Offset: 0x42 bytes into the function
#   Function size: 0x100 bytes

# Use addr2line to find exact source line
addr2line -e my_module.ko 0x42

# Or use objdump
objdump -dS my_module.ko | grep -A5 "my_driver_read+0x42"

# View crash dumps
cat /var/crash/vmcore    # If kdump is configured
crash /usr/lib/debug/vmlinux /var/crash/vmcore
```

## 28.6 Other Debugging Tools

```bash
# Kernel memory leak detector
# CONFIG_KMEMLEAK=y
cat /sys/kernel/debug/kmemleak

# Lock dependency validator
# CONFIG_PROVE_LOCKING=y
# Detects lock ordering violations at runtime
dmesg | grep lockdep

# KASAN — Kernel Address Sanitizer
# CONFIG_KASAN=y
# Detects out-of-bounds and use-after-free bugs

# UBSAN — Undefined Behavior Sanitizer
# CONFIG_UBSAN=y
```

## 28.7 Exercises

1. Add `pr_info` and `pr_debug` messages to your character device driver. Use dynamic debug to toggle them.
2. Use `ftrace` function_graph tracer to trace the `open()` system call. How many functions are called?
3. Use `perf top` to identify the hottest functions on your system right now.

---

**Part III Complete!** 🎉 You now understand Linux kernel internals.

**Next**: [Part IV: Embedded & RTOS → Chapter 29](../Part_IV_Embedded_And_RTOS/29_Intro_Embedded_Systems.md)
