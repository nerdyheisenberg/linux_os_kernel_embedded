# Chapter 36: RTOS Memory Management

---

## 36.1 The Challenge

Embedded systems have very limited RAM. Dynamic memory allocation (heap) is risky:
- **Fragmentation** can make memory unusable over time
- **Allocation failure** at runtime is catastrophic
- **Non-deterministic** allocation time breaks real-time guarantees

## 36.2 FreeRTOS Heap Implementations

FreeRTOS provides 5 different heap implementations:

| Heap | Allocation | Free | Fragmentation | Best For |
|------|-----------|------|---------------|----------|
| **heap_1** | ✅ | ❌ | None | Simple, never-free systems |
| **heap_2** | ✅ | ✅ | Yes (no coalescing) | Fixed-size allocations |
| **heap_3** | ✅ | ✅ | Standard malloc | Wraps standard malloc/free |
| **heap_4** | ✅ | ✅ | Minimal (coalesces) | General purpose (recommended) |
| **heap_5** | ✅ | ✅ | Minimal | Multiple non-contiguous RAM regions |

```c
// Configure heap in FreeRTOSConfig.h
#define configTOTAL_HEAP_SIZE   (32 * 1024)  // 32 KB for FreeRTOS objects

// FreeRTOS provides:
void *pvPortMalloc(size_t xSize);
void vPortFree(void *pv);

// Monitor heap usage
size_t xFreeHeapSize = xPortGetFreeHeapSize();
size_t xMinEverFreeHeapSize = xPortGetMinimumEverFreeHeapSize();
printf("Heap: %u free, %u min ever free\n", xFreeHeapSize, xMinEverFreeHeapSize);
```

## 36.3 Static Allocation (Recommended for Safety-Critical)

Avoid heap entirely — allocate everything at compile time:

```c
#define configSUPPORT_STATIC_ALLOCATION 1

// Provide memory for idle task
static StaticTask_t xIdleTaskTCB;
static StackType_t  xIdleTaskStack[configMINIMAL_STACK_SIZE];
void vApplicationGetIdleTaskMemory(StaticTask_t **ppxIdleTaskTCBBuffer,
                                    StackType_t **ppxIdleTaskStackBuffer,
                                    uint32_t *pulIdleTaskStackSize) {
    *ppxIdleTaskTCBBuffer = &xIdleTaskTCB;
    *ppxIdleTaskStackBuffer = xIdleTaskStack;
    *pulIdleTaskStackSize = configMINIMAL_STACK_SIZE;
}

// Static task creation
static StaticTask_t xTaskBuffer;
static StackType_t xTaskStack[512];
xTaskCreateStatic(vMyTask, "Task", 512, NULL, 2, xTaskStack, &xTaskBuffer);

// Static queue
static StaticQueue_t xQueueBuffer;
static uint8_t ucQueueStorage[10 * sizeof(SensorData_t)];
xQueueCreateStatic(10, sizeof(SensorData_t), ucQueueStorage, &xQueueBuffer);

// Static semaphore
static StaticSemaphore_t xSemBuffer;
xSemaphoreCreateBinaryStatic(&xSemBuffer);
```

## 36.4 Memory Pool Pattern

Pre-allocate a pool of fixed-size blocks:

```c
#define POOL_SIZE 20
#define BLOCK_SIZE sizeof(SensorData_t)

static SensorData_t memory_pool[POOL_SIZE];
static QueueHandle_t xFreeBlocks;  // Queue of free block pointers

void pool_init(void) {
    xFreeBlocks = xQueueCreate(POOL_SIZE, sizeof(SensorData_t *));
    for (int i = 0; i < POOL_SIZE; i++) {
        SensorData_t *ptr = &memory_pool[i];
        xQueueSend(xFreeBlocks, &ptr, 0);
    }
}

SensorData_t *pool_alloc(void) {
    SensorData_t *ptr;
    if (xQueueReceive(xFreeBlocks, &ptr, 0) == pdTRUE)
        return ptr;
    return NULL;  // Pool exhausted
}

void pool_free(SensorData_t *ptr) {
    xQueueSend(xFreeBlocks, &ptr, 0);
}
```

## 36.5 Exercises

1. Monitor FreeRTOS heap usage over time. Create and delete tasks repeatedly and observe fragmentation.
2. Convert a dynamically-allocated FreeRTOS project to fully static allocation.
3. Implement a memory pool allocator and benchmark it against `pvPortMalloc`.

---

**Next**: [Chapter 37: Timers and Interrupts in RTOS →](./37_Timers_And_Interrupts.md)
