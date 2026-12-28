# Cortex-A Architecture — Part 5: Multicore Architecture

> **Study notes · Arm Cortex-A · Part 5 of 10**
>
> How several Cortex-A cores run together: what they share, how they boot and signal each other, and how software keeps shared data correct.
>
> **Central idea:** More cores give parallelism, but only correct communication, synchronization and sharing turn it into reliable performance.

## ⚡ One-page summary

| Idea | Remember |
|:--|:--|
| Concurrency vs parallelism | Overlapping progress vs simultaneous execution |
| Amdahl | The serial part limits speedup |
| Private vs shared | Registers and L1 are per core; DRAM and interconnect are shared |
| SMP vs AMP | One OS over all cores vs independent environments |
| Secondary cores | Commonly started with PSCI `CPU_ON` |
| IPI | One core interrupts another (GIC SGI) |
| Coherency is not atomicity | Still use atomics or locks |
| Spinlock vs mutex | Busy-wait vs sleep |
| Atomics in hardware | `LDXR`/`STXR` loop, or LSE (`LDADD`, `CAS`, `SWP`) |
| Publishing data | Release on write, acquire on read |

---

## 📚 Table of contents

**🧭 Part A: Multicore basics**

- [1. Introduction](#1-introduction)
- [2. Why multicore?](#2-why-multicore)
- [3. Single-core vs multicore](#3-single-core-vs-multicore)
- [4. CPU clusters](#4-cpu-clusters)
- [5. Private vs shared resources](#5-private-vs-shared-resources)

**🧩 Part B: Processing models and hardware**

- [6. SMP: symmetric multiprocessing](#6-smp-symmetric-multiprocessing)
- [7. AMP: asymmetric multiprocessing](#7-amp-asymmetric-multiprocessing)
- [8. SMP vs AMP](#8-smp-vs-amp)
- [9. Hardware cache coherency](#9-hardware-cache-coherency)
- [10. Interconnects](#10-interconnects)

**🚀 Part C: Boot, signaling and scheduling**

- [11. Booting multiple cores](#11-booting-multiple-cores)
- [12. Inter-processor interrupts](#12-inter-processor-interrupts)
- [13. Scheduling in multicore Linux](#13-scheduling-in-multicore-linux)
- [14. CPU affinity](#14-cpu-affinity)

**🔒 Part D: Synchronization**

- [15. Why synchronization is needed](#15-why-synchronization-is-needed)
- [16. Spinlocks](#16-spinlocks)
- [17. Mutexes](#17-mutexes)
- [18. Atomic operations](#18-atomic-operations)
- [19. Race conditions and deadlocks](#19-race-conditions-and-deadlocks)
- [20. False sharing](#20-false-sharing)
- [21. Memory ordering](#21-memory-ordering)

**💻 Part E: Systems and review**

- [22. Multicore in Linux](#22-multicore-in-linux)
- [23. Multicore in automotive systems](#23-multicore-in-automotive-systems)
- [24. Practical examples](#24-practical-examples)
- [25. Summary](#25-summary)
- [26. Interview questions](#26-interview-questions)
- [27. What comes next?](#27-what-comes-next)
- [28. References](#28-references)

---

## 1. Introduction

Earlier parts covered Exception Levels, the MMU and caches. This part combines them across multiple cores.

```text
            Cortex-A SoC
   +------------------------+
   |  +--------+ +--------+ |
   |  | Core 0 | | Core 1 | |
   |  +--------+ +--------+ |
   |  +--------+ +--------+ |
   |  | Core 2 | | Core 3 | |
   |  +--------+ +--------+ |
   +------------------------+
```

Each core has its own pipeline and architectural state, so they execute simultaneously. A multicore chip is not just several separate processors: the cores share resources through an interconnect and memory system.

That raises the questions this part answers: how do cores communicate, see each other's writes, share the work, avoid corrupting data and notify one another?

[⬆ Back to contents](#-table-of-contents)

---

## 2. Why multicore?

Raising clock frequency costs power and heat, increases leakage and hits physical limits. Adding cores is the alternative.

### 2.1 Parallel execution

```text
Single core:  [A][B][C][D]          one after another or interleaved

Quad core:    Core 0 [A: image]
              Core 1 [B: network]   all at the same time
              Core 2 [C: sensors]
              Core 3 [D: logging]
```

### 2.2 More cores is not always faster

```c
// Dependent: must run in order
a = calculate_a();  b = calculate_b(a);  c = calculate_c(b);

// Independent: can run in parallel
a = calculate_a();  b = calculate_b();   c = calculate_c();
```

### 2.3 Amdahl's Law

```text
Speedup = 1 / ((1 - P) + P / N)
    P = parallel fraction,  N = number of cores
```

With P = 0.8 and N = 4:

```text
Speedup = 1 / (0.2 + 0.2) = 2.5
```

Four cores give at most 2.5×. Even with unlimited cores, the limit here is 1 / 0.2 = 5×.

[⬆ Back to contents](#-table-of-contents)

---

## 3. Single-core vs multicore

```text
Single core                Multicore
  Core                       Core 0 (L1)   Core 1 (L1)
  L1                               \          /
  L2                                Shared L2
  RAM                            Memory controller
                                        RAM
```

Cores may share L2/L3, memory, memory controllers, interrupt controllers and peripherals. The arrangement depends on the SoC.

### 3.1 Concurrency vs parallelism

```text
Concurrency (one core):   A A A B B A A B B     interleaved
Parallelism (two cores):  Core 0: A A A A A
                          Core 1: B B B B B     simultaneous
```

One core can provide concurrency. True parallelism needs more than one execution resource.

[⬆ Back to contents](#-table-of-contents)

---

## 4. CPU clusters

A **cluster** is a group of cores with a common subsystem, which may include shared cache, coherency logic, clock and power management, and interconnect interfaces.

```text
   +------------- Cluster --------------+
   |  Core 0   Core 1   Core 2   Core 3 |
   |          Shared L2 cache           |
   +-----------------+------------------+
                     |
               System interconnect
                     |
                   DRAM
```

### 4.1 Heterogeneous systems

```text
  Performance cluster          Efficiency cluster
  [A78] [A78]                  [A55] [A55]
        \________ Interconnect ________/
                       |
                     DRAM
```

- **big.LITTLE:** big cores for demanding work, LITTLE cores for light and background work; idle cores can enter low-power states.
- **DynamIQ:** a cluster architecture that allows flexible core mixes within one cluster, with shared cluster resources and finer power management.

> [!IMPORTANT]
> Cortex-A is a processor family. DynamIQ is a cluster-level architecture. The terms are not interchangeable.

[⬆ Back to contents](#-table-of-contents)

---

## 5. Private vs shared resources

| Private (per core) | Shared |
|:--|:--|
| General-purpose registers, PC, SP | DRAM |
| Execution pipeline | L2/L3 (in many designs) |
| L1 I-cache and D-cache (usually) | Interconnect |
| Per-core architectural state | Some peripherals and memory regions |

A thread uses the register state of whichever core it is scheduled on. When two cores use shared data, you need **coherency**, **memory ordering**, **atomics** and **synchronization**.

[⬆ Back to contents](#-table-of-contents)

---

## 6. SMP: symmetric multiprocessing

Cores operate as peers under **one OS instance**.

```text
            One Linux kernel
   (scheduler, memory manager, drivers)
        |            |            |
     Core 0       Core 1       Core 2
        \____________|____________/
                 Shared RAM
```

- Each core does **not** run its own kernel. There is one kernel, executing on whichever cores need it.
- Cores **can** run kernel code at the same time (two system calls on two cores), so kernel data needs synchronization.

| Advantages | Disadvantages |
|:--|:--|
| Easy communication through shared memory | Contention for shared resources |
| One OS to manage | Coherency overhead |
| Dynamic task distribution | Synchronization complexity and races |
| Good general-purpose scaling | Harder debugging |

[⬆ Back to contents](#-table-of-contents)

---

## 7. AMP: asymmetric multiprocessing

Cores or core groups run **more independent environments**, for example Linux, FreeRTOS and bare-metal firmware.

```text
   Core 0: Linux    Core 1: FreeRTOS    Core 2: Firmware
        \_______________ | _______________/
                   Shared memory
```

Communication: shared memory, mailboxes, hardware semaphores, IPIs, and RPMsg/OpenAMP where supported.

### 7.1 Why use it?

In an automotive ECU, Linux can handle UI, networking and multimedia, while an RTOS handles periodic, time-sensitive control.

> [!WARNING]
> Separate cores alone do not give safety or freedom from interference. Memory protection, peripheral ownership, interrupt isolation and timing isolation must be designed.

### 7.2 Memory layout

```text
+----------------------+
| Linux memory         |
+----------------------+
| FreeRTOS memory      |
+----------------------+
| Shared memory        |
+----------------------+
```

Regions are protected with MMU or MPU settings, depending on the platform. AMP does not always mean one OS per core: it covers any split of responsibilities between processing environments.

[⬆ Back to contents](#-table-of-contents)

---

## 8. SMP vs AMP

| Feature | SMP | AMP |
|:--|:--|:--|
| OS instances | Usually one | May be several |
| Scheduling | One scheduler across cores | Each environment schedules itself |
| Memory | Common view in typical setups | Separate and/or shared regions |
| Communication | Shared memory and locks | Shared memory, mailboxes, IPC |
| Main complexity | Kernel synchronization | Integration and IPC |
| Typical use | Linux multicore | Linux + RTOS, OS + firmware |

Choose SMP for flexible task distribution, and AMP when environments need independent responsibilities.

[⬆ Back to contents](#-table-of-contents)

---

## 9. Hardware cache coherency

```text
Core 0 and Core 1 both cache shared_data = 10
Core 0 writes 50
Without coherency, Core 1 may still read 10
```

With coherency, the hardware invalidates other copies and lets Core 1 obtain the new line. Software does not normally flush other cores' caches after each shared write.

### 9.1 Arm technologies

| Name | Role |
|:--|:--|
| **ACE** (AXI Coherency Extensions) | Adds coherent transactions to AXI |
| **CHI** (Coherent Hub Interface) | Coherent protocol for more advanced systems |
| **DSU** (DynamIQ Shared Unit) | Cluster infrastructure: L3, coherency, connectivity, power management |

> [!NOTE]
> The **GIC** handles interrupts. The **coherency interconnect** handles coherent memory transactions. Do not confuse them.

[⬆ Back to contents](#-table-of-contents)

---

## 10. Interconnects

The interconnect links cores, caches, memory controllers, DMA engines, GPUs and peripherals.

```text
   Core 0      Core 1
      \          /
      Interconnect
      /     |     \
   DRAM    DMA    Peripherals
```

### 10.1 AXI, ACE and CHI

**AXI** (part of Arm's AMBA family) has five independent channels: read address, read data, write address, write data and write response.

| Technology | Purpose |
|:--|:--|
| AXI | High-performance communication |
| ACE | Coherent extensions to AXI |
| CHI | Advanced coherent interconnect |

Not every SoC implements all of them.

[⬆ Back to contents](#-table-of-contents)

---

## 11. Booting multiple cores

Cores do not all start the OS at once. Typically a **boot (primary) CPU** initializes the system, and **secondary CPUs** are started later.

```text
Reset
  --> Boot CPU: firmware / bootloader
  --> Linux kernel
  --> initialize memory and GIC
  --> start Core 1, Core 2, Core 3
  --> Linux SMP running
```

Exact details vary by platform. Secondary-start mechanisms include power controllers, release registers, spin tables and PSCI.

### 11.1 PSCI

The **Power State Coordination Interface** is Arm's interface between the OS and firmware for power control. It is called with `SMC` or `HVC`.

| Function | Purpose |
|:--|:--|
| `CPU_ON` | Start a core |
| `CPU_OFF` | Turn off the calling core |
| `CPU_SUSPEND` | Enter a low-power state |
| `SYSTEM_RESET` | Reset the system |

```text
Linux --CPU_ON--> Trusted firmware --> power hardware --> secondary CPU starts
```

### 11.2 What a secondary core does

Sets its execution state and stack, initializes per-core state and its interrupt interface, then joins the scheduler.

[⬆ Back to contents](#-table-of-contents)

---

## 12. Inter-processor interrupts

An **IPI** is an interrupt one CPU sends to another.

```text
Core 1 --generate IPI--> GIC --> Core 0 runs the IPI handler
```

### 12.1 Uses

Rescheduling requests, cross-core function calls, CPU synchronization, stopping cores and coordinating kernel operations.

### 12.2 IPIs and the GIC

Arm calls these **Software Generated Interrupts (SGIs)**. GICv2 and GICv3 both support them; GICv3 adds affinity-based routing and per-Redistributor configuration. The GIC only **delivers** the interrupt: the target CPU does the work.

### 12.3 TLB shootdown

When a mapping changes, other cores' TLB entries must be invalidated.

| Method | How |
|:--|:--|
| Hardware broadcast (normal on arm64) | `TLBI ...IS` reaches all cores in the domain, then `DSB` waits |
| IPI-based (some architectures and cases) | Each target CPU is interrupted and invalidates locally |

[⬆ Back to contents](#-table-of-contents)

---

## 13. Scheduling in multicore Linux

The scheduler considers CPU availability and load, priority and policy, affinity, cache locality, NUMA (if present), and power and performance.

### 13.1 Per-CPU run queues

```text
  CPU 0 queue      CPU 1 queue      CPU 2 queue
       |                |                |
     Core 0           Core 1           Core 2
```

This is simplified.

### 13.2 Load balancing

```text
Before:  Core 0: A B C D    Core 1: idle
After:   Core 0: A B        Core 1: C D
```

### 13.3 Migration cost

A task can move between cores. Its registers are saved and restored and its memory is unchanged, but the new core's cache is cold.

[⬆ Back to contents](#-table-of-contents)

---

## 14. CPU affinity

Affinity is the set of CPUs a task may run on.

**Why:** cache locality, fewer migrations, reserving cores, isolating real-time work and predictability. It does **not** guarantee deterministic timing: interrupts, shared caches, memory contention and kernel work still matter.

| Task | Command |
|:--|:--|
| Count usable CPUs | `nproc` |
| Run on CPU 2 | `taskset -c 2 ./application` |
| Run on CPUs 0 and 1 | `taskset -c 0,1 ./application` |
| Show a process's affinity | `taskset -cp <PID>` |

### 14.1 CPU isolation

Isolation keeps ordinary kernel and scheduler activity off selected CPUs. It needs care with scheduler settings, interrupt affinity, housekeeping tasks, workqueues and timer ticks.

> [!IMPORTANT]
> Pinning a task to a core is not the same as isolating that core.

[⬆ Back to contents](#-table-of-contents)

---

## 15. Why synchronization is needed

`counter++` is really **read, add, write**, and two cores can interleave those steps.

| Step | Core 0 | Core 1 |
|:--:|:--|:--|
| 1 | Read 0 | |
| 2 | | Read 0 |
| 3 | Compute 1 | |
| 4 | | Compute 1 |
| 5 | Write 1 | |
| 6 | | Write 1 |

Result: **1** instead of 2. This is a **race condition**.

A **critical section** is code that touches shared resources and must not run conflictingly in parallel. Protect it with spinlocks, mutexes, atomics or other mechanisms.

[⬆ Back to contents](#-table-of-contents)

---

## 16. Spinlocks

A lock where a waiter **keeps checking** until it is free.

```text
Core 0: acquire --> critical section --> release
Core 1: acquire --> busy? spin, spin, spin --> acquired
```

### 16.1 Conceptual C11 spinlock

```c
#include <stdatomic.h>

atomic_flag lock = ATOMIC_FLAG_INIT;

void acquire_lock(void)
{
    while (atomic_flag_test_and_set_explicit(&lock, memory_order_acquire))
        ;   // busy wait
}

void release_lock(void)
{
    atomic_flag_clear_explicit(&lock, memory_order_release);
}
```

```c
acquire_lock();
counter++;
release_lock();
```

Production kernels use more sophisticated, architecture-specific locks.

### 16.2 When to use it

| Good for | Risks |
|:--|:--|
| Very short critical sections | Wastes CPU cycles while waiting |
| Contexts that cannot sleep | Bad if held for long |
| Kernel protection across CPUs | Serious if the holder cannot run |

[⬆ Back to contents](#-table-of-contents)

---

## 17. Mutexes

A mutex **blocks** a waiter, so the scheduler can run something else.

```text
Core 1: lock --> held? sleep --> other task runs --> woken --> acquire
```

Sleeping and waking have a cost, so spinlocks can win for tiny sections. For longer waits, sleeping is better.

| Feature | Spinlock | Mutex |
|:--|:--|:--|
| Waiting | Busy-wait | Can sleep |
| CPU while waiting | Consumed | Free for other tasks |
| Best for | Short sections | Longer sections |
| Sleeping while holding | Not allowed (classic kernel spinlocks) | Allowed |
| Interrupt context | Usable, with the right variant | Not usable |

> [!NOTE]
> Under `PREEMPT_RT`, most Linux `spinlock_t` locks become sleeping locks. `raw_spinlock_t` still spins.

[⬆ Back to contents](#-table-of-contents)

---

## 18. Atomic operations

An atomic operation appears **indivisible** to other observers.

| Operation | What it does |
|:--|:--|
| Load / Store | Read or write atomically |
| Add | Add atomically |
| Exchange | Replace atomically |
| Compare-and-swap | Replace only if the value equals the expected one |

### 18.1 Compare-and-swap

```c
atomic_int counter = 0;

bool increment_if_zero(void)   // needs <stdatomic.h> and <stdbool.h>
{
    int expected = 0;
    return atomic_compare_exchange_strong(&counter, &expected, 1);
}
```

Only one competing caller can change 0 to 1.

### 18.2 Exclusive access instructions

| Instruction | Meaning |
|:--|:--|
| `LDXR` | Load and set an exclusive reservation |
| `STXR` | Store only if the reservation still holds; returns status |
| `LDAXR` | `LDXR` with acquire ordering |
| `STLXR` | `STXR` with release ordering |

```asm
retry:
    LDXR    W1, [X0]        // load exclusively
    ADD     W1, W1, #1      // increment
    STXR    W2, W1, [X0]    // try to store
    CBNZ    W2, retry       // non-zero status: retry
```

### 18.3 LSE

**Large System Extensions** add single-instruction atomics (`LDADD`, `SWP`, `CAS`, `LDSET`) with no software retry loop. Which is used depends on the CPU and build.

```asm
LDADD   W1, W2, [X0]    // [X0] += W1, old value returned in W2
```

[⬆ Back to contents](#-table-of-contents)

---

## 19. Race conditions and deadlocks

A **race condition** makes the result depend on timing: lost updates, wrong results, corruption.

A **deadlock** is mutual waiting that never ends:

```text
Core 0: holds A, waits for B
Core 1: holds B, waits for A
```

### 19.1 The four conditions

1. **Mutual exclusion:** only one holder at a time.
2. **Hold and wait:** holding one resource while waiting for another.
3. **No preemption:** resources cannot be taken away.
4. **Circular wait:** a cycle of dependencies.

Breaking any one prevents deadlock.

### 19.2 Prevention

Take locks in a consistent order, avoid needless nesting, keep sections short, avoid blocking while holding locks, and use timeouts where supported.

[⬆ Back to contents](#-table-of-contents)

---

## 20. False sharing

```text
+------------- one 64-byte line -------------+
| counter0 (Core 0) | counter1 (Core 1) | ... |
+--------------------------------------------+
```

The variables are independent, but each write needs exclusive ownership of the line, so it bounces between cores.

```c
#include <stdalign.h>

struct Counters {
    alignas(64) int counter0;
    alignas(64) int counter1;
};
```

64 is an assumption. Use the real line size for your platform.

[⬆ Back to contents](#-table-of-contents)

---

## 21. Memory ordering

Arm is **weakly ordered**: other cores may observe your writes in a different order from the source.

```c
data = 100;
flag = 1;       // another core may see flag before data
```

### 21.1 Acquire and release

| Semantics | Guarantee | Used when |
|:--|:--|:--|
| Release | Earlier accesses are ordered before it | Publishing data |
| Acquire | Later accesses are ordered after it | Consuming data |

```c
#include <stdatomic.h>

int data = 0;
atomic_int flag = 0;

// Producer
data = 100;
atomic_store_explicit(&flag, 1, memory_order_release);

// Consumer
if (atomic_load_explicit(&flag, memory_order_acquire)) {
    int value = data;   // guaranteed to see 100
}
```

### 21.2 Relation to barriers

`DMB`, `DSB` and `ISB` are instructions. Acquire and release are ordering **semantics** that the compiler implements with suitable instructions:

```asm
STLR W0, [X1]    // store-release
LDAR W0, [X1]    // load-acquire
```

[⬆ Back to contents](#-table-of-contents)

---

## 22. Multicore in Linux

| Task | Command |
|:--|:--|
| CPU summary and topology | `lscpu` |
| Per-CPU details | `cat /proc/cpuinfo` |
| Online CPUs (e.g. `0-3`) | `cat /sys/devices/system/cpu/online` |
| Is CPU 1 online? | `cat /sys/devices/system/cpu/cpu1/online` |

**CPU hotplug:** writing `0` or `1` to that last file takes a CPU offline or online, if the platform and kernel allow it.

**Per-CPU data:** each CPU keeps its own copy of, for example, statistics, which reduces contention.

| Mechanism | Typical purpose |
|:--|:--|
| Spinlock | Short critical sections |
| Mutex | Exclusion when sleeping is allowed |
| Read-write lock | Many readers or one writer |
| Atomic | Single indivisible operations |
| RCU | Read-mostly data with very cheap reads |
| Completion | Waiting for an operation to finish |
| Wait queue | Waiting for a condition |

[⬆ Back to contents](#-table-of-contents)

---

## 23. Multicore in automotive systems

Used for ADAS, infotainment, gateways, autonomous driving, networking, sensor processing and central compute.

```text
  Domain controller (illustrative)
  Core 0: Linux and system services     Core 1: ADAS
  Core 2: vehicle communication         Core 3: image processing
        \______________ Interconnect ______________/
                    CAN | Ethernet | PCIe
```

### 23.1 Mixed criticality

Running different workloads on different cores is **not sufficient**. The design must address:

- Memory and DMA isolation.
- CPU, cache and timing interference.
- Interrupt and peripheral isolation.
- Fault containment.

This connects directly to ISO 26262.

### 23.2 AMP example

```text
Cortex-A SoC
  Core 0 + Core 1 : Linux / QNX
  Core 2          : dedicated RTOS
```

A hypervisor can instead host multiple guest OSes (virtualization chapter).

[⬆ Back to contents](#-table-of-contents)

---

## 24. Practical examples

### 24.1 Inspect the CPUs

```text
$ lscpu          (illustrative output)
Architecture:        aarch64
CPU(s):              4
Thread(s) per core:  1
Core(s) per cluster: 4
Model name:          Cortex-A72
```

### 24.2 Pin an application

```bash
taskset -c 0 ./application
taskset -cp <PID>
```

### 24.3 Create threads

```c
#include <stdio.h>
#include <pthread.h>

void *task(void *arg)
{
    int id = *(int *)arg;
    printf("Executing task %d\n", id);
    return NULL;
}

int main(void)
{
    pthread_t threads[4];
    int ids[4] = {0, 1, 2, 3};

    for (int i = 0; i < 4; i++)
        pthread_create(&threads[i], NULL, task, &ids[i]);

    for (int i = 0; i < 4; i++)
        pthread_join(threads[i], NULL);

    return 0;
}
```

Build with `gcc -pthread`. Four threads do **not** guarantee four cores or simultaneous execution.

### 24.4 Protect shared data

```c
#include <stdio.h>
#include <pthread.h>

int counter = 0;
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;

void *increment(void *arg)
{
    (void)arg;
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&mutex);
        counter++;
        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}

int main(void)
{
    pthread_t t1, t2;

    pthread_create(&t1, NULL, increment, NULL);
    pthread_create(&t2, NULL, increment, NULL);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);

    printf("Counter = %d\n", counter);   // Counter = 200000
    pthread_mutex_destroy(&mutex);
    return 0;
}
```

[⬆ Back to contents](#-table-of-contents)

---

## 25. Summary

| Concept | Meaning |
|:--|:--|
| Multicore | Several execution cores in one processor |
| Cluster | Cores plus shared resources |
| SMP / AMP | One OS / independent environments |
| big.LITTLE | Performance plus efficiency cores |
| DynamIQ | Flexible cluster architecture |
| PSCI | Firmware power and CPU interface |
| IPI | Interrupt from one CPU to another |
| Load balancing / affinity | Spreading tasks / restricting them |
| Spinlock / mutex | Busy-wait lock / blocking lock |
| Atomic | Appears indivisible |
| Race / deadlock | Timing-dependent result / endless mutual wait |
| False sharing | Independent data in one line |
| Acquire / release | Ordering for synchronization |

[⬆ Back to contents](#-table-of-contents)

---

## 26. Interview questions

Answer aloud first, then open each block.

<details><summary><b>1.</b> What is a multicore processor?</summary>

A processor with several independent execution cores.
</details>
<details><summary><b>2.</b> Why use multiple cores?</summary>

More performance without the power and heat cost of higher clocks.
</details>
<details><summary><b>3.</b> Concurrency vs parallelism?</summary>

Overlapping progress vs simultaneous execution.
</details>
<details><summary><b>4.</b> Do more cores always help?</summary>

No. Serial code, contention and overhead limit it.
</details>
<details><summary><b>5.</b> What is Amdahl's Law?</summary>

Speedup = 1 / ((1 − P) + P / N).
</details>
<details><summary><b>6.</b> What is a CPU cluster?</summary>

A group of cores with a common subsystem.
</details>
<details><summary><b>7.</b> Private vs shared resources?</summary>

Per core (registers, L1) vs used by several (DRAM, interconnect).
</details>
<details><summary><b>8.</b> What is SMP?</summary>

Peer cores under one OS instance.
</details>
<details><summary><b>9.</b> Does each core run its own kernel in SMP?</summary>

No.
</details>
<details><summary><b>10.</b> Can cores execute kernel code simultaneously?</summary>

Yes.
</details>
<details><summary><b>11.</b> What is AMP?</summary>

Cores running more independent environments.
</details>
<details><summary><b>12.</b> SMP vs AMP?</summary>

One scheduler for all vs separate management.
</details>
<details><summary><b>13.</b> What is big.LITTLE?</summary>

Mixing performance and efficiency cores.
</details>
<details><summary><b>14.</b> What is DynamIQ?</summary>

Arm's flexible CPU cluster architecture.
</details>
<details><summary><b>15.</b> How does hardware coherency work?</summary>

It tracks line ownership and invalidates or supplies copies between cores.
</details>
<details><summary><b>16.</b> Coherency interconnect vs GIC?</summary>

Coherent memory traffic vs interrupt delivery.
</details>
<details><summary><b>17.</b> What are AXI, ACE and CHI?</summary>

AMBA protocols: basic, coherent extension, and advanced coherent.
</details>
<details><summary><b>18.</b> What happens at boot?</summary>

The boot CPU initializes the system, then starts the others.
</details>
<details><summary><b>19.</b> How are secondary cores started?</summary>

PSCI CPU_ON, spin tables or platform registers.
</details>
<details><summary><b>20.</b> What is PSCI?</summary>

The OS-to-firmware interface for CPU and power management.
</details>
<details><summary><b>21.</b> What is an IPI?</summary>

An interrupt sent between CPUs.
</details>
<details><summary><b>22.</b> What are SGIs?</summary>

GIC software-generated interrupts, used for IPIs.
</details>
<details><summary><b>23.</b> What is a TLB shootdown?</summary>

Invalidating stale translations on other CPUs.
</details>
<details><summary><b>24.</b> How does Linux distribute tasks?</summary>

Per-CPU run queues plus load balancing.
</details>
<details><summary><b>25.</b> What is CPU affinity?</summary>

The set of CPUs a task may use.
</details>
<details><summary><b>26.</b> What is CPU hotplug?</summary>

Taking CPUs offline or online at runtime.
</details>
<details><summary><b>27.</b> What is a race condition?</summary>

A result that depends on timing.
</details>
<details><summary><b>28.</b> What is a critical section?</summary>

Code that accesses shared resources and needs protection.
</details>
<details><summary><b>29.</b> What is a spinlock?</summary>

A busy-waiting lock.
</details>
<details><summary><b>30.</b> What is a mutex?</summary>

A lock that can put waiters to sleep.
</details>
<details><summary><b>31.</b> Spinlock vs mutex?</summary>

Short, non-sleeping sections vs longer ones where sleeping is allowed.
</details>
<details><summary><b>32.</b> What are atomic operations?</summary>

Operations that appear indivisible.
</details>
<details><summary><b>33.</b> Explain LDXR and STXR.</summary>

Exclusive load, then a store that succeeds only if the reservation holds; retry on failure.
</details>
<details><summary><b>34.</b> What is compare-and-swap?</summary>

Write the new value only if the current one matches the expected one.
</details>
<details><summary><b>35.</b> What is a deadlock?</summary>

Contexts waiting on each other forever.
</details>
<details><summary><b>36.</b> The four deadlock conditions?</summary>

Mutual exclusion, hold and wait, no preemption, circular wait.
</details>
<details><summary><b>37.</b> What is false sharing?</summary>

Independent variables in one line causing coherency traffic.
</details>
<details><summary><b>38.</b> What is a weakly ordered memory model?</summary>

Observers may see accesses reordered unless ordering is enforced.
</details>
<details><summary><b>39.</b> What are acquire and release?</summary>

Ordering semantics for consuming and publishing data.
</details>
<details><summary><b>40.</b> Why does synchronization matter in automotive ECUs?</summary>

Races and interference can cause wrong or late behavior in safety-related functions.
</details>

[⬆ Back to contents](#-table-of-contents)

---

## 27. What comes next?

**Part 6: Exception Handling and Interrupts**

| Theme | Topics |
|:--|:--|
| Concepts | Exceptions, synchronous vs asynchronous, IRQ vs FIQ, routing |
| Mechanics | Vectors and `VBAR_ELx`, entry and return, `SPSR`, `ELR`, `ESR`, `FAR` |
| Software | Exception classes, aborts, `SVC`, GIC interaction, Linux interrupt handling, AArch64 examples |

This part showed how cores run and cooperate. The next shows how a core responds to events that interrupt normal execution.

[⬆ Back to contents](#-table-of-contents)

---

## 28. References

1. [Arm Cortex-A Programmer's Guide](https://developer.arm.com/documentation/den0024/latest/)
2. [Arm Architecture Reference Manual, A-profile](https://developer.arm.com/documentation/ddi0487/latest/)
3. [AMBA AXI and ACE Protocol Specification](https://developer.arm.com/documentation/ihi0022/latest/)
4. [Arm CHI Architecture](https://developer.arm.com/Architectures/AMBA/Coherent-Hub-Interface)
5. [Power State Coordination Interface (PSCI)](https://developer.arm.com/documentation/den0022/latest/)
6. [Linux Kernel documentation](https://docs.kernel.org/)
7. [Linux Kernel: CPU Hotplug](https://docs.kernel.org/core-api/cpu_hotplug.html)
8. [Linux Kernel: Memory Barriers](https://docs.kernel.org/core-api/wrappers/memory-barriers.html)

[⬆ Back to contents](#-table-of-contents)
