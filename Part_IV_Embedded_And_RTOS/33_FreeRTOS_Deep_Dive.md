# Chapter 33: FreeRTOS Deep Dive

---

## 33.1 Why FreeRTOS?

FreeRTOS is the most widely used RTOS in the world:
- **MIT Licensed** (free for commercial use)
- **Tiny footprint** (~5-10 KB ROM, ~1 KB RAM per task)
- **30+ architectures** supported (ARM Cortex-M, RISC-V, x86, etc.)
- **AWS Integration** (FreeRTOS IoT libraries)
- **Well documented** and huge community

## 33.2 Setting Up FreeRTOS

```c
// Minimal FreeRTOS configuration (FreeRTOSConfig.h)
#define configUSE_PREEMPTION            1     // Enable preemptive scheduling
#define configCPU_CLOCK_HZ              168000000  // 168 MHz (STM32F4)
#define configTICK_RATE_HZ              1000  // 1ms tick
#define configMAX_PRIORITIES            5     // Priority levels 0-4
#define configMINIMAL_STACK_SIZE        128   // Words (512 bytes on 32-bit)
#define configTOTAL_HEAP_SIZE           (32 * 1024)  // 32 KB heap for RTOS
#define configMAX_TASK_NAME_LEN         16
#define configUSE_MUTEXES               1
#define configUSE_COUNTING_SEMAPHORES   1
#define configUSE_TIMERS                1
#define configUSE_QUEUE_SETS            0
#define configUSE_IDLE_HOOK             0
#define configUSE_TICK_HOOK             0
#define configCHECK_FOR_STACK_OVERFLOW  2     // Enable stack overflow detection!
```

## 33.3 Creating Tasks

```c
#include "FreeRTOS.h"
#include "task.h"

// Task function prototype — must never return!
void vLEDTask(void *pvParameters) {
    while (1) {
        toggle_led();
        vTaskDelay(pdMS_TO_TICKS(500));  // Delay 500ms (yields CPU!)
    }
    // Should never reach here. If it does:
    vTaskDelete(NULL);  // Delete self
}

void vSensorTask(void *pvParameters) {
    TickType_t xLastWakeTime = xTaskGetTickCount();
    while (1) {
        float temp = read_temperature();
        send_to_queue(temp);
        
        // Precise periodic execution (compensates for task execution time)
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(100));  // Every 100ms exactly
    }
}

int main(void) {
    // Initialize hardware
    hardware_init();
    
    // Create tasks
    // xTaskCreate(function, name, stack_size, parameters, priority, handle)
    xTaskCreate(vLEDTask,    "LED",    256, NULL, 1, NULL);
    xTaskCreate(vSensorTask, "Sensor", 512, NULL, 2, NULL);  // Higher priority!
    
    // Start the scheduler — this never returns!
    vTaskStartScheduler();
    
    // Should never reach here
    while (1);
}
```

### vTaskDelay vs vTaskDelayUntil

```
vTaskDelay(100):        vTaskDelayUntil(100):
  Task runs (variable)    Task runs (variable)
  |--5ms--|               |--5ms--|
  Then delays 100ms       Delays until 100ms from LAST wake
  |-------100ms-------|   |----95ms----|
  Total: 105ms            Total: 100ms (precise!)
  Next: ~105ms apart      Next: exactly 100ms apart
```

## 33.4 Priority and Scheduling

```
Priority 4: ██████████ (highest — runs whenever ready)
Priority 3: ████████   
Priority 2: ██████
Priority 1: ████
Priority 0: ██         (lowest — idle task runs at priority 0)

Rule: Highest priority READY task ALWAYS runs.
If two tasks have the same priority: Round Robin (time-sliced).
```

