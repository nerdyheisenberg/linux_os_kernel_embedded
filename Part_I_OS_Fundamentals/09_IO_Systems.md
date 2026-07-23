# Chapter 9: I/O Systems

> *"The fastest I/O is no I/O."* — Nils-Peter Nelson

---

## 9.1 I/O Hardware Overview

Every I/O device connects to the system through a **controller** with registers:

```
CPU ←───── System Bus (PCIe, AHB) ─────→ Memory (RAM)
                    │
              ┌─────┴─────┐
              │ I/O        │
              │ Controller │
              │ ┌────────┐ │
              │ │Status  │ │  ← Device status (busy, ready, error)
              │ │Command │ │  ← Commands sent by CPU (read, write, reset)
              │ │Data    │ │  ← Data to/from device
              │ └────────┘ │
              └─────┬──────┘
                    │
              ┌─────┴─────┐
              │  Device    │
              │ (disk, NIC,│
              │  keyboard) │
              └────────────┘
```

### Port-Mapped I/O vs Memory-Mapped I/O

| Feature | Port-Mapped I/O | Memory-Mapped I/O |
|---------|----------------|-------------------|
| **Access** | Special instructions (`in`, `out`) | Normal memory instructions (`load`, `store`) |
| **Address space** | Separate I/O address space | Same as memory address space |
| **Protection** | Requires I/O privilege | Use page table protection |
| **Used by** | x86 legacy devices | ARM, modern devices, PCIe |

```c
// Port-mapped I/O (x86)
outb(0x3F8, data);           // Write byte to serial port
data = inb(0x3F8);           // Read byte from serial port

// Memory-mapped I/O (common in embedded)
volatile uint32_t *uart_dr = (volatile uint32_t *)0x40004400;
*uart_dr = data;             // Write to UART data register
data = *uart_dr;             // Read from UART data register
```

---

## 9.2 I/O Techniques

### Programmed I/O (Polling)

CPU repeatedly checks device status in a loop:

```c
// Polling — CPU wastes time checking
void uart_send(uint8_t byte) {
    while (!(UART_STATUS & TX_READY)) {
        // Busy-wait — CPU does NOTHING useful here!
        // Could be spinning for milliseconds on slow devices
    }
    UART_DATA = byte;
}
```

**Pros**: Simple to implement  
**Cons**: Wastes CPU cycles, can't do other work while waiting

### Interrupt-Driven I/O

Device sends an interrupt when ready. CPU is free to do other work:

```c
// CPU initiates I/O, then does other work
void uart_send_async(uint8_t byte) {
    // Save byte for later
    tx_buffer = byte;
    // Enable TX interrupt
    UART_CTRL |= TX_INT_ENABLE;
}

// Interrupt fires when device is ready
void UART_IRQHandler(void) {
    if (UART_STATUS & TX_READY) {
        UART_DATA = tx_buffer;       // Send the byte
        UART_CTRL &= ~TX_INT_ENABLE; // Disable TX interrupt
    }
}
```

**Pros**: CPU free while waiting  
**Cons**: Interrupt overhead for each byte transferred; bad for high-speed bulk data

### DMA (Direct Memory Access)

A dedicated DMA controller transfers data directly between device and memory WITHOUT CPU involvement:

```
Without DMA:                           With DMA:
CPU reads byte from device             CPU programs DMA: source, dest, count
CPU writes byte to memory              DMA handles entire transfer
CPU reads byte from device             CPU does other work...
CPU writes byte to memory              ...
... (repeat 10000 times)               DMA interrupt: "Transfer complete!"
CPU involved in every single byte!     CPU only involved at start and end!
```

```c
// DMA transfer example (conceptual)
struct dma_descriptor {
    uint32_t src_addr;      // Source (device or memory)
    uint32_t dst_addr;      // Destination
    uint32_t count;         // Number of bytes
    uint32_t control;       // Direction, width, etc.
};

// Program DMA
dma_desc.src_addr = UART_DATA_REG;
dma_desc.dst_addr = (uint32_t)rx_buffer;
dma_desc.count = 1024;
dma_desc.control = DMA_PERIPH_TO_MEM | DMA_INT_ON_COMPLETE;
start_dma(&dma_desc);

// CPU is free to do other work...

// DMA interrupt when complete
void DMA_IRQHandler(void) {
    // All 1024 bytes are now in rx_buffer!
    process_data(rx_buffer, 1024);
    dma_clear_interrupt();
}
```

---

## 9.3 I/O Scheduling (Disk)

For HDDs (not SSDs), the order of disk operations affects performance because the read/write head must physically move.

### Disk Structure
```
               Spindle (motor)
                  │
        ┌─────────┼─────────┐
       ╱╱╱╱╱╱╱╱╱╱╱│╱╱╱╱╱╱╱╱╱╲
      ╱ Track 0              ╲    ← Platter (spinning disk)
     ╱   Track 1    Read/Write ╲
    ╱     Track 2   Head ←─────╱─── Arm
     ╲     ...              ╱
      ╲                   ╱
       ╲╲╲╲╲╲╲╲╲╲╲╲╲╲╲╲╱

Seek time:     Time to move head to correct track (~3-15ms)
Rotational delay: Time for sector to rotate under head (~2-6ms)
Transfer time: Time to read/write data (~0.01ms per sector)
```

### Scheduling Algorithms

Given: Head at track 53, request queue: [98, 183, 37, 122, 14, 124, 65, 67]

| Algorithm | Order | Total Head Movement |
|-----------|-------|-------------------|
| **FCFS** | 98, 183, 37, 122, 14, 124, 65, 67 | 640 tracks |
| **SSTF** (shortest seek time first) | 65, 67, 37, 14, 98, 122, 124, 183 | 236 tracks |
| **SCAN** (elevator) | 65, 67, 98, 122, 124, 183, 37, 14 | 331 tracks |
| **C-SCAN** | 65, 67, 98, 122, 124, 183, 14, 37 | 382 tracks |

> [!TIP]
> For SSDs, scheduling is much less important since there's no seek time. Linux uses the `none` (noop) I/O scheduler for SSDs.

```bash
# Check I/O scheduler
cat /sys/block/sda/queue/scheduler
# [mq-deadline] kyber bfq none

# Change scheduler
echo "bfq" > /sys/block/sda/queue/scheduler

# I/O monitoring
iostat -xz 1              # Disk statistics
iotop                       # Per-process I/O usage
```

---

## 9.4 Buffering and Caching

```
Application ──→ User Buffer ──→ Kernel Buffer (Page Cache) ──→ Device

Levels of buffering:
1. Application buffer (printf collects data, fflush writes to kernel)
2. Kernel page cache (kernel batches writes, syncs to disk periodically)
3. Device buffer (disk controller's own cache)
```

```c
// Force different levels of sync
fflush(fp);          // Flush C library buffer → kernel buffer
fsync(fd);           // Flush kernel buffer → disk hardware
fdatasync(fd);       // Like fsync but doesn't flush metadata

// The sync command
sync;                // Flush ALL dirty pages to disk
```

---

## 9.5 Exercises

1. Compare polling, interrupt-driven, and DMA I/O. When would you use each?
2. Trace the SCAN algorithm for head at position 50 with requests: 82, 170, 43, 140, 24, 16, 190.
3. Explain why Linux uses a `noop` scheduler for SSDs but `mq-deadline` for HDDs.
4. What is the purpose of the kernel page cache? Why doesn't Linux use all available RAM for applications?

---

**Next Chapter**: [Chapter 10: Inter-Process Communication →](./10_Inter_Process_Communication.md)
