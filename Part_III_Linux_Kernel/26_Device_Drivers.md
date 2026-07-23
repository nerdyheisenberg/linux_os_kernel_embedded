# Chapter 26: Device Drivers

---

## 26.1 Device Types in Linux

| Type | Device File | Interface | Example Devices |
|------|------------|-----------|-----------------|
| **Character** | `/dev/ttyS0`, `/dev/null` | Byte-by-byte access | Serial ports, keyboards, sensors |
| **Block** | `/dev/sda`, `/dev/nvme0n1` | Block-level access, buffered | Hard drives, SSDs |
| **Network** | No device file (use sockets) | Packets via socket API | Ethernet, Wi-Fi |

## 26.2 Character Device Driver — Complete Example

```c
#include <linux/module.h>
#include <linux/fs.h>
#include <linux/cdev.h>
#include <linux/device.h>
#include <linux/uaccess.h>

#define DEVICE_NAME "mychardev"
#define BUF_SIZE 1024

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("Simple Character Device Driver");

static dev_t dev_num;              // Major/minor number
static struct cdev my_cdev;        // Character device structure
static struct class *my_class;     // Device class
static char device_buffer[BUF_SIZE];
static int buffer_len = 0;
static DEFINE_MUTEX(dev_mutex);

// Called when user opens the device
static int dev_open(struct inode *inode, struct file *file)
{
    pr_info("mychardev: opened\n");
    return 0;
}

// Called when user reads from the device
static ssize_t dev_read(struct file *file, char __user *buf,
                         size_t count, loff_t *pos)
{
    int bytes_to_read;

    mutex_lock(&dev_mutex);
    bytes_to_read = min((int)count, buffer_len - (int)*pos);
    if (bytes_to_read <= 0) {
        mutex_unlock(&dev_mutex);
        return 0;  // EOF
    }

    if (copy_to_user(buf, device_buffer + *pos, bytes_to_read)) {
        mutex_unlock(&dev_mutex);
        return -EFAULT;
    }

    *pos += bytes_to_read;
    mutex_unlock(&dev_mutex);
    pr_info("mychardev: read %d bytes\n", bytes_to_read);
    return bytes_to_read;
}

// Called when user writes to the device
static ssize_t dev_write(struct file *file, const char __user *buf,
                          size_t count, loff_t *pos)
{
    int bytes_to_write;

    mutex_lock(&dev_mutex);
    bytes_to_write = min((int)count, BUF_SIZE - 1);
    if (copy_from_user(device_buffer, buf, bytes_to_write)) {
        mutex_unlock(&dev_mutex);
        return -EFAULT;
    }

    buffer_len = bytes_to_write;
    device_buffer[buffer_len] = '\0';
    mutex_unlock(&dev_mutex);
    pr_info("mychardev: wrote %d bytes\n", bytes_to_write);
    return bytes_to_write;
}

// Called when user closes the device
static int dev_release(struct inode *inode, struct file *file)
{
    pr_info("mychardev: closed\n");
    return 0;
}

// File operations structure — tells kernel which functions to call
static const struct file_operations fops = {
    .owner   = THIS_MODULE,
    .open    = dev_open,
    .read    = dev_read,
    .write   = dev_write,
    .release = dev_release,
};

static int __init chardev_init(void)
{
    // 1. Allocate major/minor number dynamically
    if (alloc_chrdev_region(&dev_num, 0, 1, DEVICE_NAME) < 0) {
        pr_err("Failed to allocate device number\n");
        return -1;
    }
    pr_info("mychardev: major=%d, minor=%d\n", MAJOR(dev_num), MINOR(dev_num));

    // 2. Initialize and add the cdev structure
    cdev_init(&my_cdev, &fops);
    my_cdev.owner = THIS_MODULE;
    if (cdev_add(&my_cdev, dev_num, 1) < 0) {
        unregister_chrdev_region(dev_num, 1);
        return -1;
    }

    // 3. Create device class (appears in /sys/class/)
    my_class = class_create(DEVICE_NAME);
    if (IS_ERR(my_class)) {
        cdev_del(&my_cdev);
        unregister_chrdev_region(dev_num, 1);
        return PTR_ERR(my_class);
    }

    // 4. Create device node (auto-creates /dev/mychardev via udev)
    if (IS_ERR(device_create(my_class, NULL, dev_num, NULL, DEVICE_NAME))) {
        class_destroy(my_class);
        cdev_del(&my_cdev);
        unregister_chrdev_region(dev_num, 1);
        return -1;
    }

    pr_info("mychardev: initialized successfully\n");
    return 0;
}

static void __exit chardev_exit(void)
{
    device_destroy(my_class, dev_num);
    class_destroy(my_class);
    cdev_del(&my_cdev);
    unregister_chrdev_region(dev_num, 1);
    pr_info("mychardev: removed\n");
}

module_init(chardev_init);
module_exit(chardev_exit);
```

