# Chapter 40: Embedded System Design

---

## 40.1 Design Methodology

```
1. Requirements Analysis
   └─→ What does the system need to do?
       What are the constraints (cost, power, size, timing)?
   
2. Architecture Design
   └─→ MCU vs MPU? Which peripherals? RTOS or bare-metal?
       Block diagram of hardware and software
   
3. Hardware Selection
   └─→ Choose MCU/SoC, sensors, actuators, power supply
       Create schematic and PCB layout

4. Software Architecture
   └─→ Task decomposition, IPC design, driver layers
       State machines for complex logic
   
5. Implementation
   └─→ Write firmware, device drivers, application logic
       Version control, coding standards
   
6. Testing & Verification
   └─→ Unit tests, integration tests, hardware-in-the-loop
       Static analysis, code review
   
7. Production & Maintenance
   └─→ Manufacturing test, OTA updates, monitoring
```

## 40.2 Software Architecture Patterns

### Layered Architecture

```
┌─────────────────────────────────┐
│         Application Layer       │  Business logic
├─────────────────────────────────┤
│         Service Layer           │  Protocols, state machines
├─────────────────────────────────┤
│      Hardware Abstraction (HAL) │  Portable API
├─────────────────────────────────┤
│     Board Support Package (BSP) │  MCU-specific code
├─────────────────────────────────┤
│          Hardware               │
└─────────────────────────────────┘
```

### State Machine Pattern

```c
typedef enum {
    STATE_IDLE,
    STATE_MEASURING,
    STATE_TRANSMITTING,
    STATE_SLEEPING,
    STATE_ERROR
} SystemState;

typedef enum {
    EVENT_TIMER_TICK,
    EVENT_MEASUREMENT_DONE,
    EVENT_TX_COMPLETE,
    EVENT_ERROR,
    EVENT_BUTTON_PRESS
} SystemEvent;

SystemState current_state = STATE_IDLE;

void state_machine(SystemEvent event) {
    switch (current_state) {
        case STATE_IDLE:
            if (event == EVENT_TIMER_TICK) {
                start_measurement();
                current_state = STATE_MEASURING;
            }
            break;
            
        case STATE_MEASURING:
            if (event == EVENT_MEASUREMENT_DONE) {
                start_transmission(last_measurement);
                current_state = STATE_TRANSMITTING;
            } else if (event == EVENT_ERROR) {
                log_error();
                current_state = STATE_ERROR;
            }
            break;
            
        case STATE_TRANSMITTING:
            if (event == EVENT_TX_COMPLETE) {
                enter_low_power();
                current_state = STATE_SLEEPING;
            }
            break;
            
        case STATE_SLEEPING:
            if (event == EVENT_TIMER_TICK) {
                wake_up();
                current_state = STATE_IDLE;
            }
            break;
            
        case STATE_ERROR:
            if (event == EVENT_BUTTON_PRESS) {
                reset_system();
                current_state = STATE_IDLE;
            }
            break;
    }
}
```

## 40.3 Power Management Strategies

```
Active Mode:     Full speed, everything running          50 mA
Sleep Mode:      CPU halted, peripherals running         5 mA
Deep Sleep:      Only RTC + wake interrupt active        10 µA
Shutdown:        Everything off, wake via reset pin      0.5 µA

Battery Life Calculation:
  Battery: 1000 mAh (coin cell CR2450)
  Duty cycle: Active 10ms every 60 seconds
  
  Average current = (50mA × 10ms + 10µA × 59990ms) / 60000ms
                  = (0.5 + 0.5999) / 60
                  ≈ 18.3 µA
  
  Battery life = 1000 mAh / 0.0183 mA = 54,645 hours ≈ 6.2 years!
```

## 40.4 Design Checklist

### Hardware
- [ ] MCU selected with sufficient resources (RAM, flash, peripherals)
- [ ] Power budget calculated (battery life meets requirements)
- [ ] ESD and EMC protection on external interfaces
- [ ] Watchdog timer available and configured
- [ ] Debug/programming interface (SWD/JTAG) accessible
- [ ] Decoupling capacitors on power pins

### Software
- [ ] RTOS task priorities assigned correctly
- [ ] Stack sizes verified (high-water mark monitoring)
- [ ] All shared resources protected (mutex/semaphore)
- [ ] Error handling for all peripheral operations
- [ ] Watchdog feed mechanism with task health monitoring
- [ ] OTA update mechanism designed
- [ ] Logging/diagnostics for field debugging
- [ ] Power mode transitions handled correctly

### Testing
- [ ] Unit tests for business logic
- [ ] Integration tests for hardware interactions
- [ ] Stress testing (full load, edge cases)
- [ ] Power consumption measured
- [ ] Temperature range testing
- [ ] Long-duration soak test (days/weeks)

## 40.5 Case Study: Weather Station

Design a battery-powered outdoor weather station that measures temperature, humidity, pressure, and wind speed, transmitting data every 15 minutes via LoRa.

```
Hardware:
  MCU: STM32L476 (low-power Cortex-M4)
  Sensors: BME280 (temp/humidity/pressure), anemometer (wind)
  Radio: SX1276 (LoRa)
  Power: 18650 Li-Ion + solar panel
  Enclosure: IP65 weatherproof

Software Architecture:
  RTOS: FreeRTOS
  Tasks:
    1. Sensor Task (Priority 3): Read sensors every 15 min
    2. Radio Task (Priority 2): Transmit when data ready
    3. Power Task (Priority 4): Manage sleep/wake cycles
    4. Watchdog Task (Priority 5): Monitor all tasks

  Power Strategy:
    Active: Read sensors + transmit → ~3 seconds
    Deep Sleep: 14 min 57 seconds
    Expected battery life: >1 year with 3000mAh + solar
```

## 40.6 Exercises

1. Design an embedded system for a smart door lock. Specify: MCU, sensors, communication protocol, power source, and software tasks.
2. Create a state machine diagram for a vending machine controller.
3. Calculate battery life for a BLE sensor that advertises every 1 second, with 3ms active time and 15mA active current.

---

**Next**: [Part VI: Coding Exercises → Chapter 41](../Part_VI_Exercises/41_Coding_Questions_Dos_And_Donts.md)
