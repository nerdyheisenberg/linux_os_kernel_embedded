# Chapter 11: Linux Architecture Overview

---

## 11.1 The Linux Ecosystem

Linux is not just a kernel — it's an ecosystem:
- **Linux Kernel**: The core OS (what Linus Torvalds started in 1991)
- **GNU Tools**: Compiler (GCC), C library (glibc), coreutils (ls, cp, grep)
- **Distribution**: Kernel + tools + package manager + configuration = Ubuntu, Fedora, Arch, etc.

## 11.2 Architecture Layers

```
┌─────────────────────────────────────────────────────┐
│                    USER SPACE                        │
│                                                     │
│  ┌─────────────────────────────────────────────┐    │
│  │  User Applications                          │    │
│  │  Firefox, VS Code, Python, Docker, nginx    │    │
│  └─────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────┐    │
│  │  System Libraries (glibc, libpthread,       │    │
│  │  libm, libssl, libcrypto)                   │    │
│  └─────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────┐    │
│  │  System Daemons & Utilities                  │    │
│  │  systemd, sshd, crond, NetworkManager       │    │
│  └─────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────┤
│              SYSTEM CALL INTERFACE                   │
│    ~400 system calls: read, write, open, fork,      │
│    mmap, ioctl, socket, clone, epoll, ...           │
├─────────────────────────────────────────────────────┤
│                    KERNEL SPACE                      │
│  ┌──────┬──────┬──────┬──────┬──────┬───────┐      │
│  │Sched-│Memory│ VFS  │ Net  │ IPC  │Arch-  │      │
│  │uler  │Mgmt  │      │Stack │      │specific│      │
│  └──────┴──────┴──────┴──────┴──────┴───────┘      │
│  ┌──────────────────────────────────────────────┐   │
│  │            Device Drivers                     │   │
│  │  Block │ Char │ Network │ USB │ GPU │ ...    │   │
│  └──────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────┤
│              HARDWARE ABSTRACTION                    │
│  Architecture-specific code (x86, ARM, RISC-V)     │
├─────────────────────────────────────────────────────┤
│                    HARDWARE                          │
│  CPU │ RAM │ Storage │ NIC │ GPU │ USB │ Sensors   │
└─────────────────────────────────────────────────────┘
```

## 11.3 The Filesystem Hierarchy Standard (FHS)

```
/                          Root directory
├── bin/   → /usr/bin/     Essential user commands (ls, cp, cat, grep)
├── sbin/  → /usr/sbin/    System administration commands (fdisk, iptables)
├── boot/                  Bootloader files (vmlinuz, initrd, grub/)
├── dev/                   Device files
│   ├── sda                First SCSI/SATA disk
│   ├── tty                Current terminal
│   ├── null               Data sink (discard anything written)
│   ├── zero               Source of zero bytes
│   ├── random             Random number generator
│   └── urandom            Non-blocking random generator
├── etc/                   System configuration
│   ├── fstab              Filesystem mount table
│   ├── passwd             User accounts
│   ├── shadow             Encrypted passwords
│   ├── hosts              Static hostname resolution
│   ├── resolv.conf        DNS configuration
│   └── systemd/           systemd configuration
├── home/                  User home directories
├── lib/   → /usr/lib/     Shared libraries
├── proc/                  Virtual FS — kernel and process info
│   ├── cpuinfo            CPU information
│   ├── meminfo            Memory statistics
│   ├── loadavg            System load averages
│   ├── <PID>/             Per-process information
│   └── sys/               Kernel tunable parameters
├── sys/                   Virtual FS — device/driver model
│   ├── class/             Device classes
│   ├── block/             Block devices
│   └── devices/           Device tree
├── tmp/                   Temporary files (cleared on reboot)
├── usr/                   Secondary hierarchy
│   ├── bin/               User commands
│   ├── lib/               Libraries
│   ├── include/           C/C++ header files
│   ├── share/             Architecture-independent data
│   └── local/             Locally installed software
├── var/                   Variable data
│   ├── log/               System logs
│   ├── lib/               Application state data
│   ├── run/ → /run/       Runtime data (PID files, sockets)
│   └── tmp/               Temporary files (persist across reboots)
└── opt/                   Optional third-party software
```

## 11.4 Everything Is a File

Linux treats almost everything as a file:

```bash
# Regular files
cat /etc/hostname

# Directories
ls /home/

# Device files
echo "Hello" > /dev/ttyUSB0    # Send to serial port
cat /dev/urandom | head -c 16  # Read random bytes
dd if=/dev/zero of=zeros bs=1M count=10  # Create 10MB of zeros

# Process info (virtual files)
cat /proc/cpuinfo              # CPU details
cat /proc/meminfo              # Memory stats
cat /proc/self/maps            # Current process memory map

# Kernel parameters (read AND write!)
cat /proc/sys/net/ipv4/ip_forward           # Read
echo 1 > /proc/sys/net/ipv4/ip_forward     # Write (enable forwarding)
sysctl -w net.ipv4.ip_forward=1             # Same thing via sysctl

# Hardware info
cat /sys/class/thermal/thermal_zone0/temp   # CPU temperature
cat /sys/class/power_supply/BAT0/capacity   # Battery percentage
```

## 11.5 Linux Permissions Deep Dive

```
$ ls -la /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 Mar 14 11:11 /usr/bin/passwd
│└┬┘└┬┘└┬┘   │    │
│ │  │  │    │    └── Group owner
│ │  │  │    └─────── File owner
│ │  │  └──────────── Others: read + execute
│ │  └─────────────── Group: read + execute
│ └────────────────── Owner: read + write + SUID (s instead of x)
└──────────────────── File type: - = regular

The 's' in owner execute means SUID is set.
When any user runs passwd, it executes as ROOT (the file owner).
This is how regular users can change their own passwords
(which requires writing to /etc/shadow, owned by root).
```

### Access Control Lists (ACLs)

When basic permissions aren't enough:

```bash
# Set ACL: give user 'bob' read+write access
setfacl -m u:bob:rw /shared/project/file.txt

# Set ACL: give group 'devops' full access to a directory
setfacl -m g:devops:rwx /shared/project/

# View ACLs
getfacl /shared/project/file.txt

# Set default ACL (inherited by new files)
setfacl -d -m g:devops:rwx /shared/project/
```

## 11.6 Exercises

1. Run `ls -la /` and identify the purpose of each top-level directory.
2. Explore `/proc`: find your CPU model, total RAM, kernel version, and current system load.
3. Explore `/sys`: find your network interface details and available CPU frequencies.
4. Create a file, check its permissions, change them with `chmod` (both octal and symbolic), and verify.

---

**Next**: [Chapter 12: Linux Boot Process →](./12_Boot_Process.md)
