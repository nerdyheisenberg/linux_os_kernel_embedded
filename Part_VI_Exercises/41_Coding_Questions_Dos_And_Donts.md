# Chapter 41: Coding Questions — Do's and Don'ts

> *"The best code is no code at all. The second best is code that's obviously correct."*

This chapter contains **30 practical coding challenges** organized by topic, each with the ✅ right way and ❌ wrong way.

---

## OS & Process Management

### Q1: Fork and File Descriptors

❌ **Don't** forget that `fork()` duplicates file descriptors:
```c
// WRONG — both parent and child write to same fd, data interleaves!
int fd = open("log.txt", O_WRONLY | O_CREAT, 0644);
if (fork() == 0) {
    write(fd, "child\n", 6);   // Races with parent!
    close(fd);
    _exit(0);
}
write(fd, "parent\n", 7);     // Interleaved with child!
```

✅ **Do** coordinate access or use separate files:
```c
int fd = open("log.txt", O_WRONLY | O_CREAT | O_APPEND, 0644);
// O_APPEND makes each write() atomic (kernel locks inode)
if (fork() == 0) {
    write(fd, "child\n", 6);   // Safe with O_APPEND
    close(fd);
    _exit(0);
}
wait(NULL);
write(fd, "parent\n", 7);
close(fd);
```

### Q2: Zombie Prevention

❌ **Don't** ignore child exit status:
```c
while (1) {
    if (fork() == 0) { do_work(); _exit(0); }
    // Never calls wait() — zombies accumulate!
}
```

✅ **Do** reap children properly:
```c
signal(SIGCHLD, SIG_IGN);  // Auto-reap children
// OR
struct sigaction sa = { .sa_handler = sigchld_handler, .sa_flags = SA_NOCLDWAIT };
sigaction(SIGCHLD, &sa, NULL);
```

### Q3: exec() Error Handling

❌ **Don't** forget exec can fail:
```c
if (fork() == 0) {
    execlp("nonexistent_program", "prog", NULL);
    // If exec fails, child continues running parent's code!
}
```

✅ **Do** handle exec failure:
```c
if (fork() == 0) {
    execlp("nonexistent_program", "prog", NULL);
    perror("exec failed");
    _exit(127);  // Use _exit(), not exit()! (don't flush parent's buffers)
}
```

---

## Synchronization

### Q4: Lock Ordering

❌ **Don't** acquire locks in different orders:
```c
// Thread 1:                     Thread 2:
mutex_lock(&lock_A);             mutex_lock(&lock_B);
mutex_lock(&lock_B); // DEADLOCK mutex_lock(&lock_A); // DEADLOCK
```

✅ **Do** always acquire in the same order:
```c
// Both threads — always A before B:
mutex_lock(&lock_A);
mutex_lock(&lock_B);
// ... work ...
mutex_unlock(&lock_B);
mutex_unlock(&lock_A);
```

### Q5: Condition Variable Usage

❌ **Don't** use `if` with condition variables:
```c
pthread_mutex_lock(&mutex);
if (!data_ready)                    // WRONG — spurious wakeup!
    pthread_cond_wait(&cond, &mutex);
process(data);
pthread_mutex_unlock(&mutex);
```

✅ **Do** use `while` loop:
```c
pthread_mutex_lock(&mutex);
while (!data_ready)                 // Re-check after wakeup
    pthread_cond_wait(&cond, &mutex);
process(data);
pthread_mutex_unlock(&mutex);
```

### Q6: Double-Checked Locking (Singleton)

❌ **Don't** use broken double-checked locking:
```c
if (instance == NULL) {
    lock();
    if (instance == NULL) {
        instance = malloc(sizeof(*instance));
        init(instance);  // May be reordered — another thread sees uninitialized instance!
    }
    unlock();
}
```

✅ **Do** use `pthread_once` or atomic operations:
```c
static pthread_once_t once = PTHREAD_ONCE_INIT;
static struct instance *inst;
void init_instance(void) { inst = create_and_init(); }
void *get_instance(void) {
    pthread_once(&once, init_instance);
    return inst;
}
```

---

## Memory Management

### Q7: Buffer Overflow

❌ **Don't** use unbounded copies:
```c
char buf[64];
strcpy(buf, user_input);           // Buffer overflow if input > 63 chars!
sprintf(buf, "Hello, %s!", name);  // No size limit!
gets(buf);                         // NEVER use gets()! Removed in C11.
```

✅ **Do** use bounded alternatives:
```c
char buf[64];
strncpy(buf, user_input, sizeof(buf) - 1);
buf[sizeof(buf) - 1] = '\0';      // strncpy doesn't guarantee null termination!

snprintf(buf, sizeof(buf), "Hello, %s!", name);  // Safe!
fgets(buf, sizeof(buf), stdin);    // Safe replacement for gets()
```

