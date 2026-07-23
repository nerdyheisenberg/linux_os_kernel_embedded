# Chapter 14: Linux Memory Management

---

## 14.1 Memory Overview

```bash
$ free -h
               total    used    free   shared  buff/cache  available
Mem:           15Gi     4.2Gi   8.1Gi    312Mi      3.0Gi     10.9Gi
Swap:          2.0Gi     0Bi    2.0Gi

# buff/cache: Memory used for filesystem caches (reclaimable)
# available:  Memory available for new processes (free + reclaimable)
```

> [!TIP]
> Linux aggressively uses free RAM as disk cache. "Used" memory doesn't mean your system is running out — check "available" instead.

## 14.2 Memory Zones

| Zone | Range (x86) | Purpose |
|------|-------------|---------|
| ZONE_DMA | 0–16 MB | Legacy ISA DMA |
| ZONE_DMA32 | 0–4 GB | 32-bit DMA capable devices |
| ZONE_NORMAL | All RAM | General purpose |
| ZONE_HIGHMEM | > 896 MB | 32-bit only (not needed on 64-bit) |

## 14.3 Page Cache

Linux keeps recently accessed file data in RAM:

```bash
# First read: from disk (slow)
$ time cat large_file > /dev/null
real 0m2.345s

# Second read: from page cache (fast!)
$ time cat large_file > /dev/null
real 0m0.045s

# View page cache usage
vmstat 1
# bi = blocks in (disk read), bo = blocks out (disk write)
# cache = page cache size
```

## 14.4 OOM Killer

When the system runs out of memory, the OOM Killer selects and kills a process:

```bash
# View OOM score (higher = more likely to be killed)
cat /proc/<PID>/oom_score

# Protect critical processes
echo -1000 > /proc/<PID>/oom_score_adj   # Never kill

# Make a process more likely to be killed
echo 1000 > /proc/<PID>/oom_score_adj    # Kill first

# View OOM events
dmesg | grep -i "oom\|out of memory"
journalctl -k | grep -i oom
```

## 14.5 Swap Management

```bash
# View swap usage
swapon --show
cat /proc/swaps

# Create swap file
fallocate -l 4G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

# Tune swappiness (0=avoid swapping, 100=aggressive swapping)
sysctl vm.swappiness=10          # Prefer keeping pages in RAM
```

## 14.6 Memory Monitoring

```bash
# Detailed memory stats
cat /proc/meminfo

# Per-process memory
pmap -x <PID>                    # Detailed memory map
smem                              # Shows PSS (Proportional Set Size)

# Memory usage over time
vmstat 1 10                       # Every second, 10 times
sar -r 1 10                       # Memory utilization
```

## 14.7 Huge Pages

For memory-intensive applications, using larger page sizes reduces TLB misses:

```bash
# Check huge page support
grep Huge /proc/meminfo

# Allocate huge pages
echo 512 > /proc/sys/vm/nr_hugepages   # 512 × 2MB = 1GB

# Transparent Huge Pages (automatic)
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never
```

---

**Next**: [Chapter 15: Linux File Systems →](./15_File_Systems.md)
