# Chapter 35: RTOS Synchronization

---

## 35.1 Binary Semaphores

Used for signaling between tasks or between ISR and task:

```c
SemaphoreHandle_t xBinarySem = xSemaphoreCreateBinary();

// ISR signals the semaphore
void EXTI0_IRQHandler(void) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    xSemaphoreGiveFromISR(xBinarySem, &xHigherPriorityTaskWoken);
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);  // Context switch if needed
    clear_interrupt_flag();
}

// Task waits for the signal
void vButtonTask(void *pvParameters) {
    while (1) {
        // Block until ISR gives the semaphore
        if (xSemaphoreTake(xBinarySem, portMAX_DELAY) == pdTRUE) {
            printf("Button pressed!\n");
            debounce_delay();
        }
    }
}
```

## 35.2 Counting Semaphores

For managing multiple instances of a resource:

```c
// Pool of 3 DMA channels
SemaphoreHandle_t xDMASem = xSemaphoreCreateCounting(3, 3);

void vTask(void *pvParameters) {
    if (xSemaphoreTake(xDMASem, pdMS_TO_TICKS(1000)) == pdTRUE) {
        // Got a DMA channel — use it
        perform_dma_transfer();
        xSemaphoreGive(xDMASem);  // Release DMA channel
    } else {
        // Timeout — all DMA channels busy for 1 second
    }
}
```

## 35.3 Mutexes and Priority Inheritance

```c
SemaphoreHandle_t xMutex = xSemaphoreCreateMutex();

void vTask(void *pvParameters) {
    if (xSemaphoreTake(xMutex, pdMS_TO_TICKS(100)) == pdTRUE) {
        // Protected access to shared resource
        update_shared_display();
        xSemaphoreGive(xMutex);
    }
}
```

### Priority Inversion Problem

```
Without Priority Inheritance:
  Low-priority task (L) holds mutex
  High-priority task (H) needs mutex → BLOCKED
  Medium-priority task (M) runs → PREEMPTS L!
  
  H is waiting for L, but M (lower priority than H!) is running.
  H is effectively blocked by M → PRIORITY INVERSION!

With Priority Inheritance (FreeRTOS mutex):
  L holds mutex, H needs it → L temporarily boosted to H's priority
  M cannot preempt L (now at H's priority)
  L finishes quickly, gives mutex, drops back to original priority
  H runs immediately → PROBLEM SOLVED!
```

## 35.4 Event Groups

Wait for combinations of events:

```c
#include "event_groups.h"

EventGroupHandle_t xEvents = xEventGroupCreate();

#define SENSOR_READY  (1 << 0)   // Bit 0
#define NETWORK_READY (1 << 1)   // Bit 1
#define BUTTON_PRESS  (1 << 2)   // Bit 2

// Task 1: Set sensor event
xEventGroupSetBits(xEvents, SENSOR_READY);

// Task 2: Set network event
xEventGroupSetBits(xEvents, NETWORK_READY);

// Task 3: Wait for BOTH sensor AND network
EventBits_t bits = xEventGroupWaitBits(
    xEvents,
    SENSOR_READY | NETWORK_READY,  // Bits to wait for
    pdTRUE,                        // Clear bits on exit
    pdTRUE,                        // Wait for ALL bits (AND)
    portMAX_DELAY                  // Wait forever
);

if ((bits & (SENSOR_READY | NETWORK_READY)) == (SENSOR_READY | NETWORK_READY)) {
    printf("Both sensor and network are ready!\n");
}
```

## 35.5 When to Use What

| Mechanism | Use Case |
|-----------|----------|
| **Binary Semaphore** | ISR → Task signaling (event notification) |
| **Counting Semaphore** | Resource pool management (N identical resources) |
| **Mutex** | Protecting shared data (with priority inheritance) |
| **Queue** | Passing data between tasks (structured messages) |
| **Task Notification** | Fast, lightweight 1-to-1 signaling |
| **Event Group** | Synchronize on multiple conditions (AND/OR) |

## 35.6 Exercises

1. Implement priority inversion: create 3 tasks (L, M, H). Show that without mutex priority inheritance, H is delayed by M.
2. Use an event group to synchronize initialization: 3 tasks each set a "ready" bit, a 4th task waits for ALL to be ready.
3. Implement a thread-safe ring buffer using mutexes and semaphores.

---

**Next**: [Chapter 36: RTOS Memory Management →](./36_RTOS_Memory_Management.md)
