# Chapter 20: Building the Linux Kernel

---

## 20.1 Prerequisites

```bash
# Install build dependencies (Debian/Ubuntu)
sudo apt install build-essential libncurses-dev bison flex \
    libssl-dev libelf-dev bc dwarves cpio

# Install build dependencies (Fedora/RHEL)
sudo dnf install gcc make ncurses-devel bison flex elfutils-libelf-devel \
    openssl-devel bc dwarves
```

## 20.2 Getting the Source

```bash
# Option 1: From kernel.org
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.9.tar.xz
tar xf linux-6.9.tar.xz
cd linux-6.9

# Option 2: Git clone (includes full history)
git clone --depth 1 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
cd linux
```

## 20.3 Step-by-Step Build

```bash
# 1. Start clean (optional, removes all generated files)
make mrproper

# 2. Configure
make defconfig                    # Default config for current arch
# OR
cp /boot/config-$(uname -r) .config   # Start from running kernel
make olddefconfig                      # Accept defaults for new options
# OR
make menuconfig                   # Interactive configuration

# 3. Build the kernel image and modules
make -j$(nproc)                   # Use all CPU cores
# This creates:
#   arch/x86/boot/bzImage         — Compressed kernel image
#   vmlinux                       — Uncompressed kernel (for debugging)
#   *.ko files throughout          — Kernel modules

# 4. Install modules
sudo make modules_install
# Installs to /lib/modules/<version>/

# 5. Install kernel
sudo make install
# Copies vmlinuz and System.map to /boot/
# Updates bootloader (GRUB)

# 6. Update bootloader
sudo update-grub                  # Debian/Ubuntu
# OR
sudo grub2-mkconfig -o /boot/grub2/grub.cfg  # Fedora/RHEL

# 7. Reboot into new kernel
sudo reboot
# Select new kernel in GRUB menu
```

## 20.4 Build Targets

```bash
make vmlinux          # Uncompressed kernel ELF image (for debugging)
make bzImage          # Compressed kernel image (bootable, x86)
make zImage           # Compressed kernel image (ARM)
make Image            # Uncompressed kernel image (ARM64)
make modules          # Build only loadable modules
make dtbs             # Build device tree blobs (ARM/embedded)

make clean            # Remove most generated files (keeps .config)
make mrproper         # Remove ALL generated files including .config
make distclean        # mrproper + remove editor backups, patches

make headers_install  # Install sanitized kernel headers for user-space
make kernelrelease    # Print the kernel version string
```

## 20.5 Cross-Compilation

Build a kernel for a different architecture (e.g., ARM64 on an x86_64 host):

```bash
# Install cross-compiler
sudo apt install gcc-aarch64-linux-gnu

# Set environment variables
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-

# Configure and build
make defconfig                    # ARM64 default config
make -j$(nproc)                   # Cross-compile

# Output: arch/arm64/boot/Image (kernel image)
# Output: arch/arm64/boot/dts/*.dtb (device tree blobs)
```

## 20.6 Building a Single Module

```bash
# Build only one module (faster for development)
make M=drivers/net/ethernet/intel/e1000e

# Install only that module
sudo make M=drivers/net/ethernet/intel/e1000e modules_install
```

## 20.7 Kernel Version Customization

```bash
# Set a custom version suffix
# In .config:
# CONFIG_LOCALVERSION="-mykernel-v1"

# Or via Makefile (top-level):
# EXTRAVERSION = -custom1

# Check version
make kernelrelease
# Output: 6.9.0-mykernel-v1
```

## 20.8 DKMS — Dynamic Kernel Module Support

For modules that need to be rebuilt when the kernel updates:

```bash
# Install DKMS
sudo apt install dkms

# Register a module with DKMS
sudo dkms add -m mymodule -v 1.0
sudo dkms build -m mymodule -v 1.0
sudo dkms install -m mymodule -v 1.0

# DKMS automatically rebuilds on kernel upgrade
```

## 20.9 Exercises

1. Download, configure, and build a custom kernel with a unique `CONFIG_LOCALVERSION`.
2. Boot into your custom kernel and verify with `uname -r`.
3. Cross-compile a kernel for ARM64 using `ARCH=arm64`.
4. Use `make menuconfig` to enable/disable specific features and observe the effect on kernel size.

---

**Next**: [Chapter 21: Kernel Modules →](./21_Kernel_Modules.md)
