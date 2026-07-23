# Chapter 21: Kernel Modules

---

## 21.1 What Are Kernel Modules?

Kernel modules are code that can be loaded into the running kernel at runtime, extending its functionality **without rebooting**. Most device drivers are implemented as modules.

```bash
# View loaded modules
lsmod
# Module         Size  Used by
# ext4          831488  1
# nvidia       57344000 0
# snd_hda_intel  57344  2

# Module info
modinfo ext4
# filename:    /lib/modules/6.1.0/kernel/fs/ext4/ext4.ko
# license:     GPL
# description: Fourth Extended Filesystem
# depends:     mbcache,jbd2,crc16,crc32c_generic
```

## 21.2 Hello World Module

```c
// hello.c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/kernel.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Your Name");
MODULE_DESCRIPTION("Hello World Kernel Module");
MODULE_VERSION("1.0");

// Called when module is loaded (insmod/modprobe)
static int __init hello_init(void)
{
    pr_info("Hello, Kernel World! Module loaded.\n");
    pr_info("Kernel version: %s\n", UTS_RELEASE);
    return 0;  // 0 = success, negative = error
}

// Called when module is unloaded (rmmod/modprobe -r)
static void __exit hello_exit(void)
{
    pr_info("Goodbye, Kernel World! Module unloaded.\n");
}

module_init(hello_init);   // Register init function
module_exit(hello_exit);   // Register exit function
```

```makefile
# Makefile for out-of-tree kernel module
obj-m += hello.o

KDIR := /lib/modules/$(shell uname -r)/build

all:
	make -C $(KDIR) M=$(PWD) modules

clean:
	make -C $(KDIR) M=$(PWD) clean
```

```bash
# Build
make

# Load module
sudo insmod hello.ko

# Check it's loaded
lsmod | grep hello

# View kernel messages
dmesg | tail -5
# [12345.678] Hello, Kernel World! Module loaded.
# [12345.678] Kernel version: 6.1.0

# Unload module
sudo rmmod hello

dmesg | tail -3
# [12350.123] Goodbye, Kernel World! Module unloaded.
```

## 21.3 Module Parameters

```c
#include <linux/moduleparam.h>

static int count = 1;
static char *name = "World";
static int values[4] = {0};
static int num_values = 0;

// Parameter declarations
module_param(count, int, 0644);
MODULE_PARM_DESC(count, "Number of greetings (default: 1)");

module_param(name, charp, 0644);
MODULE_PARM_DESC(name, "Name to greet (default: World)");

module_param_array(values, int, &num_values, 0644);
MODULE_PARM_DESC(values, "Array of integer values");

static int __init hello_init(void)
{
    int i;
    for (i = 0; i < count; i++)
        pr_info("Hello, %s! (%d/%d)\n", name, i + 1, count);
    
    for (i = 0; i < num_values; i++)
        pr_info("Value[%d] = %d\n", i, values[i]);
    
    return 0;
}
```

```bash
# Load with parameters
sudo insmod hello.ko count=3 name="Linux" values=10,20,30

# Parameters accessible via sysfs (because permissions = 0644)
cat /sys/module/hello/parameters/count     # 3
cat /sys/module/hello/parameters/name      # Linux

# Change at runtime (if permissions allow)
echo 5 | sudo tee /sys/module/hello/parameters/count
```

## 21.4 Module with /proc Interface

```c
#include <linux/module.h>
#include <linux/proc_fs.h>
#include <linux/seq_file.h>

MODULE_LICENSE("GPL");

static int counter = 0;

static int my_proc_show(struct seq_file *m, void *v)
{
    counter++;
    seq_printf(m, "This proc file has been read %d times\n", counter);
    seq_printf(m, "Kernel: %s\n", UTS_RELEASE);
    seq_printf(m, "Jiffies: %lu\n", jiffies);
    return 0;
}

static int my_proc_open(struct inode *inode, struct file *file)
{
    return single_open(file, my_proc_show, NULL);
}

static const struct proc_ops my_proc_ops = {
    .proc_open    = my_proc_open,
    .proc_read    = seq_read,
    .proc_lseek   = seq_lseek,
    .proc_release = single_release,
};

static int __init my_init(void)
{
    proc_create("myinfo", 0444, NULL, &my_proc_ops);
    pr_info("Created /proc/myinfo\n");
    return 0;
}

static void __exit my_exit(void)
{
    remove_proc_entry("myinfo", NULL);
    pr_info("Removed /proc/myinfo\n");
}

module_init(my_init);
module_exit(my_exit);
```

```bash
sudo insmod procmodule.ko
cat /proc/myinfo
# This proc file has been read 1 times
# Kernel: 6.1.0
# Jiffies: 4295012345
```

## 21.5 Module Commands

```bash
insmod module.ko            # Load module (no dependency resolution)
modprobe module_name         # Load module + all dependencies
rmmod module                 # Unload module
modprobe -r module_name      # Unload module + unused dependencies
lsmod                        # List loaded modules
modinfo module.ko            # Show module information
depmod                       # Rebuild module dependency database
modprobe -D module_name      # Show what would be loaded (dry run)
```

## 21.6 Exercises

1. Write and load a "hello world" kernel module. Verify with `dmesg` and `lsmod`.
2. Add module parameters for a configurable greeting message and repeat count.
3. Create a module that creates a `/proc/uptime_custom` file showing system uptime in hours, minutes, and seconds.
4. Write a module that creates a `/proc/counter` file — reading it shows and increments a counter.

---

**Next**: [Chapter 22: System Calls →](./22_System_Calls.md)