### Using the Driver

```bash
# Build and load
make
sudo insmod mychardev.ko

# Check device file was created
ls -la /dev/mychardev

# Write to device
echo "Hello from userspace!" | sudo tee /dev/mychardev

# Read from device
sudo cat /dev/mychardev
# Output: Hello from userspace!

# Unload
sudo rmmod mychardev
```

## 26.3 Platform Drivers and Device Trees

Modern Linux uses the **platform bus** and **device trees** (DT) for hardware description:

```c
// Device Tree snippet (arch/arm64/boot/dts/...)
my_sensor: sensor@40013800 {
    compatible = "mycompany,temp-sensor";
    reg = <0x40013800 0x400>;      // Register address range
    interrupts = <GIC_SPI 47 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&rcc SENSOR_CLK>;
    status = "okay";
};
```

```c
// Matching platform driver
#include <linux/platform_device.h>
#include <linux/of.h>

static int my_sensor_probe(struct platform_device *pdev)
{
    struct resource *res;
    void __iomem *base;

    // Get memory resource from device tree
    res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    base = devm_ioremap_resource(&pdev->dev, res);
    if (IS_ERR(base))
        return PTR_ERR(base);

    // Get IRQ from device tree
    int irq = platform_get_irq(pdev, 0);

    dev_info(&pdev->dev, "Sensor probed, base=%p, irq=%d\n", base, irq);
    return 0;
}

static int my_sensor_remove(struct platform_device *pdev)
{
    dev_info(&pdev->dev, "Sensor removed\n");
    return 0;
}

// Match table: matches "compatible" string in device tree
static const struct of_device_id my_sensor_of_match[] = {
    { .compatible = "mycompany,temp-sensor" },
    { /* sentinel */ }
};
MODULE_DEVICE_TABLE(of, my_sensor_of_match);

static struct platform_driver my_sensor_driver = {
    .probe  = my_sensor_probe,
    .remove = my_sensor_remove,
    .driver = {
        .name = "my-temp-sensor",
        .of_match_table = my_sensor_of_match,
    },
};
module_platform_driver(my_sensor_driver);  // Macro handles init/exit
```

## 26.4 The `devm_` Managed Resources Pattern

```c
// devm_ functions auto-free resources when device is removed
// No need to manually free in remove() — less error-prone!

void __iomem *base = devm_ioremap_resource(&pdev->dev, res);
void *buf = devm_kzalloc(&pdev->dev, size, GFP_KERNEL);
int ret = devm_request_irq(&pdev->dev, irq, handler, 0, "name", data);
struct clk *clk = devm_clk_get(&pdev->dev, NULL);
```

## 26.5 Exercises

1. Write and test the complete character device driver from section 26.2.
2. Add `ioctl` support to your driver (e.g., `IOCTL_CLEAR_BUFFER`, `IOCTL_GET_BUFFER_SIZE`).
3. Add poll/select support so user-space programs can wait for data.

---

**Next**: [Chapter 27: Interrupt Handling →](./27_Interrupt_Handling.md)
