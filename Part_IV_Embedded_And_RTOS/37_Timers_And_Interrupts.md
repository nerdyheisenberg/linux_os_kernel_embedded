# Chapter 37: Timers and Interrupts in RTOS

---

## 37.1 Software Timers

FreeRTOS software timers execute a callback function at scheduled intervals:

```c
#include "timers.h"

TimerHandle_t xTimer;

void vTimerCallback(TimerHandle_t xTimer) {
    uint32_t id = (uint32_t)pvTimerGetTimerID(xTimer);
    printf("Timer %u fired! Tick: %lu\n", id, xTaskGetTickCount());
}

void setup_timers(void) {
    // Create one-shot timer (5 seconds)
    xTimer = xTimerCreate("OneShot", pdMS_TO_TICKS(5000),
                          pdFALSE,    // One-shot (pdTRUE for auto-reload)
                          (void *)1,  // Timer ID
                          vTimerCallback);
    xTimerStart(xTimer, 0);

    // Create periodic timer (1 second)
    TimerHandle_t xPeriodic = xTimerCreate("Periodic", pdMS_TO_TICKS(1000),
                                            pdTRUE,     // Auto-reload
                                            (void *)2,
                                            vTimerCallback);
    xTimerStart(xPeriodic, 0);
}
```

## 37.2 Interrupt Best Practices in RTOS

```
ISR (Interrupt Service Routine)
│
├── DO:
│   ✅ Keep it SHORT (< 10µs ideal)
│   ✅ Clear the interrupt flag
│   ✅ Use FromISR API variants
│   ✅ Signal a task to do heavy work
│   ✅ Use portYIELD_FROM_ISR if needed
│
└── DON'T:
    ❌ Call non-ISR API functions (xSemaphoreTake instead of TakeFromISR)
    ❌ Do heavy processing (no printf, no complex math)
    ❌ Block or sleep (no vTaskDelay!)
    ❌ Allocate memory (no pvPortMalloc)
```

### Deferred Interrupt Processing Pattern

```c
SemaphoreHandle_t xISRSemaphore;

// ISR — minimal work
void UART_IRQHandler(void) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    // Read data register to clear interrupt
    uint8_t byte = UART_DR;
    ring_buffer_put(&rx_buffer, byte);

    // Signal the processing task
    xSemaphoreGiveFromISR(xISRSemaphore, &xHigherPriorityTaskWoken);

    // If signaled task has higher priority, switch immediately
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}

// Processing task — does the heavy lifting
void vUARTProcessTask(void *pvParameters) {
    while (1) {
        xSemaphoreTake(xISRSemaphore, portMAX_DELAY);
        
        // Process all available bytes
        uint8_t byte;
        while (ring_buffer_get(&rx_buffer, &byte)) {
            parse_protocol(byte);  // Complex work is OK here!
        }
    }
}
```

## 37.3 Interrupt Priority Configuration (ARM Cortex-M)

```c
// ARM Cortex-M: Lower number = Higher priority
// FreeRTOS splits interrupt priorities:

// configMAX_SYSCALL_INTERRUPT_PRIORITY = 5
// Interrupts with priority 0-4: CANNOT use FreeRTOS API (too high priority)
// Interrupts with priority 5-15: CAN use FreeRTOS FromISR functions

// CORRECT:
NVIC_SetPriority(UART_IRQn, 6);     // Priority 6 > 5, can use FreeRTOS API ✅

// DANGEROUS:
NVIC_SetPriority(UART_IRQn, 3);     // Priority 3 < 5, CANNOT use FreeRTOS API ❌
// Using FreeRTOS API here will corrupt kernel state!
```

## 37.4 Watchdog Timers

Hardware timer that resets the system if not periodically "fed":

```c
// Feed the watchdog in the idle hook or a dedicated task
void vWatchdogTask(void *pvParameters) {
    while (1) {
        // Only feed if ALL critical tasks have checked in
        if (sensor_task_alive && comms_task_alive && control_task_alive) {
            IWDG_Refresh();
            sensor_task_alive = false;
            comms_task_alive = false;
            control_task_alive = false;
        }
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

// Each critical task sets its flag periodically
void vSensorTask(void *pvParameters) {
    while (1) {
        read_sensors();
        sensor_task_alive = true;   // "I'm still working!"
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}
```

## 37.5 Low-Power Modes

```c
// Tickless idle — stop tick timer during idle to save power
#define configUSE_TICKLESS_IDLE 1

// The idle hook can put MCU into deep sleep
void vApplicationIdleHook(void) {
    // Enter sleep mode — CPU wakes on next interrupt
    __WFI();  // Wait For Interrupt (ARM instruction)
}

// FreeRTOS will calculate the expected idle time and
// stop the tick timer for that duration (tickless idle).
// This can reduce power consumption from mA to µA!
```

## 37.6 Exercises

1. Create a software timer that blinks an LED at different rates. Change the rate at runtime.
2. Implement the deferred interrupt processing pattern for a UART receiver.
3. Implement a multi-task watchdog that monitors 3 tasks and resets if any fails to check in within 2 seconds.

---

**Next**: [Chapter 38: Embedded Linux →](./38_Embedded_Linux.md)
