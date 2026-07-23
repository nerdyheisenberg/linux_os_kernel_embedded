# Chapter 32: Introduction to RTOS (Real-Time Operating Systems)

---

## 32.1 What Is an RTOS?

An RTOS is an operating system that guarantees tasks complete within **strict time deadlines**. It's not about being fast — it's about being **predictable and deterministic**.

```
General-Purpose OS (Linux):          RTOS (FreeRTOS, Zephyr):
Response time: 1-100ms (variable)    Response time: 1-100µs (guaranteed)
Optimizes for: throughput             Optimizes for: worst-case latency
Scheduling: fair (CFS)               Scheduling: priority-based preemptive
```

## 32.2 Hard vs Soft Real-Time

| Type | Deadline Miss | Example |
|------|--------------|---------|
| **Hard Real-Time** | System FAILURE (catastrophic) | Airbag deployment, ABS braking, pacemaker |
| **Firm Real-Time** | Result WORTHLESS (but not catastrophic) | Video frame decode (dropped frame) |
| **Soft Real-Time** | Result DEGRADED (still usable) | Audio streaming (brief glitch), UI updates |

## 32.3 Why Use an RTOS Instead of Bare-Metal?

| Problem | Bare-Metal Solution | RTOS Solution |
|---------|-------------------|---------------|
| Multiple concurrent tasks | Manual state machines with flags | Tasks/threads with priorities |
| Timing requirements | Timer interrupts + manual scheduling | Built-in timers, deterministic scheduling |
| Shared resources | Manual disable/enable interrupts | Mutexes, semaphores |
| Inter-task communication | Global variables (error-prone) | Queues, event groups, notifications |
| Code complexity | Grows exponentially with features | Stays manageable with task isolation |

## 32.4 RTOS Core Concepts

```
┌──────────────────────────────────────────────────────┐
│                   RTOS KERNEL                         │
│                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │   Scheduler  │  │    Timer     │  │  Memory    │ │
│  │  (preemptive │  │   Service    │  │  Manager   │ │
│  │   priority)  │  │              │  │            │ │
│  └──────────────┘  └──────────────┘  └────────────┘ │
│                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │  Semaphores  │  │   Message    │  │   Event    │ │
│  │  & Mutexes   │  │   Queues     │  │   Groups   │ │
│  └──────────────┘  └──────────────┘  └────────────┘ │
│                                                      │
│  ┌──────────────────────────────────────────────────┐│
│  │          Interrupt Management                    ││
│  └──────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────┘
```

## 32.5 Task States in RTOS

```
                    ┌─────────────────────────────────┐
                    ▼                                 │
┌──────┐    ┌──────────┐    ┌───────────┐           │
│READY │───→│ RUNNING  │───→│ BLOCKED   │──(event)──┘
│      │←───│          │    │ (waiting) │
└──────┘ preempted     │    └───────────┘
  ▲                    │
  │              ┌─────┴──────┐
  │              │ SUSPENDED  │
  └──────────────│ (explicit) │
    resume()     └────────────┘

The HIGHEST priority READY task always runs.
If a higher-priority task becomes READY, the current task is PREEMPTED.
```

## 32.6 Popular RTOS Options

| RTOS | License | Best For | Footprint |
|------|---------|----------|-----------|
| **FreeRTOS** | MIT | General purpose, IoT (AWS) | 5-10 KB RAM |
| **Zephyr** | Apache 2.0 | IoT, BLE, industry (Linux Foundation) | 8+ KB RAM |
| **ChibiOS/RT** | GPL/Commercial | Automotive, HAL integration | 6 KB RAM |
| **RT-Thread** | Apache 2.0 | Chinese IoT ecosystem | 3+ KB RAM |
| **NuttX** | Apache 2.0 | POSIX compliance, drones | 16+ KB RAM |
| **Azure RTOS (ThreadX)** | MIT (now) | Medical, industrial | 2 KB RAM |
| **VxWorks** | Proprietary ($$$) | Aerospace, defense (Mars rovers!) | 10+ KB |
| **QNX** | Proprietary ($$$) | Automotive (BlackBerry) | — |

## 32.7 Exercises

1. Explain the difference between hard and soft real-time. Give 3 examples of each.
2. Why can't standard Linux be used as a hard real-time OS? What mechanisms does it lack?
3. Compare 3 open-source RTOS options. Which would you choose for a battery-powered BLE sensor and why?

---

**Next**: [Chapter 33: FreeRTOS Deep Dive →](./33_FreeRTOS_Deep_Dive.md)
