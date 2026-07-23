# Chapter 15: Linux File Systems

---

## 15.1 ext4 — The Workhorse

The default filesystem for most Linux distributions.

**Key Features:** Journaling, extents (contiguous block ranges), delayed allocation, backward compatible with ext2/ext3, max file 16 TiB, max filesystem 1 EiB.

```bash
mkfs.ext4 /dev/sdb1
tune2fs -l /dev/sdb1               # List parameters
e2fsck -f /dev/sdb1                # Check/repair (unmounted only!)
resize2fs /dev/sdb1 50G            # Resize
```

## 15.2 XFS — High Performance

Excellent for large files and parallel I/O. Used by default in RHEL/CentOS.

**Key Features:** Allocation groups for scalability, online defragmentation, cannot shrink (only grow), excellent parallel I/O.

```bash
mkfs.xfs /dev/sdb1
xfs_info /dev/sdb1
xfs_growfs /mountpoint             # Online grow
xfs_repair /dev/sdb1
```

## 15.3 btrfs — Next Generation

Copy-on-write (COW) filesystem with advanced features.

**Key Features:** Snapshots, built-in RAID, transparent compression (zstd, lzo), checksums for data integrity, send/receive for backups.

```bash
mkfs.btrfs /dev/sdb1
btrfs subvolume create /mnt/data/@home        # Create subvolume
btrfs subvolume snapshot /mnt/@home /mnt/@home-snapshot  # Snapshot!
mount -o compress=zstd /dev/sdb1 /mnt         # Compression
btrfs scrub start /mnt                        # Verify data integrity
```

## 15.4 Special Filesystems

| Filesystem | Mount Point | Purpose |
|-----------|-------------|---------|
| **procfs** | `/proc` | Kernel and process information |
| **sysfs** | `/sys` | Device and driver model |
| **tmpfs** | `/tmp`, `/run` | RAM-based temporary storage |
| **devtmpfs** | `/dev` | Automatic device node creation |
| **debugfs** | `/sys/kernel/debug` | Kernel debugging |
| **cgroup2** | `/sys/fs/cgroup` | Resource control groups |

## 15.5 Mounting and fstab

```bash
# Manual mount
mount -t ext4 -o rw,noatime /dev/sdb1 /mnt/data

# /etc/fstab — automatic mounts
# <device>                                <mount>     <type> <options>       <dump> <pass>
UUID=abc123-def456-789                    /           ext4   defaults        0      1
UUID=fed987-654321-000                    /home       ext4   defaults,noatime 0      2
/dev/sdb1                                /mnt/data   xfs    defaults        0      0
tmpfs                                    /tmp        tmpfs  size=2G,noexec  0      0

# Useful mount options
# noatime    — Don't update access time (faster)
# noexec     — Can't execute programs from this mount
# nosuid     — Ignore SUID/SGID bits
# ro         — Read-only
# sync       — Synchronous writes (slower but safer)
```

## 15.6 Disk Management Commands

```bash
df -hT                  # Disk usage with filesystem types
du -sh /var/log          # Directory size
lsblk -f                # Block devices with FS info
blkid                    # Show UUIDs
mount | column -t        # Show all mounts
findmnt                  # Tree view of mounts
```

---

**Next**: [Chapter 16: Linux Networking Stack →](./16_Networking_Stack.md)
