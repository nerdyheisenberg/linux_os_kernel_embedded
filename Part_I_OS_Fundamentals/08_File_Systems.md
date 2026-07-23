# Chapter 8: File Systems

> *"On a UNIX system, everything is a file; if something is not a file, it is a process."* — Machtelt Garrels

---

## 8.1 What Is a File System?

A file system organizes and manages data on storage devices. It provides:
- **Naming**: Give human-readable names to data (`report.pdf`)
- **Organization**: Hierarchical directories (`/home/user/documents/`)
- **Persistence**: Data survives reboots
- **Access Control**: Who can read/write/execute
- **Metadata**: Size, timestamps, ownership

---

## 8.2 File System Architecture

```
Application: open("/home/user/file.txt", O_RDONLY)
        │
        ▼
Virtual File System (VFS) — Common interface for all file systems
        │
        ├──→ ext4 driver     (if file is on ext4 partition)
        ├──→ XFS driver      (if file is on XFS partition)
        ├──→ NFS driver      (if file is on network)
        ├──→ tmpfs driver    (if file is in /tmp)
        └──→ procfs driver   (if file is in /proc)
        │
        ▼
Block I/O Layer — Manages read/write requests to block devices
        │
        ▼
Device Driver — Communicates with the actual hardware
        │
        ▼
Storage Hardware — SSD, HDD, NVMe, etc.
```

---

## 8.3 Inodes — The Heart of Unix File Systems

An **inode** stores all metadata about a file EXCEPT the file name:

```c
struct inode {
    mode_t    i_mode;       // File type + permissions (rwxrwxrwx)
    uid_t     i_uid;        // Owner user ID
    gid_t     i_gid;        // Owner group ID
    off_t     i_size;       // File size in bytes
    time_t    i_atime;      // Last access time
    time_t    i_mtime;      // Last modification time
    time_t    i_ctime;      // Last inode change time (metadata change)
    nlink_t   i_nlinks;     // Number of hard links
    blkcnt_t  i_blocks;     // Number of 512-byte blocks allocated
    
    // Block pointers (ext2/3 style):
    uint32_t  i_block[15];
    // [0]-[11]:  12 direct block pointers    → 12 × 4KB = 48KB
    // [12]:      1 single indirect pointer   → 1024 × 4KB = 4MB
    // [13]:      1 double indirect pointer   → 1024² × 4KB = 4GB
    // [14]:      1 triple indirect pointer   → 1024³ × 4KB = 4TB
};
```

### Where Do File Names Live?

In **directories**! A directory is just a special file that contains a list of (name → inode_number) mappings:

```
Directory "/home/user/" (inode 500):
┌─────────────────────────────────────┐
│  Name          │  Inode Number      │
├─────────────────────────────────────┤
│  .             │  500               │ (self)
│  ..            │  200               │ (parent)
│  file.txt      │  1234              │
│  report.pdf    │  1235              │
│  photos/       │  1300              │ (subdirectory)
└─────────────────────────────────────┘
```

### Hard Links vs Symbolic Links

```bash
# Hard link: Two directory entries pointing to the SAME inode
echo "hello" > original.txt         # Creates inode 1234
ln original.txt hardlink.txt         # Another name for inode 1234
stat original.txt                    # Links: 2
stat hardlink.txt                    # Links: 2, SAME inode!
rm original.txt                      # Links drops to 1
cat hardlink.txt                     # Still works! Data exists until links=0

# Symbolic link: A separate file that contains the PATH to another file
ln -s original.txt symlink.txt       # symlink.txt contains "original.txt"
stat symlink.txt                     # Different inode! Type: symbolic link
rm original.txt                      # Symlink now BROKEN (dangling)
cat symlink.txt                      # Error: No such file
```

```
Hard Link:
  dir_entry("original.txt") ──→ inode 1234 ──→ data blocks
  dir_entry("hardlink.txt") ──→ inode 1234 ──→ same data blocks

Symbolic Link:
  dir_entry("symlink.txt")  ──→ inode 5678 ──→ content: "original.txt"
  dir_entry("original.txt") ──→ inode 1234 ──→ data blocks
```

---

## 8.4 File Allocation Methods

### Contiguous Allocation
```
File A: blocks 0-4 (contiguous)
[A][A][A][A][A][ ][ ][B][B][B][ ][ ][ ]

+ Fast sequential and random access
- External fragmentation (like memory!)
- File can't grow easily
```

