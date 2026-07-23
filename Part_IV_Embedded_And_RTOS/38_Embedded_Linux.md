# Chapter 38: Embedded Linux

---

## 38.1 When to Use Embedded Linux

Use Embedded Linux when you need:
- Full TCP/IP networking, web server, SSH
- Rich GUI (Qt, GTK)
- Complex file systems
- USB host, Bluetooth, WiFi stacks
- Running existing Linux software (Python, Node.js, Docker)
- Multi-process isolation (MMU required!)

## 38.2 Embedded Linux Components

```
┌──────────────────────────────────────────────┐
│             Your Application                  │
├──────────────────────────────────────────────┤
│  Root Filesystem (rootfs)                     │
│  ┌──────┬──────┬──────┬──────┬──────┐        │
│  │BusyBox│ libc │ libs │ /etc │ /dev │       │
│  │(utils)│(musl)│      │config│      │       │
│  └──────┴──────┴──────┴──────┴──────┘        │
├──────────────────────────────────────────────┤
│  Linux Kernel (with custom device tree)      │
├──────────────────────────────────────────────┤
│  Bootloader (U-Boot)                         │
├──────────────────────────────────────────────┤
│  Hardware (SoC: Cortex-A + DDR + peripherals)│
└──────────────────────────────────────────────┘
```

## 38.3 Build Systems

### Buildroot (Simpler)

```bash
# Download and configure
git clone https://github.com/buildroot/buildroot.git
cd buildroot
make raspberrypi4_64_defconfig    # Config for Raspberry Pi 4
make menuconfig                    # Customize
make -j$(nproc)                    # Build everything!

# Output in output/images/:
# - sdcard.img     (complete SD card image)
# - rootfs.tar     (root filesystem)
# - Image          (kernel image)
# - bcm2711-rpi-4-b.dtb (device tree)
```

### Yocto Project (More Flexible, Industry Standard)

```bash
# Yocto uses "recipes" to build each component
git clone git://git.yoctoproject.org/poky
cd poky
source oe-init-build-env
bitbake core-image-minimal         # Build minimal image

# Create custom recipe
# meta-mylayer/recipes-app/myapp/myapp_1.0.bb
SUMMARY = "My Application"
LICENSE = "MIT"
SRC_URI = "file://main.c"
do_compile() {
    ${CC} ${CFLAGS} ${LDFLAGS} -o myapp ${WORKDIR}/main.c
}
do_install() {
    install -d ${D}${bindir}
    install -m 0755 myapp ${D}${bindir}/
}
```

## 38.4 Device Trees in Detail

Device trees describe hardware to the kernel (replacing hard-coded board files):

```dts
// my_board.dts
/dts-v1/;
/ {
    model = "My Custom Board";
    compatible = "mycompany,myboard";
    
    chosen {
        stdout-path = &uart0;
    };
    
    memory@80000000 {
        device_type = "memory";
        reg = <0x80000000 0x20000000>;  // 512MB at 0x80000000
    };
    
    leds {
        compatible = "gpio-leds";
        status_led {
            label = "status";
            gpios = <&gpio1 5 GPIO_ACTIVE_LOW>;
            default-state = "on";
        };
    };
    
    i2c1: i2c@40005400 {
        compatible = "st,stm32-i2c";
        reg = <0x40005400 0x400>;
        clock-frequency = <100000>;
        
        temp_sensor@48 {
            compatible = "ti,tmp102";
            reg = <0x48>;
        };
    };
};
```

```bash
# Compile device tree
dtc -I dts -O dtb -o my_board.dtb my_board.dts

# View compiled device tree
fdtdump my_board.dtb
```

## 38.5 U-Boot Bootloader

```bash
# U-Boot interactive console
=> printenv                         # Show environment
=> setenv bootcmd 'fatload mmc 0:1 ${loadaddr} Image; booti ${loadaddr} - ${fdt_addr}'
=> setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait'
=> saveenv
=> boot                            # Execute bootcmd

# TFTP boot (for development)
=> setenv ipaddr 192.168.1.100
=> setenv serverip 192.168.1.1
=> tftp ${loadaddr} Image
=> tftp ${fdt_addr} my_board.dtb
=> booti ${loadaddr} - ${fdt_addr}
```

## 38.6 Real-Time Linux (PREEMPT_RT)

Make Linux suitable for soft real-time:

```bash
# Apply PREEMPT_RT patch to kernel source
cd linux-6.x
patch -p1 < ../patch-6.x-rt*.patch

# Enable in config
make menuconfig
# → General Setup → Preemption Model → Fully Preemptible Kernel (RT)

# Test latency
sudo cyclictest -m -t4 -p80 -i1000 -l10000
# Shows worst-case interrupt latency
# Stock Linux: 50-200µs worst case
# PREEMPT_RT: 10-50µs worst case (much better!)
```

## 38.7 Exercises

1. Build a minimal Linux system for QEMU using Buildroot. Boot it and log in.
2. Write a simple device tree for a custom board with an LED and I2C sensor.
3. Compare boot time of a Buildroot minimal image vs a full Ubuntu installation.

---

**Part IV Complete!** 🎉 You now understand embedded systems and RTOS.

**Next**: [Part V: Advanced Topics → Chapter 39](../Part_V_Advanced_Topics/39_Embedded_Networking.md)