```c
// Change priority at runtime
vTaskPrioritySet(xTaskHandle, newPriority);

// Get priority
UBaseType_t prio = uxTaskPriorityGet(xTaskHandle);

// Suspend / resume
vTaskSuspend(xTaskHandle);
vTaskResume(xTaskHandle);

// Get task info
TaskStatus_t status;
vTaskGetInfo(xTaskHandle, &status, pdTRUE, eInvalid);
printf("Task: %s, Priority: %d, Stack Remaining: %d\n",
       status.pcTaskName, status.uxCurrentPriority, status.usStackHighWaterMark);
```

## 33.5 Queues (Inter-Task Communication)

```c
#include "queue.h"

// Create queue: 10 items, each sizeof(float)
QueueHandle_t xTempQueue = xQueueCreate(10, sizeof(float));

// Producer task
void vSensorTask(void *pvParameters) {
    while (1) {
        float temp = read_sensor();
        // Send to queue (block up to 100ms if queue is full)
        if (xQueueSend(xTempQueue, &temp, pdMS_TO_TICKS(100)) != pdTRUE) {
            // Queue full! Handle error
        }
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

// Consumer task
void vDisplayTask(void *pvParameters) {
    float received_temp;
    while (1) {
        // Receive from queue (block indefinitely until data available)
        if (xQueueReceive(xTempQueue, &received_temp, portMAX_DELAY) == pdTRUE) {
            printf("Temperature: %.1f°C\n", received_temp);
            update_display(received_temp);
        }
    }
}
```

## 33.6 Complete Example: Multi-Task Sensor System

```c
#include "FreeRTOS.h"
#include "task.h"
#include "queue.h"
#include "semphr.h"

// Shared resources
QueueHandle_t xSensorQueue;
SemaphoreHandle_t xUARTMutex;

typedef struct {
    float temperature;
    float humidity;
    uint32_t timestamp;
} SensorData_t;

// Task 1: Read sensors every 100ms
void vSensorTask(void *pvParameters) {
    TickType_t xLastWakeTime = xTaskGetTickCount();
    SensorData_t data;
    
    while (1) {
        data.temperature = read_temp_sensor();
        data.humidity = read_humidity_sensor();
        data.timestamp = xTaskGetTickCount();
        
        xQueueSend(xSensorQueue, &data, 0);  // Don't block
        
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(100));
    }
}

// Task 2: Process and log data
void vLoggerTask(void *pvParameters) {
    SensorData_t data;
    
    while (1) {
        if (xQueueReceive(xSensorQueue, &data, portMAX_DELAY) == pdTRUE) {
            // Use mutex to safely access shared UART
            if (xSemaphoreTake(xUARTMutex, pdMS_TO_TICKS(100)) == pdTRUE) {
                printf("[%lu] Temp=%.1f°C Hum=%.1f%%\n",
                       data.timestamp, data.temperature, data.humidity);
                xSemaphoreGive(xUARTMutex);
            }
            
            // Check thresholds
            if (data.temperature > 40.0) {
                activate_alarm();
            }
        }
    }
}

// Task 3: Status LED heartbeat
void vHeartbeatTask(void *pvParameters) {
    while (1) {
        toggle_status_led();
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}

int main(void) {
    hardware_init();
    
    xSensorQueue = xQueueCreate(20, sizeof(SensorData_t));
    xUARTMutex = xSemaphoreCreateMutex();
    
    xTaskCreate(vSensorTask,    "Sensor",    512, NULL, 3, NULL);
    xTaskCreate(vLoggerTask,    "Logger",    512, NULL, 2, NULL);
    xTaskCreate(vHeartbeatTask, "Heartbeat", 256, NULL, 1, NULL);
    
    vTaskStartScheduler();
    while (1);
}
```

## 33.7 Exercises

1. Create a FreeRTOS project with 3 tasks at different priorities. Observe preemption behavior.
2. Implement a producer-consumer pattern using queues: one task generates random numbers, another consumes and averages them.
3. Add stack overflow detection (`configCHECK_FOR_STACK_OVERFLOW`) and trigger it intentionally to see what happens.

---

**Next**: [Chapter 34: RTOS Task Management →](./34_RTOS_Task_Management.md)
