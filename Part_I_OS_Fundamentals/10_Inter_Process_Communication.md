# Chapter 10: Inter-Process Communication (IPC)

> *"Programs must be written for people to read, and only incidentally for machines to execute."* — Harold Abelson

---

## 10.1 Why IPC?

Processes are isolated by design — each has its own virtual address space. But sometimes they need to communicate: share data, synchronize actions, or send notifications. IPC mechanisms bridge this gap.

---

## 10.2 IPC Mechanisms Overview

| Mechanism | Type | Speed | Direction | Related/Unrelated | Persistence |
|-----------|------|-------|-----------|-------------------|-------------|
| **Pipe** | Byte stream | Fast | Unidirectional | Related (parent-child) | Process lifetime |
| **Named Pipe (FIFO)** | Byte stream | Fast | Unidirectional | Unrelated | Filesystem |
| **Message Queue** | Messages | Medium | Bidirectional | Unrelated | Kernel |
| **Shared Memory** | Direct access | Fastest | Bidirectional | Unrelated | Kernel |
| **Socket** | Byte stream/datagram | Variable | Bidirectional | Local or network | Socket lifetime |
| **Signal** | Notification | Fast | Unidirectional | Any | One-time |
| **Semaphore** | Synchronization | Fast | N/A | Unrelated | Kernel |

---

## 10.3 Pipes

The simplest IPC — a unidirectional byte stream between related processes:

```c
#include <unistd.h>
#include <stdio.h>
#include <string.h>
#include <sys/wait.h>

int main() {
    int pipefd[2];   // pipefd[0] = read end, pipefd[1] = write end
    pipe(pipefd);

    pid_t pid = fork();
    if (pid == 0) {
        // Child reads from pipe
        close(pipefd[1]);              // Close unused write end
        char buf[256];
        ssize_t n = read(pipefd[0], buf, sizeof(buf) - 1);
        buf[n] = '\0';
        printf("Child received: '%s'\n", buf);
        close(pipefd[0]);
    } else {
        // Parent writes to pipe
        close(pipefd[0]);              // Close unused read end
        const char *msg = "Hello from parent!";
        write(pipefd[1], msg, strlen(msg));
        close(pipefd[1]);              // Close write end → child sees EOF
        wait(NULL);
    }
    return 0;
}
```

This is how the shell pipe (`|`) works:
```bash
cat /etc/passwd | grep root | wc -l
#  Process 1 (cat) ──pipe──→ Process 2 (grep) ──pipe──→ Process 3 (wc)
```

---

## 10.4 Named Pipes (FIFOs)

Pipes accessible by unrelated processes via a filesystem path:

```bash
# Create FIFO
mkfifo /tmp/myfifo

# Terminal 1 (reader):
cat /tmp/myfifo         # Blocks until someone writes

# Terminal 2 (writer):
echo "Hello FIFO!" > /tmp/myfifo   # Reader receives this
```

```c
// Writer process
int fd = open("/tmp/myfifo", O_WRONLY);
write(fd, "Hello!", 6);
close(fd);

// Reader process (can be a completely different program)
int fd = open("/tmp/myfifo", O_RDONLY);
char buf[256];
read(fd, buf, sizeof(buf));
printf("Got: %s\n", buf);
close(fd);
```

---

## 10.5 POSIX Message Queues

Structured message passing with priorities:

```c
#include <mqueue.h>
#include <stdio.h>
#include <string.h>

// Sender
int main() {
    struct mq_attr attr = {
        .mq_maxmsg = 10,      // Max messages in queue
        .mq_msgsize = 256     // Max message size
    };
    mqd_t mq = mq_open("/myqueue", O_CREAT | O_WRONLY, 0666, &attr);

    const char *msg = "Hello from sender!";
    mq_send(mq, msg, strlen(msg) + 1, 0);  // Priority 0

    mq_close(mq);
    return 0;
}

// Receiver
int main() {
    mqd_t mq = mq_open("/myqueue", O_RDONLY);

    char buf[256];
    unsigned int priority;
    mq_receive(mq, buf, 256, &priority);
    printf("Received (priority %u): %s\n", priority, buf);

    mq_close(mq);
    mq_unlink("/myqueue");  // Remove queue
    return 0;
}
// Compile: gcc -lrt sender.c -o sender
```

---

## 10.6 Shared Memory (POSIX)

Fastest IPC — processes directly share a memory region:

