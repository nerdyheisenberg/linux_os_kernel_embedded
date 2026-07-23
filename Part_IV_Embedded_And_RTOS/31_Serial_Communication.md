# Chapter 31: Serial Communication Protocols

> *"The protocol is the most important thing about serial communication."*

---

## 31.1 Overview of Serial Protocols

```
                          Speed        Wires    Bus/P2P   Distance
UART (RS-232)          9600-921600      2-3     Point     ~15m
SPI                    Up to 100 MHz    4+      Bus       ~1m (PCB)
I2C                    100K-3.4 MHz     2       Bus       ~1m
CAN                    Up to 1 Mbps     2       Bus       ~40m (1Mbps)
RS-485                 Up to 10 Mbps    2       Bus       ~1200m
USB                    1.5M-20 Gbps     4       Tree      ~5m
1-Wire                 16 Kbps          1       Bus       ~300m
```

---

## 31.2 UART (Universal Asynchronous Receiver/Transmitter)

The simplest serial protocol. No clock signal — both sides agree on baud rate beforehand.

### Signal Format

```
Idle ─────┐    ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌──── Idle
(HIGH)    │    │ D0│ │ D1│ │ D2│ │ D3│ │ D4│ │ D5│ │ D6│ │ D7│ │
          └────┘   └─┘   └─┘   └─┘   └─┘   └─┘   └─┘   └─┘   └─┘
          START  <------- 8 DATA BITS -------->  PARITY STOP
           BIT              (LSB first)           BIT   BIT

Common settings: 115200 baud, 8N1 (8 data bits, No parity, 1 stop bit)
```

### UART on MCU (STM32 HAL)

```c
// STM32 HAL UART Example
#include "stm32f4xx_hal.h"

UART_HandleTypeDef huart2;

// Initialize UART
void uart_init(void) {
    huart2.Instance = USART2;
    huart2.Init.BaudRate = 115200;
    huart2.Init.WordLength = UART_WORDLENGTH_8B;
    huart2.Init.StopBits = UART_STOPBITS_1;
    huart2.Init.Parity = UART_PARITY_NONE;
    huart2.Init.Mode = UART_MODE_TX_RX;
    huart2.Init.HwFlowCtl = UART_HWCONTROL_NONE;
    HAL_UART_Init(&huart2);
}

// Blocking transmit
void uart_send(const char *str) {
    HAL_UART_Transmit(&huart2, (uint8_t *)str, strlen(str), HAL_MAX_DELAY);
}

// Blocking receive
void uart_receive(uint8_t *buf, uint16_t len) {
    HAL_UART_Receive(&huart2, buf, len, HAL_MAX_DELAY);
}

// Interrupt-driven receive (non-blocking)
uint8_t rx_byte;
void start_uart_rx(void) {
    HAL_UART_Receive_IT(&huart2, &rx_byte, 1);
}
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart) {
    // Process rx_byte
    ring_buffer_put(&rx_buffer, rx_byte);
    // Re-arm for next byte
    HAL_UART_Receive_IT(huart, &rx_byte, 1);
}
```

### UART on Linux

```c
#include <termios.h>
#include <fcntl.h>
#include <unistd.h>

int serial_open(const char *port) {
    int fd = open(port, O_RDWR | O_NOCTTY);
    if (fd < 0) return -1;

    struct termios tty;
    tcgetattr(fd, &tty);

    cfsetospeed(&tty, B115200);     // Output baud rate
    cfsetispeed(&tty, B115200);     // Input baud rate

    tty.c_cflag &= ~PARENB;        // No parity
    tty.c_cflag &= ~CSTOPB;        // 1 stop bit
    tty.c_cflag &= ~CSIZE;
    tty.c_cflag |= CS8;            // 8 data bits
    tty.c_cflag |= CREAD | CLOCAL; // Enable read, ignore modem control
    tty.c_cflag &= ~CRTSCTS;       // No hardware flow control

    tty.c_lflag &= ~(ICANON | ECHO | ECHOE | ISIG);  // Raw mode
    tty.c_iflag &= ~(IXON | IXOFF | IXANY);          // No software flow control
    tty.c_oflag &= ~OPOST;                             // Raw output

    tty.c_cc[VMIN] = 1;            // Read blocks until 1 byte
    tty.c_cc[VTIME] = 10;          // 1 second timeout

    tcsetattr(fd, TCSANOW, &tty);
    return fd;
}

// Usage
int fd = serial_open("/dev/ttyUSB0");
write(fd, "Hello MCU!\n", 11);
char buf[256];
int n = read(fd, buf, sizeof(buf));
```

### Ring Buffer (Essential for UART)