### Q8: Use-After-Free

❌ **Don't** use memory after freeing:
```c
char *ptr = malloc(100);
free(ptr);
strcpy(ptr, "oops");              // UNDEFINED BEHAVIOR — use after free!
```

✅ **Do** nullify pointers after free:
```c
char *ptr = malloc(100);
free(ptr);
ptr = NULL;                        // Now any accidental use will segfault (catchable)
```

### Q9: Memory Leak

❌ **Don't** forget to free in error paths:
```c
void process(void) {
    char *buf = malloc(1024);
    char *data = malloc(2048);
    if (do_something(buf) < 0)
        return;                    // LEAK! buf and data not freed!
    free(data);
    free(buf);
}
```

✅ **Do** use goto cleanup pattern:
```c
void process(void) {
    char *buf = NULL, *data = NULL;
    buf = malloc(1024);
    if (!buf) goto cleanup;
    data = malloc(2048);
    if (!data) goto cleanup;
    if (do_something(buf) < 0) goto cleanup;
    // ... success path ...
cleanup:
    free(data);   // free(NULL) is safe (no-op)
    free(buf);
}
```

### Q10: Integer Overflow in malloc

❌ **Don't** compute allocation size without overflow check:
```c
size_t count = get_user_input();   // Could be huge!
struct item *arr = malloc(count * sizeof(struct item));  // Overflow → tiny allocation!
```

✅ **Do** check for overflow:
```c
size_t count = get_user_input();
if (count > SIZE_MAX / sizeof(struct item)) {
    return -ENOMEM;
}
struct item *arr = calloc(count, sizeof(struct item));  // calloc checks internally!
```

---

## Kernel Programming

### Q11: copy_from_user

❌ **Don't** directly access user-space pointers:
```c
static ssize_t dev_write(struct file *f, const char __user *buf, size_t len, loff_t *off) {
    memcpy(kernel_buf, buf, len);  // WRONG! Bypasses SMAP, may crash!
}
```

✅ **Do** use safe copy functions:
```c
static ssize_t dev_write(struct file *f, const char __user *buf, size_t len, loff_t *off) {
    if (len > BUF_SIZE) len = BUF_SIZE;
    if (copy_from_user(kernel_buf, buf, len))
        return -EFAULT;
    return len;
}
```

### Q12: Sleeping in Atomic Context

❌ **Don't** sleep while holding a spinlock or in interrupt context:
```c
spin_lock(&my_lock);
kmalloc(size, GFP_KERNEL);        // GFP_KERNEL can sleep → BUG!
copy_from_user(kbuf, ubuf, len);  // Can sleep → BUG!
msleep(100);                       // Explicitly sleeping → BUG!
spin_unlock(&my_lock);
```

✅ **Do** use appropriate allocation flags:
```c
spin_lock(&my_lock);
kmalloc(size, GFP_ATOMIC);        // GFP_ATOMIC never sleeps ✅
// Do NOT call copy_from_user here — do it before acquiring spinlock
spin_unlock(&my_lock);
```

### Q13: Module Cleanup

❌ **Don't** forget to clean up in reverse order:
```c
static int __init my_init(void) {
    alloc_chrdev_region(&dev, 0, 1, "mydev");
    cdev_add(&my_cdev, dev, 1);
    class_create("mydev");
    device_create(...);
    return 0;
}
// If cdev_add fails, chrdev_region is leaked!
```

✅ **Do** handle partial initialization failures:
```c
static int __init my_init(void) {
    int ret;
    ret = alloc_chrdev_region(&dev, 0, 1, "mydev");
    if (ret < 0) return ret;
    
    ret = cdev_add(&my_cdev, dev, 1);
    if (ret < 0) goto fail_cdev;
    
    my_class = class_create("mydev");
    if (IS_ERR(my_class)) { ret = PTR_ERR(my_class); goto fail_class; }
    
    return 0;

fail_class:
    cdev_del(&my_cdev);
fail_cdev:
    unregister_chrdev_region(dev, 1);
    return ret;
}
```

---

## Embedded / RTOS

### Q14: Volatile Keyword

❌ **Don't** forget volatile for hardware registers and ISR-shared variables:
```c
int flag = 0;  // Compiler may optimize away the read!
void ISR(void) { flag = 1; }
void main_loop(void) {
    while (!flag);  // Compiler sees flag never changes in this function
                    // → optimizes to: while(1); → INFINITE LOOP!
}
```

✅ **Do** use volatile:
```c
volatile int flag = 0;  // Compiler MUST re-read from memory every time
void ISR(void) { flag = 1; }
void main_loop(void) {
    while (!flag);  // Works correctly — compiler re-reads flag each iteration
}
```

