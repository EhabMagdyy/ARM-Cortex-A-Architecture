# Cortex-A Architecture — Part 7: Memory Ordering and Synchronization

> **Study notes · Arm Cortex-A · Part 7 of 10**
>
> Why other cores and devices may see your memory accesses in a surprising order, and the tools that control it.
>
> **Central idea:** Arm promises only the ordering you ask for.

## ⚡ One-page summary

| Idea | Remember |
|:--|:--|
| Weak ordering | Other observers may see accesses out of program order |
| Two reorderers | The compiler **and** the CPU |
| `DMB` / `DSB` / `ISB` | Order / complete / resynchronize instructions |
| Release → Acquire | Publish data → safely consume it |
| `LDXR` + `STXR` | Exclusive loop; status `0` = success, retry otherwise |
| LSE (Armv8.1) | Single-instruction atomics |
| `volatile` | Not atomic, not synchronization |
| DMA | Ordering **and** cache coherency are separate problems |

---

## 📚 Table of contents

**🧭 Part A: The problem**

- [1. Introduction](#1-introduction)
- [2. Why memory ordering matters](#2-why-memory-ordering-matters)
- [3. The Arm weak memory model](#3-the-arm-weak-memory-model)
- [4. Compiler vs CPU reordering](#4-compiler-vs-cpu-reordering)
- [5. Memory types and shareability](#5-memory-types-and-shareability)

**🚧 Part B: Barriers and ordering**

- [6. Memory barriers](#6-memory-barriers)
- [7. DMB](#7-dmb-data-memory-barrier)
- [8. DSB](#8-dsb-data-synchronization-barrier)
- [9. ISB](#9-isb-instruction-synchronization-barrier)
- [10. Barrier comparison](#10-barrier-comparison)
- [11. Acquire and release](#11-acquire-and-release)

**⚛️ Part C: Atomics**

- [12. Exclusive monitors](#12-exclusive-monitors)
- [13. LDXR and STXR](#13-ldxr-and-stxr)
- [14. LDAXR and STLXR](#14-ldaxr-and-stlxr)
- [15. Compare-and-swap](#15-compare-and-swap)
- [16. Large System Extensions](#16-large-system-extensions)
- [17. Spinlocks](#17-spinlocks)

**💻 Part D: Software**

- [18. Memory ordering in Linux](#18-memory-ordering-in-linux)
- [19. Memory ordering and DMA](#19-memory-ordering-and-dma)
- [20. Practical examples](#20-practical-examples)

**📝 Part E: Review**

- [21. Summary](#21-summary)
- [22. Interview questions](#22-interview-questions)
- [23. What comes next?](#23-what-comes-next)
- [24. References](#24-references)

---

## 1. Introduction

We expect code to take effect in the order written:

```c
A = 10;
B = 20;
C = A + B;
```

Within one thread the result is as expected. But out-of-order and speculative execution, store buffers, caches and multiple cores mean that **other observers** may see the accesses in a different order. Arm's **weakly ordered** model allows this unless software constrains it.

The tools are barriers, atomics, acquire/release, exclusive instructions and locks.

[⬆ Back to contents](#-table-of-contents)

---

## 2. Why memory ordering matters

```c
int data = 0;
int ready = 0;

// Core 0
data = 100;
ready = 1;

// Core 1
while (ready == 0);
printf("%d", data);      // expected 100
```

Core 1 may observe `ready = 1` while still seeing `data = 0`.

> [!WARNING]
> This C code is also a data race (undefined behavior). The compiler may even read `ready` once and loop forever.

### 2.1 What "visible" means

| Order | Meaning |
|:--|:--|
| Program order | The order written in the code |
| Execution order | The order the core performs the work |
| Visibility order | The order other observers see the effects |

Memory ordering is about the third.

[⬆ Back to contents](#-table-of-contents)

---

## 3. The Arm weak memory model

```c
A = 1;
B = 1;     // another core might see B == 1 while A == 0
```

### 3.1 Why allow it?

Performance: stores can wait in a store buffer, independent loads can go early, many requests can be outstanding, and cache and interconnect traffic can overlap.

### 3.2 Strong vs weak

| Stronger model | Weak model |
|:--|:--|
| More built-in ordering | More freedom to reorder |
| Easier to reason about | Needs explicit synchronization |
| Restricts optimization | Allows more optimization |

Weak does not mean random: the rules are precise. You simply get no ordering you did not request (dependencies and same-address rules aside).

[⬆ Back to contents](#-table-of-contents)

---

## 4. Compiler vs CPU reordering

```text
C source --> compiler --> instructions --> CPU + memory system --> observed effects
             (reorders)                    (reorders)
```

- **Compiler:** may move, merge or remove ordinary accesses as long as single-threaded behavior is preserved.
- **CPU:** may make effects visible in a different order, within architectural rules.

Controlling only one of them is not enough.

```c
volatile int flag;
```

> [!IMPORTANT]
> `volatile` stops the compiler from optimizing away accesses. It gives **no** atomicity and no inter-thread synchronization. In C/C++, use atomics and locks.

[⬆ Back to contents](#-table-of-contents)

---

## 5. Memory types and shareability

### 5.1 Normal and Device memory

| Normal | Device |
|:--|:--|
| RAM: code, stack, heap, buffers | Peripheral registers: UART, GPIO, SPI, GIC |
| Cacheable options, heavily optimized | Restricted reordering and speculation |

```c
#define UART_STATUS (*(volatile unsigned int *)0x40001000)   // illustrative
```

The attributes come from the page tables, not from the C code.

### 5.2 Device sub-types

| Type | Gathering | Reordering | Early write acknowledgement |
|:--|:--:|:--:|:--:|
| `Device-nGnRnE` | No | No | No |
| `Device-nGnRE` | No | No | Yes |
| `Device-nGRE` | No | Yes | Yes |
| `Device-GRE` | Yes | Yes | Yes |

### 5.3 Shareability

| Domain | Meaning |
|:--|:--|
| Non-shareable | Not treated as shared |
| Inner Shareable | Commonly the cores running one OS |
| Outer Shareable | A wider domain |

**Cacheability** controls caching. **Shareability** defines which observers are covered. They are different attributes.

[⬆ Back to contents](#-table-of-contents)

---

## 6. Memory barriers

A barrier is an instruction that imposes ordering constraints.

| Instruction | Name | Purpose |
|:--|:--|:--|
| `DMB` | Data Memory Barrier | Order memory accesses |
| `DSB` | Data Synchronization Barrier | Wait for completion |
| `ISB` | Instruction Synchronization Barrier | Synchronize the instruction stream |

They solve different problems and are not interchangeable.

[⬆ Back to contents](#-table-of-contents)

---

## 7. DMB: Data Memory Barrier

Accesses before the `DMB` are observed before accesses after it, within the chosen domain and access types.

### 7.1 Options

| Option | Domain | Orders |
|:--|:--|:--|
| `ISH` / `OSH` / `SY` | Inner / Outer / full system | All accesses |
| `ISHST` / `OSHST` | Inner / Outer | Stores before against stores after |
| `ISHLD` / `OSHLD` | Inner / Outer | Loads before against loads and stores after |

`DMB ISH` is the usual choice between cores.

### 7.2 Producer and consumer

```asm
// Core 0: X1 = &data, X3 = &ready
STR   W0, [X1]        // write data
DMB   ISH
STR   W2, [X3]        // set ready = 1

// Core 1
wait:
    LDR   W2, [X3]    // read ready
    CBZ   W2, wait
    DMB   ISH
    LDR   W0, [X1]    // read data
```

In C/C++, prefer atomic release/acquire to hand-written barriers.

[⬆ Back to contents](#-table-of-contents)

---

## 8. DSB: Data Synchronization Barrier

`DSB` waits until the required earlier accesses and maintenance operations have **completed** before later instructions execute.

```asm
STR W0, [X1]
DSB SY
```

| `DMB` | `DSB` |
|:--|:--|
| Ordering | Ordering **and** completion |

**Use it for:** cache and TLB maintenance, translation or system configuration changes, and whenever work must be complete before continuing.

> [!NOTE]
> For device writes with early acknowledgement, `DSB` alone may not prove the write reached the peripheral. A read-back is often used.

Use only the scope you need: stronger barriers cost performance.

[⬆ Back to contents](#-table-of-contents)

---

## 9. ISB: Instruction Synchronization Barrier

The core may have fetched and decoded instructions under the old state. `ISB` flushes that, so later instructions run under the new one.

```asm
MSR SCTLR_EL1, X0
ISB
```

**Use it after:** changes to certain system registers or translation configuration, and at the end of instruction-cache maintenance sequences. Exception entry and return also synchronize context.

[⬆ Back to contents](#-table-of-contents)

---

## 10. Barrier comparison

| Instruction | Guarantees | Typical use |
|:--|:--|:--|
| `DMB` | Order | Shared-memory communication |
| `DSB` | Order and completion | Cache/TLB maintenance, system operations |
| `ISB` | Instruction stream sync | State changes affecting execution |

```text
DMB -> ORDERING     DSB -> COMPLETION     ISB -> INSTRUCTION STREAM
```

[⬆ Back to contents](#-table-of-contents)

---

## 11. Acquire and release

| Semantics | Rule | Used to |
|:--|:--|:--|
| Release | Earlier accesses stay before it | Publish data |
| Acquire | Later accesses stay after it | Consume data |

```c
#include <stdatomic.h>

int data = 0;
atomic_int ready = 0;

void producer(void)              // Core 0
{
    data = 100;
    atomic_store_explicit(&ready, 1, memory_order_release);
}

void consumer(void)              // Core 1
{
    while (atomic_load_explicit(&ready, memory_order_acquire) == 0)
        ;
    int value = data;            // guaranteed to be 100
    (void)value;
}
```

```text
Core 0                        Core 1
data = 100
release store  ----------->   acquire load
                              read data
```

`data` can be non-atomic because the release/acquire pair creates a **happens-before** relationship, as long as the consumer reads it only after seeing the flag.

[⬆ Back to contents](#-table-of-contents)

---

## 12. Exclusive monitors

A plain load, add and store is not atomic:

```asm
LDR W0, [X1]
ADD W0, W0, #1
STR W0, [X1]       // two cores can both write 1
```

An **exclusive monitor** tracks a reservation so a store succeeds only if nothing has interfered.

```text
exclusive load -> modify -> exclusive store --success--> done
      ^                            |
      +----------- failure --------+
```

A store-exclusive can fail for reasons other than a conflicting write, so always check the status.

[⬆ Back to contents](#-table-of-contents)

---

## 13. LDXR and STXR

```asm
LDXR W0, [X1]        // load and set reservation
STXR W2, W3, [X1]    // try to store W3; status in W2
```

`W2 = 0` means success, `1` means failure. The status register is an ordinary register and must differ from the data and address registers.

### 13.1 Atomic increment

```asm
retry:
    LDXR  W0, [X1]
    ADD   W0, W0, #1
    STXR  W2, W0, [X1]
    CBNZ  W2, retry
```

### 13.2 Two cores racing

| Step | Core 0 | Core 1 |
|:--:|:--|:--|
| 1 | `LDXR` reads 0 | `LDXR` reads 0 |
| 2 | adds 1 | adds 1 |
| 3 | `STXR` succeeds | |
| 4 | | `STXR` fails |
| 5 | | retries: reads 1, stores 2 |

Final value: **2**.

### 13.3 Rules

- Use matching addresses and access sizes.
- The reservation can be lost at any time: always retry.
- Keep the sequence short.
- Byte, halfword, word and doubleword forms exist.

[⬆ Back to contents](#-table-of-contents)

---

## 14. LDAXR and STLXR

| Instruction | Exclusive | Ordering |
|:--|:--|:--|
| `LDXR` | Load | None |
| `LDAXR` | Load | Acquire |
| `STXR` | Store | None |
| `STLXR` | Store | Release |

```asm
retry:
    LDAXR W0, [X1]
    ADD   W0, W0, #1
    STLXR W2, W0, [X1]
    CBNZ  W2, retry
```

Acquire plus release is not the same as a full barrier in every direction. Choose what the protocol needs.

[⬆ Back to contents](#-table-of-contents)

---

## 15. Compare-and-swap

```text
atomically:
    if (*address == expected) { *address = desired; success }
    else                      { failure }
```

Used for lock-free structures, counters, state machines and locks. To take a lock: `CAS(lock, 0, 1)`.

### 15.1 With exclusives

`X1` = address, `W2` = expected, `W4` = desired.

```asm
retry:
    LDXR  W0, [X1]
    CMP   W0, W2
    B.NE  failed
    STXR  W3, W4, [X1]
    CBNZ  W3, retry
    B     done            // success
failed:
    CLREX                 // drop the reservation
done:
```

Production code also defines return values and ordering.

[⬆ Back to contents](#-table-of-contents)

---

## 16. Large System Extensions

Armv8.1 **LSE** adds single-instruction atomics: `LDADD`, `LDCLR`, `LDEOR`, `LDSET`, `SWP`, `CAS`.

```asm
LDADD W0, W1, [X2]    // [X2] += W0, old value in W1
CAS   W0, W1, [X2]    // if [X2] == W0 then [X2] = W1; W0 = old value
```

### 16.1 Ordering suffixes

| Suffix | Semantics | Example |
|:--|:--|:--|
| none | No ordering | `LDADD` |
| `A` | Acquire | `LDADDA` |
| `L` | Release | `LDADDL` |
| `AL` | Both | `LDADDAL` |

### 16.2 LSE vs exclusives

| `LDXR`/`STXR` | LSE |
|:--|:--|
| Software retry loop | One instruction |
| All Armv8-A | Armv8.1 and later |

Software must check that the CPU supports LSE. Linux detects it at boot, and compilers can target it (`-march=armv8.1-a`) or select at run time (`-moutline-atomics`).

[⬆ Back to contents](#-table-of-contents)

---

## 17. Spinlocks

A spinlock lets one context into a critical section while others loop.

```text
Core 0: acquire --> critical section --> release
Core 1: acquire --> spin ... --------------------> acquired
```

Use it when the section is very short and sleeping is costly or forbidden. A long hold wastes other CPUs' time.

```cpp
#include <atomic>

std::atomic<int> lock{0};

void acquire_lock()
{
    while (lock.exchange(1, std::memory_order_acquire) != 0) {
        // spin
    }
}

void release_lock()
{
    lock.store(0, std::memory_order_release);
}
```

Acquire keeps the critical section from moving above the lock, and release keeps it from moving below the unlock. This is conceptual: use native lock primitives in real code.

[⬆ Back to contents](#-table-of-contents)

---

## 18. Memory ordering in Linux

| Primitive | Purpose |
|:--|:--|
| `smp_mb()` / `smp_rmb()` / `smp_wmb()` | Full / read / write barrier between CPUs |
| `smp_store_release()` / `smp_load_acquire()` | Publish / consume |
| `READ_ONCE()` / `WRITE_ONCE()` | Stop the compiler merging, repeating or tearing an access |
| `atomic_t` | Atomic integers |
| `spin_lock()` / `spin_unlock()` | Spinlock |
| `mutex_lock()` / `mutex_unlock()` | Sleeping lock |

```c
/* producer */                      /* consumer */
data = 100;                         if (smp_load_acquire(&ready))
smp_store_release(&ready, 1);           use(data);
```

`READ_ONCE`/`WRITE_ONCE` alone do not create release/acquire ordering.

```c
#include <linux/spinlock.h>

static DEFINE_SPINLOCK(my_lock);

void update_shared_data(void)
{
    spin_lock(&my_lock);
    /* critical section */
    spin_unlock(&my_lock);
}
```

If an interrupt handler also takes the lock, use `spin_lock_irqsave()`. If the code may sleep, use a mutex.

[⬆ Back to contents](#-table-of-contents)

---

## 19. Memory ordering and DMA

A DMA device is a separate agent reading and writing memory.

### 19.1 Publishing a descriptor

```c
desc->address = buffer_address;
desc->length  = 1500;
dma_wmb();                 /* fields visible before ownership */
desc->status  = READY;
```

Without the barrier the device could see `READY` with stale fields.

### 19.2 Reading a completion

```c
if (desc->status == DONE) {
    dma_rmb();             /* read the rest only after status */
    len = desc->length;
}
```

`dma_wmb()` and `dma_rmb()` are for coherent DMA memory. To kick the device through a register, use `writel()`, which includes the needed ordering (`writel_relaxed()` does not).

### 19.3 Cache coherency

A non-coherent device may read stale RAM, or the CPU may read stale cache lines. Use the DMA API: `dma_map_single()`, `dma_unmap_single()`, `dma_sync_single_for_device()`, `dma_sync_single_for_cpu()`.

> [!IMPORTANT]
> A `DMB` does **not** clean or invalidate caches. Ordering and coherency are separate problems.

[⬆ Back to contents](#-table-of-contents)

---

## 20. Practical examples

### 20.1 Producer and consumer (C++)

```cpp
#include <atomic>
#include <thread>
#include <iostream>

int data = 0;
std::atomic<bool> ready{false};

void producer()
{
    data = 100;
    ready.store(true, std::memory_order_release);
}

void consumer()
{
    while (!ready.load(std::memory_order_acquire)) {}
    std::cout << data << std::endl;      // 100
}

int main()
{
    std::thread t1(producer), t2(consumer);
    t1.join();
    t2.join();
}
```

### 20.2 Atomic counter

```cpp
#include <atomic>
#include <thread>
#include <iostream>

std::atomic<int> counter{0};

void increment()
{
    for (int i = 0; i < 100000; i++)
        counter.fetch_add(1, std::memory_order_relaxed);
}

int main()
{
    std::thread t1(increment), t2(increment);
    t1.join();
    t2.join();
    std::cout << counter.load() << std::endl;   // 200000
}
```

`relaxed` gives atomicity without extra ordering, which is enough when the counter is the only shared data.

### 20.3 Atomic flag lock

```cpp
#include <atomic>

std::atomic_flag lock = ATOMIC_FLAG_INIT;

void acquire() { while (lock.test_and_set(std::memory_order_acquire)) {} }
void release() { lock.clear(std::memory_order_release); }
```

Real code must also consider fairness, interrupts and scheduling.

[⬆ Back to contents](#-table-of-contents)

---

## 21. Summary

| Concept | Main idea |
|:--|:--|
| Weak memory model | Observed order may differ from program order |
| Shareability | Which observers are covered |
| `DMB` / `DSB` / `ISB` | Order / complete / resynchronize |
| Release / acquire | Publish / consume |
| Exclusive monitor | Tracks reservations |
| `LDXR`/`STXR` | Exclusive pair, retry on failure |
| `LDAXR`/`STLXR` | The same with acquire/release |
| LSE | Dedicated atomics |
| Spinlock | Spins until acquired |
| DMA barriers | Order DMA-visible accesses |

[⬆ Back to contents](#-table-of-contents)

---

## 22. Interview questions

<details><summary><b>1.</b> What is a weak memory model?</summary>

One where accesses may be observed out of program order unless synchronization orders them.
</details>
<details><summary><b>2.</b> Why does Arm use one?</summary>

It allows buffering and reordering for performance.
</details>
<details><summary><b>3.</b> Compiler vs CPU reordering?</summary>

At code generation vs during hardware execution and in the memory system.
</details>
<details><summary><b>4.</b> DMB vs DSB vs ISB?</summary>

Ordering, completion, instruction stream synchronization.
</details>
<details><summary><b>5.</b> Does DMB clean or invalidate caches?</summary>

No.
</details>
<details><summary><b>6.</b> What is acquire/release ordering?</summary>

Release keeps earlier accesses before publication; acquire keeps later ones after consumption.
</details>
<details><summary><b>7.</b> What is an exclusive monitor?</summary>

Hardware that tracks an exclusive reservation for atomic sequences.
</details>
<details><summary><b>8.</b> LDXR vs STXR?</summary>

Exclusive load that reserves, and exclusive store that reports success.
</details>
<details><summary><b>9.</b> What does STXR return?</summary>

A status in a register: 0 success, non-zero failure.
</details>
<details><summary><b>10.</b> LDXR vs LDAXR?</summary>

LDAXR adds acquire semantics.
</details>
<details><summary><b>11.</b> STXR vs STLXR?</summary>

STLXR adds release semantics.
</details>
<details><summary><b>12.</b> What is LSE?</summary>

Armv8.1 dedicated atomics such as LDADD and CAS.
</details>
<details><summary><b>13.</b> Why are atomics important in multicore systems?</summary>

They allow safe updates of shared data without lost writes.
</details>
<details><summary><b>14.</b> Spinlock vs mutex?</summary>

Busy-waits vs sleeps.
</details>
<details><summary><b>15.</b> Is volatile enough between two cores?</summary>

No. It gives neither atomicity nor inter-thread ordering.
</details>
<details><summary><b>16.</b> Why is DMA synchronization different?</summary>

The device is an independent master, so you need DMA mapping, coherency handling and ordering.
</details>

[⬆ Back to contents](#-table-of-contents)

---

## 23. What comes next?

**Part 8: TrustZone and Security Architecture**

| Theme | Topics |
|:--|:--|
| Model | Secure and Normal worlds, security states, Secure Monitor, EL3, `SMC` |
| Protection | Secure memory and peripherals, secure interrupts, GIC security groups |
| Software | Secure boot, chain of trust, TF-A, OP-TEE, Trusted Applications, embedded Linux and automotive examples |

[⬆ Back to contents](#-table-of-contents)

---

## 24. References

1. [Arm Architecture Reference Manual for A-profile architecture](https://developer.arm.com/documentation/ddi0487/latest/)
2. [Arm Cortex-A Programmer's Guide](https://developer.arm.com/documentation/den0024/latest/)
3. [Linux Kernel: Memory Barriers](https://docs.kernel.org/core-api/wrappers/memory-barriers.html)
4. [Linux Kernel: DMA API](https://docs.kernel.org/core-api/dma-api.html)
5. [Linux Kernel: Locking](https://docs.kernel.org/locking/index.html)

[⬆ Back to contents](#-table-of-contents)