```c
// Ring buffer — the standard pattern for buffering UART data
#define RING_SIZE 256

typedef struct {
    uint8_t buffer[RING_SIZE];
    volatile uint16_t head;   // Write position
    volatile uint16_t tail;   // Read position
} ring_buffer_t;

void ring_put(ring_buffer_t *rb, uint8_t byte) {
    uint16_t next = (rb->head + 1) % RING_SIZE;
    if (next != rb->tail) {  // Check not full
        rb->buffer[rb->head] = byte;
        rb->head = next;
    }
}

int ring_get(ring_buffer_t *rb, uint8_t *byte) {
    if (rb->head == rb->tail) return 0;  // Empty
    *byte = rb->buffer[rb->tail];
    rb->tail = (rb->tail + 1) % RING_SIZE;
    return 1;
}

int ring_available(ring_buffer_t *rb) {
    return (rb->head - rb->tail + RING_SIZE) % RING_SIZE;
}
```

---

## 31.3 SPI (Serial Peripheral Interface)

Full-duplex, synchronous, high-speed. Master generates clock, selects slave with CS (Chip Select).

```
Master                          Slave
┌──────────┐                   ┌──────────┐
│          │── SCLK (Clock) ──→│          │
│          │── MOSI (Data) ───→│          │  Master Out, Slave In
│          │←─ MISO (Data) ────│          │  Master In, Slave Out
│          │── CS (Select) ───→│          │  Active LOW
└──────────┘                   └──────────┘

Multiple slaves: each has its own CS line
Master ── CS0 ──→ Slave 0
       ── CS1 ──→ Slave 1
       ── CS2 ──→ Slave 2
```

### SPI Modes

| Mode | CPOL | CPHA | Clock Idle | Data Sampled |
|------|------|------|------------|--------------|
| 0 | 0 | 0 | Low | Rising edge |
| 1 | 0 | 1 | Low | Falling edge |
| 2 | 1 | 0 | High | Falling edge |
| 3 | 1 | 1 | High | Rising edge |

```c
// SPI communication (STM32 HAL)
uint8_t tx_data[4] = {0x01, 0x02, 0x03, 0x04};
uint8_t rx_data[4];

HAL_GPIO_WritePin(CS_GPIO_Port, CS_Pin, GPIO_PIN_RESET);  // CS LOW (select)
HAL_SPI_TransmitReceive(&hspi1, tx_data, rx_data, 4, HAL_MAX_DELAY);
HAL_GPIO_WritePin(CS_GPIO_Port, CS_Pin, GPIO_PIN_SET);    // CS HIGH (deselect)

// Linux userspace SPI (via spidev)
#include <linux/spi/spidev.h>
int fd = open("/dev/spidev0.0", O_RDWR);
struct spi_ioc_transfer xfer = {
    .tx_buf = (unsigned long)tx_data,
    .rx_buf = (unsigned long)rx_data,
    .len = 4,
    .speed_hz = 1000000,     // 1 MHz
    .bits_per_word = 8,
};
ioctl(fd, SPI_IOC_MESSAGE(1), &xfer);
```

---

## 31.4 I2C (Inter-Integrated Circuit)

Two-wire, half-duplex, multi-master bus. Uses addressing to select slaves.

```
        ┌──── VCC
        │
       ┌┴┐   ┌┴┐     Pull-up resistors (4.7kΩ typical)
       └┬┘   └┬┘
        │     │
Master──┼─────┼──── SDA (Data)    ──── Slave 1 (addr: 0x48)
        │     │                    ──── Slave 2 (addr: 0x68)
Master──┼─────┼──── SCL (Clock)   ──── Slave 3 (addr: 0x3C)

All devices share the SAME 2 wires!
Each slave has a unique 7-bit address (0x00 - 0x7F)
```

### I2C Protocol

```
START    ADDRESS + R/W    ACK    DATA       ACK    DATA       ACK    STOP
  │     ┌──────────────┐  │    ┌────────┐  │    ┌────────┐  │      │
──┘ SDA │ A6 A5..A1 A0 │──┘   │ D7...D0│──┘   │ D7...D0│──┘   ┌──
        │  (7-bit addr) │      │        │      │        │      │
  │     └──────────────┘       └────────┘      └────────┘      │
──┘ SCL ╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲      ╱╲╱╲╱╲╱╲╱╲    ╱╲╱╲╱╲╱╲╱╲   ┌──
```