### Q15: Stack Overflow in RTOS

❌ **Don't** use large local arrays in RTOS tasks:
```c
void vMyTask(void *params) {
    char buffer[4096];  // 4KB on stack! Task stack might only be 1KB!
    // Stack overflow → memory corruption → random crash
    while (1) { /* ... */ }
}
```

✅ **Do** use static or heap allocation for large buffers:
```c
void vMyTask(void *params) {
    static char buffer[4096];       // Static — not on stack
    // OR
    char *buffer = pvPortMalloc(4096);  // Heap
    if (!buffer) { vTaskDelete(NULL); return; }
    
    while (1) { /* ... */ }
}
```

### Q16: RTOS API from ISR

❌ **Don't** use regular RTOS API in ISR:
```c
void UART_IRQHandler(void) {
    xSemaphoreGive(sem);           // WRONG — not FromISR variant!
    xQueueSend(queue, &data, 100); // WRONG — cannot block in ISR!
}
```

✅ **Do** use FromISR variants:
```c
void UART_IRQHandler(void) {
    BaseType_t woken = pdFALSE;
    xSemaphoreGiveFromISR(sem, &woken);          // ✅ ISR-safe
    xQueueSendFromISR(queue, &data, &woken);     // ✅ Non-blocking
    portYIELD_FROM_ISR(woken);                    // Context switch if needed
}
```

### Q17: Busy-Wait vs RTOS Delay

❌ **Don't** busy-wait in an RTOS task:
```c
void vMyTask(void *params) {
    while (1) {
        do_work();
        for (int i = 0; i < 1000000; i++);  // Wastes CPU! Other tasks can't run!
    }
}
```

✅ **Do** yield the CPU:
```c
void vMyTask(void *params) {
    while (1) {
        do_work();
        vTaskDelay(pdMS_TO_TICKS(100));  // CPU free for other tasks!
    }
}
```

### Q18: Unprotected Shared Data

❌ **Don't** access shared data without protection:
```c
float temperature;  // Shared between ISR and task

void ADC_IRQHandler(void) { temperature = read_adc() * 0.01; }
void vDisplayTask(void *p) {
    while (1) {
        printf("Temp: %.2f\n", temperature);  // May read partial update!
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}
```

✅ **Do** use atomic access or critical sections:
```c
volatile float temperature;

void ADC_IRQHandler(void) {
    float temp = read_adc() * 0.01;
    taskENTER_CRITICAL_FROM_ISR();
    temperature = temp;
    taskEXIT_CRITICAL_FROM_ISR();
}

void vDisplayTask(void *p) {
    while (1) {
        taskENTER_CRITICAL();
        float local_temp = temperature;
        taskEXIT_CRITICAL();
        printf("Temp: %.2f\n", local_temp);
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}
```

---

## Serial Communication

### Q19: UART Buffer Overflow

❌ **Don't** ignore incoming data during processing:
```c
// Polling approach — misses bytes while processing!
uint8_t byte = UART_Receive();
process(byte);  // If this takes too long, next byte is lost!
```

✅ **Do** use interrupts + ring buffer:
```c
// ISR fills ring buffer (never misses bytes)
void UART_IRQHandler(void) {
    uint8_t byte = UART->DR;
    ring_buffer_put(&rx_buf, byte);
}

// Task processes at its own pace
void vProcessTask(void *p) {
    uint8_t byte;
    while (1) {
        while (ring_buffer_get(&rx_buf, &byte))
            parse_protocol(byte);
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}
```

### Q20: I2C Without Timeout

❌ **Don't** block forever on I2C:
```c
while (!(I2C->SR1 & I2C_SR1_RXNE));  // Hangs forever if device disconnected!
```

✅ **Do** implement timeout:
```c
uint32_t start = HAL_GetTick();
while (!(I2C->SR1 & I2C_SR1_RXNE)) {
    if (HAL_GetTick() - start > 100) {  // 100ms timeout
        i2c_reset();
        return -ETIMEDOUT;
    }
}
```

---

## Linux Systems

### Q21: Signal Handler Safety

❌ **Don't** call non-async-signal-safe functions in signal handlers:
```c
void handler(int sig) {
    printf("Signal %d received!\n", sig);  // printf is NOT async-signal-safe!
    malloc(100);                            // malloc is NOT async-signal-safe!
}
```

✅ **Do** only set flags in handlers:
```c
volatile sig_atomic_t got_signal = 0;
void handler(int sig) { got_signal = 1; }  // Only safe operations!

int main() {
    signal(SIGINT, handler);
    while (!got_signal) pause();
    printf("Signal received, cleaning up...\n");  // Safe here (main context)
}
```

### Q22: TOCTOU (Time-of-Check-Time-of-Use)