### Linked Allocation
```
File A: block 0 → block 5 → block 2 → block 9 → NULL
[A|→5][ ][A|→9][ ][ ][A|→2][ ][ ][ ][A|NULL]

+ No external fragmentation
- SLOW random access (must follow chain)
- Pointer overhead in each block
- Unreliable (one bad pointer → lost data)
```

FAT (File Allocation Table) uses a variation: pointers are in a separate table.

### Indexed Allocation
```
Index block for File A: [0, 5, 2, 9, 7]
Block 0: data  Block 2: data  Block 5: data  Block 7: data  Block 9: data

+ Fast random access (index block)
+ No external fragmentation
- Index block overhead
```

Unix inodes use multi-level indexed allocation (direct + indirect pointers).

### Extent-Based (Modern)
```
File A: extent 1 = (start: block 100, length: 50)
        extent 2 = (start: block 300, length: 30)

Compact representation for large files with contiguous runs.
Used by: ext4, XFS, btrfs, NTFS
```

---

## 8.5 Journaling

Journals protect against filesystem corruption from crashes (power failure, kernel panic).

### The Problem
```
Deleting a file requires multiple disk operations:
1. Remove directory entry
2. Free inode
3. Free data blocks
4. Update free block bitmap

If crash between step 1 and step 2:
  → Inode still allocated but unreachable → disk space leak!

If crash between step 2 and step 3:
  → Data blocks still allocated but unreachable → disk space leak!
```

### The Solution: Journal (Write-Ahead Log)

```
1. Write ALL intended changes to journal (sequential write, fast)
2. Write "COMMIT" marker to journal
3. Apply changes to actual filesystem locations
4. Mark journal entry as complete

If crash before COMMIT:
  → Discard journal entry (incomplete transaction → nothing happened)

If crash after COMMIT but before applying:
  → Replay journal entry on next boot (all changes applied consistently)
```

### Journaling Modes

| Mode | What's Journaled | Speed | Safety |
|------|-----------------|-------|--------|
| **journal** | Metadata + data | Slowest | Safest |
| **ordered** (ext4 default) | Metadata only; data written BEFORE metadata | Medium | Good |
| **writeback** | Metadata only; data may lag | Fastest | Risky (data may be stale) |

---

## 8.6 Linux VFS (Virtual File System)

VFS is an abstraction layer that provides a **uniform interface** to all file systems:

```c
// VFS key data structures:
struct super_block { /* filesystem-wide information */ };
struct inode       { /* file metadata */ };
struct dentry      { /* directory entry cache */ };
struct file        { /* open file instance */ };

// VFS operations (function pointers — each FS implements its own):
struct file_operations {
    ssize_t (*read)(struct file *, char __user *, size_t, loff_t *);
    ssize_t (*write)(struct file *, const char __user *, size_t, loff_t *);
    int (*open)(struct inode *, struct file *);
    int (*release)(struct inode *, struct file *);
    // ...
};

// Application doesn't know which FS:
open("/mnt/ext4/file")  →  VFS → ext4_open()
open("/proc/cpuinfo")   →  VFS → proc_open()
open("/tmp/data")       →  VFS → tmpfs_open()
// All use the same open() syscall!
```

---

## 8.7 Practical Commands

```bash
# File system information
df -hT                          # Disk usage with filesystem types
lsblk -f                       # Block devices with FS info
blkid                           # UUIDs and filesystem types
stat /path/to/file              # Detailed file/inode info
dumpe2fs /dev/sda1 | head -40  # ext4 superblock info

# Creating filesystems
mkfs.ext4 /dev/sdb1            # Create ext4
mkfs.xfs /dev/sdb2             # Create XFS
mkfs.btrfs /dev/sdb3           # Create btrfs

# Checking/repairing
e2fsck -f /dev/sdb1            # Check ext4 (unmounted only!)
xfs_repair /dev/sdb2           # Check XFS

# Viewing inode usage
df -i                           # Inode usage per filesystem
ls -i file.txt                  # Show inode number
find / -inum 1234               # Find file by inode number
```

---

## 8.8 Exercises

1. Explain the relationship between directory entries, inodes, and data blocks. Draw a diagram showing how `open("/home/user/file.txt")` traverses the filesystem.
2. What happens when you delete a file that has 2 hard links? What about when you delete both?
3. Compare journaling modes (journal, ordered, writeback). When would you choose each?
4. Write a program that creates a file, checks its inode number, creates a hard link, and verifies both point to the same inode.
5. Explain why you can't create hard links across filesystem boundaries but can create symbolic links.

---

**Next Chapter**: [Chapter 9: I/O Systems →](./09_IO_Systems.md)
