# Chapter 30: Microcontrollers (MCU) vs Microprocessors (MPU)

---

## 30.1 The Fundamental Difference

```
MCU (Microcontroller):                MPU (Microprocessor):
┌────────────────────────────┐       ┌────────────────┐
│  ┌─────┐ ┌─────┐ ┌─────┐  │       │    ┌─────┐     │
│  │ CPU │ │ RAM │ │Flash│  │       │    │ CPU │     │
│  │Core │ │(SRAM│ │     │  │       │    │Core │     │
│  └─────┘ │ KB) │ │     │  │       │    └─────┘     │
│  ┌─────┐ └─────┘ └─────┘  │       │    ┌─────┐     │
│  │Timer│ ┌─────┐ ┌─────┐  │       │    │Cache│     │
│  └─────┘ │UART │ │ ADC │  │       │    └─────┘     │
│  ┌─────┐ └─────┘ └─────┘  │       │    ┌─────┐     │
│  │GPIO │ ┌─────┐ ┌─────┐  │       │    │ MMU │     │
│  └─────┘ │ SPI │ │ I2C │  │       │    └─────┘     │
│  ┌─────┐ └─────┘ └─────┘  │       └───────┬────────┘
│  │ DMA │ ┌─────┐ ┌─────┐  │               │ Bus
│  └─────┘ │ PWM │ │ WDT │  │       ┌───────┼────────┐
│          └─────┘ └─────┘  │       │       │        │
│  Everything on ONE chip!   │     ┌─┴──┐ ┌──┴─┐ ┌───┴──┐
└────────────────────────────┘     │RAM │ │ROM │ │ I/O  │
                                   │(GB)│ │    │ │Chips │
                                   └────┘ └────┘ └──────┘
                                   External components needed!
```

## 30.2 Comparison Table

| Feature | MCU (Microcontroller) | MPU (Microprocessor) |
|---------|----------------------|---------------------|
| **CPU Speed** | 8 MHz - 480 MHz | 600 MHz - 3+ GHz |
| **Architecture** | Cortex-M, AVR, PIC, RISC-V | Cortex-A, x86 |
| **RAM** | 2 KB - 1 MB (on-chip SRAM) | 256 MB - 8+ GB (external DDR) |
| **Storage** | 16 KB - 2 MB (on-chip flash) | SD card, eMMC, NAND (GB) |
| **MMU** | Usually NO | YES |
| **Operating System** | Bare-metal or RTOS | Full Linux, Android |
| **Peripherals** | Built-in (GPIO, ADC, UART, SPI, I2C) | Needs external ICs |
| **Power** | µW - mW | 100s mW - Watts |
| **Boot time** | Milliseconds | Seconds |
| **Cost** | $0.50 - $10 | $5 - $50+ |
| **Typical products** | Sensors, motor control, remotes | Phones, routers, dashboards |

## 30.3 The MMU — Why It Matters

The **Memory Management Unit** enables virtual memory, process isolation, and memory protection.

```
WITHOUT MMU (MCU):                   WITH MMU (MPU):
┌────────────────────────┐          ┌────────────────────────┐
│ All code runs in same  │          │ Each process has its   │
│ address space          │          │ own virtual address    │
│                        │          │ space                  │
│ No protection between  │          │                        │
│ tasks — one bug can    │          │ Process A cannot       │
│ corrupt everything!    │          │ access Process B's     │
│                        │          │ memory                 │
│ No virtual memory      │          │                        │
│ No demand paging       │          │ Can run full Linux!    │
│ No mmap()              │          │ Virtual memory works!  │
└────────────────────────┘          └────────────────────────┘
```

## 30.4 ARM Architecture Overview

```
ARM Architecture Family:

Cortex-M (Microcontroller profile):
  M0/M0+  — Ultra-low power, simple (IoT sensors)
  M3      — Mid-range (general purpose MCU)
  M4      — DSP + optional FPU (signal processing, motor control)
  M7      — High performance MCU (480MHz, instruction cache)
  M23/M33 — Security extensions (TrustZone for Armv8-M)
  M55     — AI/ML capable (Helium DSP extensions)

Cortex-A (Application profile):
  A5/A7   — Efficient, lower performance (cheap phones)
  A9      — Mid-range (older tablets, routers)
  A53/A55 — Efficient 64-bit (Raspberry Pi 3/4)
  A72/A76 — High performance (phones, SBCs)
  A78/X1  — Flagship (latest phones, laptops)

Cortex-R (Real-Time profile):
  R4/R5   — Hard real-time (automotive, industrial)
  R52     — Safety-critical with MMU (automotive ASIL-D)
```

## 30.5 Decision Guide: MCU vs MPU

```
What do you need?
│
├── Rich OS (Linux, file systems, network stack)?
│   └── YES → MPU (Cortex-A, run Linux)
│
├── Simple, dedicated control loop?
│   └── YES → MCU (Cortex-M, bare-metal or RTOS)
│
├── Sub-millisecond deterministic response?
│   └── YES → MCU with RTOS (or Cortex-R)
│
├── GUI with touchscreen?
│   └── YES → MPU (Linux + Qt/LVGL) or high-end MCU with LVGL
│
├── WiFi/BLE + Cloud connectivity?
│   └── Simple → MCU (ESP32)
│   └── Complex → MPU (Linux + full network stack)
│
├── Battery-powered for years?
│   └── YES → MCU (deep sleep modes, µA current)
│
└── Cost < $2 per unit at volume?
    └── YES → MCU
```

## 30.6 Exercises

1. You're designing a smart irrigation system. It needs to read soil moisture (ADC), control a water valve (GPIO), run on battery for 6 months, and send daily reports via LoRa. Would you use an MCU or MPU? Justify.
2. You're building an in-car infotainment system with touchscreen, GPS, music, and Bluetooth. MCU or MPU? Why?
3. Research the differences between ARM Cortex-M4 and Cortex-A53. List at least 5 key differences.

---

**Next**: [Chapter 31: Serial Communication →](./31_Serial_Communication.md)
