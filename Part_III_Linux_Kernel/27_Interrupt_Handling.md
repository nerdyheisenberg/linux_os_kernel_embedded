# Chapter 27: Interrupt Handling

---

## 27.1 What Are Interrupts?

Interrupts are hardware signals that tell the CPU to **stop what it's doing** and handle an event (key press, network packet, timer tick, DMA completion).

```
CPU executing normal code
        │
        ├── Hardware raises interrupt line (IRQ)
        │
        ▼
CPU saves current state (registers, PC)
        │
        ▼
CPU looks up Interrupt Descriptor Table (IDT)
        │
        ▼
Jump to Interrupt Service Routine (ISR)
        │
        ▼
ISR handles the interrupt
        │
        ▼
ISR returns, CPU restores state
        │
        ▼
CPU resumes normal code
```

## 27.2 Top Half vs Bottom Half

Interrupt handlers must be **fast** (they block other interrupts). Split work into:

- **Top Half (Hardirq)**: Runs immediately, minimal work, interrupts disabled
- **Bottom Half**: Runs later, does the heavy lifting, interrupts enabled

```
HARDWARE IRQ fires
       │
       ▼
┌─────────────────────────────────┐
│ TOP HALF (hardirq context)      │
│ - Acknowledge hardware          │
│ - Read urgent data from device  │
│ - Schedule bottom half          │
│ - Return IRQ_HANDLED            │
│                                 │
│ ⚠ CANNOT SLEEP                 │
│ ⚠ MUST BE FAST (< few µs)     │
│ ⚠ Cannot use mutex, kmalloc    │
│   (GFP_KERNEL), copy_from_user │
└───────────┬─────────────────────┘
            │ schedules
            ▼
┌─────────────────────────────────┐
│ BOTTOM HALF                     │
│ (softirq / tasklet / workqueue) │
│ - Process the data              │
│ - Can do more complex work      │
│ - Runs when kernel re-enables   │
│   interrupts                    │
└─────────────────────────────────┘
```

## 27.3 Registering an Interrupt Handler

```c
#include <linux/interrupt.h>

// Top half — runs in interrupt context
static irqreturn_t my_irq_handler(int irq, void *dev_id)
{
    struct my_device *dev = dev_id;

    // 1. Check if this device actually generated the interrupt
    u32 status = ioread32(dev->base + STATUS_REG);
    if (!(status & IRQ_PENDING))
        return IRQ_NONE;  // Not our interrupt

    // 2. Acknowledge the interrupt in hardware
    iowrite32(IRQ_ACK, dev->base + STATUS_REG);

    // 3. Read urgent data
    dev->rx_data = ioread32(dev->base + DATA_REG);

    // 4. Schedule bottom half for processing
    tasklet_schedule(&dev->rx_tasklet);

    return IRQ_HANDLED;
}

// Register in probe function
ret = devm_request_irq(&pdev->dev, irq, my_irq_handler,
                       IRQF_SHARED,        // IRQ can be shared with other devices
                       "my-device",         // Name (appears in /proc/interrupts)
                       my_dev);             // dev_id (passed to handler)
```

## 27.4 Bottom Half Mechanisms

### Tasklets (Simple, per-CPU)

```c
// Define tasklet
static void my_tasklet_func(unsigned long data)
{
    struct my_device *dev = (struct my_device *)data;
    // Process the data read in top half
    process_rx_data(dev->rx_data);
}
DECLARE_TASKLET(my_tasklet, my_tasklet_func, (unsigned long)&my_dev);

// Schedule from top half
tasklet_schedule(&my_tasklet);
```

### Workqueues (Can sleep, most flexible)

```c
#include <linux/workqueue.h>

static void my_work_func(struct work_struct *work)
{
    struct my_device *dev = container_of(work, struct my_device, my_work);
    // Can sleep here! kmalloc(GFP_KERNEL), mutex, I/O — all OK
    process_data(dev);
}

// In device struct
struct my_device {
    struct work_struct my_work;
    // ...
};

// Initialize
INIT_WORK(&dev->my_work, my_work_func);

// Schedule from top half
schedule_work(&dev->my_work);

// Delayed work (runs after a delay)
INIT_DELAYED_WORK(&dev->delayed_work, my_delayed_func);
schedule_delayed_work(&dev->delayed_work, msecs_to_jiffies(100)); // 100ms delay
```

### Threaded IRQs (Modern preferred approach)

```c
// Combines top and bottom half in one request
ret = devm_request_threaded_irq(&pdev->dev, irq,
    my_hardirq_handler,    // Top half (quick, in IRQ context)
    my_thread_handler,     // Bottom half (runs in kernel thread, CAN sleep)
    IRQF_SHARED,
    "my-device",
    my_dev);

// Or use IRQF_ONESHOT for simple cases:
ret = devm_request_threaded_irq(&pdev->dev, irq,
    NULL,                  // No hardirq handler (just mask and wake thread)
    my_thread_handler,     // Everything in thread handler
    IRQF_ONESHOT,         // Keep IRQ masked until thread handler completes
    "my-device",
    my_dev);
```

## 27.5 Viewing Interrupts

```bash
cat /proc/interrupts
#            CPU0       CPU1       CPU2       CPU3
#   0:         45          0          0          0   IO-APIC   2-edge      timer
#   1:       1023          0          0          0   IO-APIC   1-edge      i8042 (keyboard)
#   8:          0          0          0          1   IO-APIC   8-edge      rtc0
#  16:      98345          0          0          0   IO-APIC  16-fasteoi   ahci
#  18:          0          0          0          0   IO-APIC  18-fasteoi   i801_smbus
# 120:          0      45231          0          0   PCI-MSI  524288-edge  nvme0q1
# NMI:          3          2          2          2   Non-maskable interrupts
# LOC:     987654     876543     765432     654321   Local timer interrupts
# RES:      12345      11234       9876       8765   Rescheduling interrupts

# Interrupt affinity (which CPUs handle which IRQ)
cat /proc/irq/120/smp_affinity_list    # e.g., "0-3" or "1"
echo 2 > /proc/irq/120/smp_affinity_list  # Pin to CPU 2
```

## 27.6 Exercises

1. Explain the difference between top half and bottom half interrupt handling. Why is this split necessary?
2. When would you choose a tasklet vs a workqueue vs a threaded IRQ?
3. Monitor `/proc/interrupts` on your system. Which interrupts fire most frequently? Why?

---

**Next**: [Chapter 28: Kernel Debugging →](./28_Kernel_Debugging.md)