❌ **Don't** check then use with gap:
```c
if (access("/tmp/file", W_OK) == 0) {   // CHECK
    // Attacker replaces /tmp/file with symlink to /etc/passwd!
    fd = open("/tmp/file", O_WRONLY);     // USE — may open wrong file!
    write(fd, data, len);
}
```

✅ **Do** use atomic operations:
```c
// Open directly, check permission in the open call
fd = open("/tmp/file", O_WRONLY | O_NOFOLLOW);  // Don't follow symlinks
if (fd >= 0) {
    struct stat st;
    fstat(fd, &st);                        // Check the OPENED file
    if (st.st_uid != getuid()) { close(fd); return; }  // Verify ownership
    write(fd, data, len);
}
```

---

## General Best Practices

### Q23: Error Return Checking

❌ **Don't** ignore return values:
```c
malloc(size);   // What if it returns NULL?
open(path, flags);  // What if it returns -1?
read(fd, buf, n);   // What if it reads fewer bytes?
pthread_mutex_lock(&m);  // What if it fails?
```

✅ **Do** check every return value:
```c
void *ptr = malloc(size);
if (!ptr) { perror("malloc"); return -ENOMEM; }

int fd = open(path, flags);
if (fd < 0) { perror("open"); return -errno; }

ssize_t total = 0;
while (total < n) {
    ssize_t r = read(fd, buf + total, n - total);
    if (r < 0) { if (errno == EINTR) continue; perror("read"); break; }
    if (r == 0) break;  // EOF
    total += r;
}
```

### Q24: Magic Numbers

❌ **Don't** use magic numbers:
```c
if (status == 3) { set_mode(2); timeout = 5000; buf = malloc(1024); }
```

✅ **Do** use named constants:
```c
#define STATUS_ERROR    3
#define MODE_RECOVERY   2
#define TIMEOUT_MS      5000
#define BUFFER_SIZE     1024

if (status == STATUS_ERROR) {
    set_mode(MODE_RECOVERY);
    timeout = TIMEOUT_MS;
    buf = malloc(BUFFER_SIZE);
}
```

### Q25: Endianness

❌ **Don't** assume byte order:
```c
// Receiving 32-bit value from network
uint32_t value = *(uint32_t *)packet;  // Wrong on little-endian systems!
```

✅ **Do** convert explicitly:
```c
uint32_t value = ntohl(*(uint32_t *)packet);  // Network to host byte order

// Or manually:
uint32_t value = ((uint32_t)packet[0] << 24) |
                 ((uint32_t)packet[1] << 16) |
                 ((uint32_t)packet[2] << 8)  |
                 ((uint32_t)packet[3]);
```

---

## Bonus Challenges

### Q26: Implement a Thread-Safe Queue
Write a complete thread-safe bounded queue in C using mutexes and condition variables. It should support `enqueue()` (blocking when full) and `dequeue()` (blocking when empty).

### Q27: Write a Simple Memory Allocator
Implement a `my_malloc()` and `my_free()` that manage a 1MB static buffer using a free list.

### Q28: Implement a Simple Shell
Build a shell that supports:
- Running external commands
- Pipes (`cmd1 | cmd2`)
- I/O redirection (`cmd > file`, `cmd < file`)
- Background execution (`cmd &`)

### Q29: Kernel Module — Character Device
Write a kernel module that implements a character device acting as a FIFO pipe (write from one process, read from another).

### Q30: FreeRTOS Multi-Sensor System
Design and implement a FreeRTOS project with:
- 3 sensor tasks (temperature, humidity, pressure) reading at different intervals
- 1 display task that aggregates and shows latest values
- 1 communication task that sends data via UART
- Proper synchronization (queues, mutexes)
- Stack monitoring and watchdog

---

## 🎓 Congratulations!

You've completed the entire masterclass! Here's what you now understand:

| Domain | Skills Acquired |
|--------|----------------|
| **OS Fundamentals** | Processes, threads, scheduling, synchronization, memory, file systems |
| **Linux Deep Dive** | Architecture, boot, networking, security, systemd |
| **Linux Kernel** | Modules, drivers, system calls, memory management, debugging |
| **Embedded/RTOS** | MCU programming, serial protocols, FreeRTOS tasks and sync |
| **System Design** | Architecture patterns, power management, IoT networking |
| **Practical Coding** | Thread safety, error handling, performance, security |

### What to Build Next

1. **Custom Linux Distribution** — Build your own minimal Linux from scratch using Buildroot
2. **Kernel Module** — Write a driver for a USB, I2C, or SPI device
3. **RTOS Project** — Build a real IoT sensor node with FreeRTOS on STM32
4. **Contributing to Open Source** — Submit a patch to the Linux kernel or FreeRTOS

*You are now truly the King of embedded, kernel, and OS! 👑*
