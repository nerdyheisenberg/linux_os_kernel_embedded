# Chapter 29: Introduction to Embedded Systems

---

## 29.1 What Is an Embedded System?

An embedded system is a **computer designed for a specific task**, embedded within a larger device. Unlike a general-purpose PC, it has:

- **Dedicated function**: Does one thing (or a few related things)
- **Constrained resources**: Limited CPU, RAM, storage, power
- **Real-time requirements**: Must respond to events within deadlines
- **Reliability**: Must work 24/7, often for years without rebooting

### Examples Everywhere

| Everyday | Industrial | Automotive | Medical |
|----------|-----------|------------|---------|
| Smart thermostat | PLC controllers | Engine control (ECU) | Pacemaker |
| Washing machine | Robot arms | ABS braking | Insulin pump |
| Fitness tracker | CNC machines | Infotainment | MRI machine |
| Smart doorbell | SCADA systems | ADAS/self-driving | Patient monitor |
| TV remote | Flow meters | Battery management | Hearing aid |

## 29.2 Embedded vs General-Purpose Computer

| Feature | Embedded System | Desktop/Server |
|---------|----------------|----------------|
| **Purpose** | Specific task | General computing |
| **CPU** | MCU (MHz, single core) | Multi-core GHz CPU |
| **RAM** | KB to MB (e.g., 256KB) | GB (e.g., 16GB) |
| **Storage** | Flash (KB to MB) | SSD/HDD (TB) |
| **OS** | Bare-metal, RTOS, or Embedded Linux | Full OS (Linux, Windows) |
| **Power** | µW to mW (battery/solar) | Watts (wall power) |
| **UI** | None, LED, small LCD | Full GUI |
| **Cost** | $0.50 - $20 per unit | $500+ |
| **Boot time** | Milliseconds | Seconds to minutes |
| **Lifecycle** | Years without reboot | Rebooted frequently |

## 29.3 Embedded System Architecture

```
┌──────────────────────────────────────────────────────┐
│                    SOFTWARE                           │
│  ┌──────────────────────────────────────────────┐    │
│  │  Application Layer                            │    │
│  │  (sensor reading, control logic, comms)       │    │
│  └──────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────┐    │
│  │  Middleware / RTOS                            │    │
│  │  (task scheduling, IPC, timers)               │    │
│  └──────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────┐    │
│  │  Hardware Abstraction Layer (HAL)             │    │
│  │  (portable register access wrappers)          │    │
│  └──────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────┐    │
│  │  Board Support Package (BSP)                  │    │
│  │  (startup code, clock config, linker script)  │    │
│  └──────────────────────────────────────────────┘    │
├──────────────────────────────────────────────────────┤
│                    HARDWARE                           │
│  ┌──────┬──────┬──────┬──────┬──────┬──────┐        │
│  │ CPU  │ RAM  │Flash │ GPIO │ UART │ ADC  │        │
│  │ Core │(SRAM)│(Code)│      │      │      │        │
│  └──────┴──────┴──────┴──────┴──────┴──────┘        │
│  ┌──────┬──────┬──────┬──────┬──────┬──────┐        │
│  │ SPI  │ I2C  │Timer │ DMA  │ PWM  │ WDT  │        │
│  └──────┴──────┴──────┴──────┴──────┴──────┘        │
│  ┌──────────────────────────────────────────┐        │
│  │  External: Sensors, Motors, Displays,    │        │
│  │  Communication Modules (BLE, WiFi, LoRa) │        │
│  └──────────────────────────────────────────┘        │
└──────────────────────────────────────────────────────┘
```

## 29.4 The Embedded Development Workflow

```
1. Write Code (host PC)
       │
2. Cross-compile (arm-none-eabi-gcc)
       │
3. Flash firmware to target (via JTAG/SWD/USB)
       │
4. Debug on target (via GDB + probe)
       │
5. Test on actual hardware
```

```bash
# Cross-compilation example for ARM Cortex-M
arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -O2 \
    -c main.c -o main.o

arm-none-eabi-ld -T linker_script.ld \
    main.o startup.o -o firmware.elf

arm-none-eabi-objcopy -O binary firmware.elf firmware.bin

# Flash to target
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg \
    -c "program firmware.bin 0x08000000 verify reset exit"
```

## 29.5 Bare-Metal Programming

The simplest approach — no OS, direct hardware access:

```c
// Bare-metal LED blink on STM32 (simplified)
#include <stdint.h>

// Register addresses (from the MCU datasheet)
#define RCC_AHB1ENR     (*(volatile uint32_t *)0x40023830)
#define GPIOA_MODER     (*(volatile uint32_t *)0x40020000)
#define GPIOA_ODR       (*(volatile uint32_t *)0x40020014)

// Simple delay (busy-wait)
void delay(volatile uint32_t count) {
    while (count--);
}

int main(void) {
    // Enable clock for GPIO port A
    RCC_AHB1ENR |= (1 << 0);

    // Configure pin PA5 as output
    GPIOA_MODER &= ~(3 << 10);   // Clear bits
    GPIOA_MODER |=  (1 << 10);   // Set as output

    while (1) {
        GPIOA_ODR ^= (1 << 5);   // Toggle PA5 (LED)
        delay(1000000);
    }
}
```

### When to Use Bare-Metal

| ✅ Use Bare-Metal | ❌ Don't Use Bare-Metal |
|---|---|
| Very simple, single-function devices | Multiple concurrent tasks |
| Ultra-low power (deep sleep management) | Network connectivity needed |
| Extremely cost-sensitive (tiny MCU) | Complex state machines |
| Hard real-time (sub-microsecond timing) | Large codebase / team |
| < 1000 lines of code | Need maintainability |

## 29.6 Common Development Boards

| Board | MCU/CPU | RAM | Flash | Good For |
|-------|---------|-----|-------|----------|
| Arduino Uno | ATmega328P (8-bit, 16MHz) | 2KB | 32KB | Learning basics |
| STM32 Nucleo | Cortex-M4 (168MHz) | 128-256KB | 512KB-1MB | Professional embedded |
| ESP32 | Xtensa (240MHz) | 520KB | 4MB | IoT/WiFi/BLE |
| Raspberry Pi Pico | RP2040 (133MHz, dual core) | 264KB | 2MB | Hobby / education |
| BeagleBone Black | Cortex-A8 (1GHz) | 512MB | 4GB eMMC | Embedded Linux |
| Raspberry Pi 4 | Cortex-A72 (1.5GHz quad) | 1-8GB | microSD | Desktop-class embedded |

## 29.7 Exercises

1. Research the datasheet for STM32F411 (or any MCU you have). Find: CPU speed, RAM size, flash size, available peripherals.
2. Explain the difference between bare-metal programming and using an RTOS. When would you choose each?
3. What is a watchdog timer? Why is it critical in embedded systems?
4. Explain what a linker script does in embedded development. Why is it needed?

---

**Next**: [Chapter 30: MCU vs MPU →](./30_MCU_vs_MPU.md)