```c
// I2C read from sensor (STM32 HAL)
#define SENSOR_ADDR 0x48    // 7-bit address
uint8_t reg = 0x00;         // Temperature register
uint8_t data[2];

// Write register address, then read 2 bytes
HAL_I2C_Mem_Read(&hi2c1, SENSOR_ADDR << 1, reg, I2C_MEMADD_SIZE_8BIT,
                 data, 2, HAL_MAX_DELAY);
int16_t temp_raw = (data[0] << 8) | data[1];
float temperature = temp_raw * 0.0625;

// Linux userspace I2C
#include <linux/i2c-dev.h>
int fd = open("/dev/i2c-1", O_RDWR);
ioctl(fd, I2C_SLAVE, 0x48);
uint8_t reg = 0x00;
write(fd, &reg, 1);                    // Write register address
read(fd, data, 2);                     // Read 2 bytes
```

```bash
# Linux I2C utilities
i2cdetect -y 1              # Scan bus 1 for devices
i2cget -y 1 0x48 0x00 w     # Read word from device 0x48, register 0x00
i2cset -y 1 0x48 0x01 0x60  # Write 0x60 to device 0x48, register 0x01
i2cdump -y 1 0x48           # Dump all registers
```

---

## 31.5 CAN Bus (Controller Area Network)

Used extensively in automotive and industrial. Multi-master, differential signaling, very robust.

```
                CAN Bus (2 wires: CAN_H and CAN_L)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    │         │          │          │         │
┌───┴───┐ ┌───┴───┐ ┌───┴───┐ ┌───┴───┐ ┌───┴───┐
│ECU 1  │ │ECU 2  │ │ECU 3  │ │ECU 4  │ │ECU 5  │
│Engine │ │ABS    │ │Airbag │ │Dash   │ │Trans  │
└───────┘ └───────┘ └───────┘ └───────┘ └───────┘
120Ω                                           120Ω
terminator                                terminator

Frame format:
┌──────┬────┬──────┬──────────────┬──────┬──────┐
│ SOF  │ ID │ DLC  │    DATA      │ CRC  │ ACK  │
│1 bit │11b │4 bits│ 0-8 bytes    │15+1  │ 2    │
└──────┴────┴──────┴──────────────┴──────┴──────┘
```

```c
// Linux CAN (SocketCAN)
#include <linux/can.h>
#include <net/if.h>
#include <sys/socket.h>
#include <sys/ioctl.h>

int fd = socket(PF_CAN, SOCK_RAW, CAN_RAW);
struct ifreq ifr;
strcpy(ifr.ifr_name, "can0");
ioctl(fd, SIOCGIFINDEX, &ifr);

struct sockaddr_can addr = {
    .can_family = AF_CAN,
    .can_ifindex = ifr.ifr_ifindex,
};
bind(fd, (struct sockaddr *)&addr, sizeof(addr));

// Send CAN frame
struct can_frame frame = {
    .can_id = 0x123,
    .can_dlc = 4,
    .data = {0xDE, 0xAD, 0xBE, 0xEF},
};
write(fd, &frame, sizeof(frame));

// Receive CAN frame
struct can_frame rx;
read(fd, &rx, sizeof(rx));
printf("ID: 0x%X, Data: %02X %02X %02X %02X\n",
       rx.can_id, rx.data[0], rx.data[1], rx.data[2], rx.data[3]);
```

```bash
# Linux CAN setup
sudo ip link set can0 type can bitrate 500000
sudo ip link set can0 up
candump can0                      # Monitor all CAN traffic
cansend can0 123#DEADBEEF         # Send a frame
```

---

## 31.6 Protocol Comparison

| Feature | UART | SPI | I2C | CAN |
|---------|------|-----|-----|-----|
| **Wires** | 2 (TX, RX) | 4+ (SCLK, MOSI, MISO, CS) | 2 (SDA, SCL) | 2 (CAN_H, CAN_L) |
| **Speed** | Up to 921.6 Kbps | Up to 100 MHz | Up to 3.4 MHz | Up to 1 Mbps |
| **Duplex** | Full | Full | Half | Half |
| **Topology** | Point-to-point | Star (1 master, N slaves) | Bus (multi-master) | Bus (multi-master) |
| **Addressing** | None (hardware) | Chip select lines | 7-bit address | Message ID |
| **Distance** | ~15m | PCB-level (~1m) | ~1m | ~40m at 1Mbps |
| **Error detection** | Parity (optional) | None built-in | ACK/NACK | CRC, ACK, stuff bits |
| **Best for** | Debug console, GPS, BLE | Displays, flash, ADC | Sensors, EEPROM, RTC | Automotive, industrial |

## 31.7 Exercises

1. Connect two systems via UART (e.g., MCU to PC via USB-Serial adapter). Send and receive messages.
2. Use `i2cdetect` on a Linux system (Raspberry Pi) to find connected I2C devices.
3. Implement a ring buffer for UART receive and test it with interrupt-driven reception.
4. Explain why CAN uses differential signaling. What problem does it solve?

---

**Next**: [Chapter 32: Introduction to RTOS →](./32_Intro_To_RTOS.md)