```c
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>
#include <string.h>

// Writer
int main() {
    int fd = shm_open("/myshm", O_CREAT | O_RDWR, 0666);
    ftruncate(fd, 4096);
    char *ptr = mmap(NULL, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
    strcpy(ptr, "Hello from shared memory!");
    printf("Written to shared memory\n");
    // Don't unmap — let reader access it
    sleep(10);
    munmap(ptr, 4096);
    close(fd);
    return 0;
}

// Reader (different process)
int main() {
    int fd = shm_open("/myshm", O_RDONLY, 0666);
    char *ptr = mmap(NULL, 4096, PROT_READ, MAP_SHARED, fd, 0);
    printf("Read from shared memory: %s\n", ptr);
    munmap(ptr, 4096);
    close(fd);
    shm_unlink("/myshm");
    return 0;
}
// Compile: gcc -lrt writer.c -o writer
```

> [!IMPORTANT]
> Shared memory requires **external synchronization** (mutexes, semaphores) to prevent race conditions! The OS only provides the shared memory region — it's up to you to coordinate access.

---

## 10.7 Unix Domain Sockets

Like network sockets but for local IPC (much faster — no network stack overhead):

```c
// Server
#include <sys/socket.h>
#include <sys/un.h>
#include <stdio.h>
#include <unistd.h>

int main() {
    int server_fd = socket(AF_UNIX, SOCK_STREAM, 0);
    struct sockaddr_un addr = { .sun_family = AF_UNIX };
    strncpy(addr.sun_path, "/tmp/mysocket", sizeof(addr.sun_path) - 1);
    unlink("/tmp/mysocket");
    bind(server_fd, (struct sockaddr *)&addr, sizeof(addr));
    listen(server_fd, 5);

    int client_fd = accept(server_fd, NULL, NULL);
    char buf[256];
    ssize_t n = read(client_fd, buf, sizeof(buf) - 1);
    buf[n] = '\0';
    printf("Server received: %s\n", buf);
    write(client_fd, "ACK", 3);

    close(client_fd);
    close(server_fd);
    unlink("/tmp/mysocket");
    return 0;
}
```

---

## 10.8 Signals

Asynchronous notifications sent to a process:

```c
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

volatile sig_atomic_t got_signal = 0;

void handler(int sig) {
    got_signal = sig;    // Only set a flag! (async-signal-safe)
}

int main() {
    struct sigaction sa = {
        .sa_handler = handler,
        .sa_flags = 0,
    };
    sigemptyset(&sa.sa_mask);
    sigaction(SIGUSR1, &sa, NULL);

    printf("PID: %d. Send SIGUSR1 with: kill -USR1 %d\n", getpid(), getpid());

    while (!got_signal) {
        pause();  // Efficiently wait for signal
    }
    printf("Received signal %d!\n", got_signal);
    return 0;
}
```

### Important Signals

| Signal | Number | Default | Description |
|--------|--------|---------|-------------|
| SIGHUP | 1 | Terminate | Hangup (terminal closed) |
| SIGINT | 2 | Terminate | Ctrl+C |
| SIGQUIT | 3 | Core dump | Ctrl+\\ |
| SIGKILL | 9 | Terminate | **Cannot be caught!** |
| SIGSEGV | 11 | Core dump | Segmentation fault |
| SIGPIPE | 13 | Terminate | Write to broken pipe |
| SIGTERM | 15 | Terminate | Polite termination request |
| SIGCHLD | 17 | Ignore | Child stopped or terminated |
| SIGSTOP | 19 | Stop | **Cannot be caught!** |
| SIGUSR1/2 | 10/12 | Terminate | User-defined |

---

## 10.9 Choosing the Right IPC

```
Need to pass data between processes?
│
├── Related processes (parent-child)?
│   └── Simple data stream? → Pipe
│
├── Unrelated processes, same machine?
│   ├── Need maximum speed? → Shared Memory + Semaphore
│   ├── Need structured messages? → Message Queue
│   ├── Need bidirectional stream? → Unix Domain Socket
│   └── Need file-like interface? → Named Pipe (FIFO)
│
├── Processes on different machines?
│   └── TCP/UDP Socket
│
└── Just need to notify (no data)?
    └── Signal
```

---

## 10.10 Exercises

1. Write a two-process chat application using named pipes (one FIFO for each direction).
2. Implement a producer-consumer system using POSIX shared memory and semaphores.
3. Create a simple RPC (Remote Procedure Call) system using Unix domain sockets: client sends a function name and arguments, server executes and returns the result.
4. Write a program that handles SIGINT (Ctrl+C) gracefully, printing "Caught Ctrl+C! Press again within 3 seconds to exit."

---

**You've completed Part I!** 🎉  
You now understand the fundamentals of operating systems.

**Next**: [Part II: Linux Deep Dive → Chapter 11](../Part_II_Linux_Deep_Dive/11_Linux_Architecture.md)
