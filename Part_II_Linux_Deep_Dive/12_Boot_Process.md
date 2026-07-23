# Chapter 12: Linux Boot Process

---

## 12.1 Boot Sequence Overview

```
Power On → BIOS/UEFI → Bootloader (GRUB2) → Kernel → initramfs → systemd → User Space
```

## 12.2 Stage 1: Firmware (BIOS/UEFI)

**BIOS** (legacy): POST → find MBR on boot disk → load first 512 bytes → execute bootloader stage 1.

**UEFI** (modern): POST → read GPT → find EFI System Partition (ESP) → load bootloader EFI application → execute.

## 12.3 Stage 2: Bootloader (GRUB2)

GRUB2 reads `/boot/grub/grub.cfg`, displays a boot menu, loads the kernel image (`vmlinuz`) and initial ramdisk (`initrd.img` / `initramfs`) into memory, and passes control to the kernel with boot parameters.

```bash
# View current kernel parameters
cat /proc/cmdline
# BOOT_IMAGE=/vmlinuz-6.1.0 root=UUID=abc123 ro quiet splash

# Key kernel parameters:
# root=         — Root filesystem device
# ro/rw         — Mount root read-only/read-write initially
# quiet         — Suppress most boot messages
# init=         — Path to init program (default: /sbin/init)
# single/1      — Boot to single-user mode
# console=      — Console device (console=ttyS0,115200 for serial)
```

## 12.4 Stage 3: Kernel Initialization

```
start_kernel() in init/main.c:
  1. Initialize architecture-specific code (CPU, interrupts, timers)
  2. Initialize memory management (page tables, zones, slab allocator)
  3. Initialize scheduler
  4. Initialize VFS
  5. Mount initramfs as temporary root (/)
  6. Run /init from initramfs (or find init on real root)
  7. initramfs loads storage drivers, finds real root filesystem
  8. pivot_root to real root filesystem
  9. Execute /sbin/init (→ systemd) as PID 1
```

## 12.5 Stage 4: systemd (PID 1)

systemd starts services in parallel based on dependency graphs:

```bash
# Boot targets (like runlevels):
# rescue.target       — Single user, minimal services
# multi-user.target   — Full multi-user, no GUI
# graphical.target    — Full multi-user + GUI

# View boot target dependencies
systemctl list-dependencies multi-user.target

# Boot performance analysis
systemd-analyze                        # Total boot time
systemd-analyze blame                  # Time per service
systemd-analyze critical-chain         # Critical path
systemd-analyze plot > boot.svg        # Visual boot chart
```

## 12.6 Viewing Boot Information

```bash
dmesg                                  # Kernel ring buffer (boot messages)
dmesg -T                               # With human-readable timestamps
journalctl -b                          # All logs from current boot
journalctl -b -1                       # Previous boot
journalctl -b --list-boots             # List all recorded boots
```

---

**Next**: [Chapter 13: Process Management →](./13_Process_Management.md)
