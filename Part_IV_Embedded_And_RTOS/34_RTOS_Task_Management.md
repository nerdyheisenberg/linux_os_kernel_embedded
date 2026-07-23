# Chapter 34: RTOS Task Management

---

## 34.1 Task Properties

Every RTOS task has:
- **Function**: The code the task executes (infinite loop)
- **Stack**: Private stack for local variables and function calls
- **Priority**: Determines scheduling order
- **State**: Running, Ready, Blocked, or Suspended
- **TCB** (Task Control Block): Kernel metadata (saved registers, stack pointer, etc.)

## 34.2 Task Creation Patterns

### Static vs Dynamic Allocation

```c
// Dynamic (FreeRTOS allocates memory from heap)
TaskHandle_t xHandle;
xTaskCreate(vMyTask, "Task", 512, NULL, 2, &xHandle);

// Static (you provide the memory — no heap needed!)
StaticTask_t xTaskBuffer;
StackType_t xStack[512];
TaskHandle_t xHandle = xTaskCreateStatic(
    vMyTask, "Task", 512, NULL, 2, xStack, &xTaskBuffer
);
```

### Task Parameters

```c
void vTask(void *pvParameters) {
    int id = *(int *)pvParameters;
    printf("I am task %d\n", id);
    while (1) {
        // Work...
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

// Create multiple instances of same task with different IDs
static int task_ids[3] = {1, 2, 3};
for (int i = 0; i < 3; i++) {
    xTaskCreate(vTask, "Worker", 256, &task_ids[i], 2, NULL);
}
```

## 34.3 Stack Sizing

Getting the stack size right is **critical** in RTOS:

```c
// Stack overflow detection
#define configCHECK_FOR_STACK_OVERFLOW  2

// Called by FreeRTOS when stack overflow is detected
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName) {
    printf("STACK OVERFLOW in task: %s\n", pcTaskName);
    while (1);  // Halt — this is a fatal error!
}

// Monitor stack usage at runtime
UBaseType_t uxHighWaterMark = uxTaskGetStackHighWaterMark(xHandle);
// Returns the MINIMUM number of free stack words ever
// If this is close to 0, increase stack size!
```

### Stack Size Guidelines

| Task Type | Typical Stack Size (words) |
|-----------|---------------------------|
| Simple LED toggle | 128 (512 bytes) |
| Sensor reading | 256 (1 KB) |
| String processing / printf | 512 (2 KB) |
| Network / protocol handling | 1024 (4 KB) |
| Tasks using floating-point | +32 words (for FPU context) |

## 34.4 Task Notifications (Lightweight IPC)

Faster and lighter than semaphores/queues for simple signaling:

```c
// Task notification as binary semaphore
// Notifier (ISR or another task):
xTaskNotifyGive(xReceiverTask);

// Receiver:
ulTaskNotifyTake(pdTRUE, portMAX_DELAY);  // Block until notified

// Task notification with value
xTaskNotify(xReceiverTask, 0x01, eSetBits);  // Set bit 0

// Receiver checks bits
uint32_t value;
xTaskNotifyWait(0, 0xFFFFFFFF, &value, portMAX_DELAY);
if (value & 0x01) { /* Bit 0 was set */ }
```

## 34.5 Idle Task and Hooks

```c
// Idle hook — runs when no other task is ready
#define configUSE_IDLE_HOOK 1

void vApplicationIdleHook(void) {
    // Good place for:
    // - Enter low-power sleep mode
    // - Background housekeeping
    // - Feeding watchdog timer
    __WFI();  // ARM Wait For Interrupt (CPU sleeps until next interrupt)
}

// Tick hook — runs every RTOS tick
#define configUSE_TICK_HOOK 1

void vApplicationTickHook(void) {
    // Runs in ISR context — must be very fast!
    // Good for: timing, watchdog, sampling
}
```

## 34.6 Exercises

1. Create 5 tasks with priorities 1-5. Add `printf` in each to observe the execution order.
2. Implement a task that monitors stack usage of all other tasks and prints warnings if any task is using >80% of its stack.
3. Use task notifications to wake up a task from an ISR (e.g., button press ISR → task that processes the event).

---

**Next**: [Chapter 35: RTOS Synchronization →](./35_RTOS_Synchronization.md)
