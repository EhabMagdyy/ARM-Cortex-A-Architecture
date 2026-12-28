# Cortex-A Architecture — Part 4: Cache Architecture and Memory System

> **Study notes · Arm Cortex-A · Part 4 of 10**
>
> How caches hide slow DRAM, how multiple cores and DMA engines stay consistent, and when software has to step in.
>
> **Central idea:** A cache keeps copies of memory close to the CPU. Copies make the system fast, and keeping them consistent is where the difficulty lies.

## ⚡ One-page summary

| Idea | Remember |
|:--|:--|
| Locality | Temporal (reuse soon) and spatial (use neighbors) |
| Cache line | Unit of transfer, commonly 64 bytes |
| Set-associative | One set, any way within it |
| Write-back | Write the cache now, memory later (dirty line) |
| Coherency vs consistency | One location vs ordering across locations |
| Coherency is not atomicity | `x++` on shared data still needs atomics or locks |
| Clean / Invalidate | Push dirty data out / discard the cached copy |
| Non-coherent DMA | TX: clean. RX: maintain before, invalidate after |
| `DMB` / `DSB` / `ISB` | Order / complete / resynchronize instructions |
| TLB vs cache | Translations vs data and instructions |

---

## 📚 Table of contents

**🧭 Part A: Why caches exist**

- [1. Introduction](#1-introduction)
- [2. Why do we need cache memory?](#2-why-do-we-need-cache-memory)
- [3. Memory hierarchy](#3-memory-hierarchy)

**🧩 Part B: How caches are built**

- [4. Cache levels: L1, L2 and L3](#4-cache-levels-l1-l2-and-l3)
- [5. Cache lines](#5-cache-lines)
- [6. Cache organization](#6-cache-organization)
- [7. Cache hit and cache miss](#7-cache-hit-and-cache-miss)
- [8. Write policies](#8-write-policies)
- [9. Replacement policies](#9-replacement-policies)
- [10. Instruction cache vs data cache](#10-instruction-cache-vs-data-cache)

**🔗 Part C: Coherency**

- [11. Cache coherency](#11-cache-coherency)
- [12. MESI and MOESI](#12-mesi-and-moesi)
- [13. Coherency in multicore Cortex-A](#13-coherency-in-multicore-cortex-a)

**🛠️ Part D: Software responsibilities**

- [14. Cache maintenance](#14-cache-maintenance)
- [15. DMA and coherency](#15-dma-and-coherency)
- [16. Memory barriers](#16-memory-barriers)
- [17. Shareability and memory attributes](#17-shareability-and-memory-attributes)
- [18. Caches and the Linux kernel](#18-caches-and-the-linux-kernel)

**📝 Part E: Review**

- [19. Cache vs TLB](#19-cache-vs-tlb)
- [20. Practical examples](#20-practical-examples)
- [21. Summary](#21-summary)
- [22. Interview questions](#22-interview-questions)
- [23. What comes next?](#23-what-comes-next)
- [24. References](#24-references)

---

## 1. Introduction

Part 3 showed how the MMU translates and protects addresses. The next problem: **DRAM is much slower than the CPU.** If every access went to DRAM, the core would spend much of its time waiting.

A **cache** is a small, fast memory holding copies of recently or frequently used data and instructions.

```text
CPU core --> L1 --miss--> L2 --miss--> L3 --miss--> DRAM
```

Implementations differ: some have only L1 and L2, L2 may be private or shared, and interconnects vary between SoCs.

[⬆ Back to contents](#-table-of-contents)

---

## 2. Why do we need cache memory?

### 2.1 The speed gap

At 2 GHz, one cycle is 0.5 ns. A DRAM access can take tens to hundreds of nanoseconds, which is many cycles. The exact figure depends on the processor, memory controller, DRAM and load.

### 2.2 A loop with and without cache

```c
for (int i = 0; i < 1000; i++) {
    sum += array[i];
}
```

Without a cache, every element costs a DRAM access. With one, the first access brings in a whole line, so the neighbors are already there.

```text
| array[0] | array[1] | array[2] | array[3] | ...   <- one cache line
```

### 2.3 Locality of reference

| Locality | Meaning | Example |
|:--|:--|:--|
| Temporal | Data used now is likely to be used again soon | A loop counter |
| Spatial | Nearby addresses are likely to be used soon | Array traversal |

[⬆ Back to contents](#-table-of-contents)

---

## 3. Memory hierarchy

| Level | Speed | Capacity | Where |
|:--|:--|:--|:--|
| Registers | Fastest | Very small | Inside the core |
| L1 cache | Extremely fast | Small | Per core |
| L2 cache | Very fast | Larger | Core or cluster |
| L3 cache | Slower than L1/L2 | Larger still | Often shared |
| DRAM | Much slower | Large | External |
| SSD / storage | Slowest | Very large | External |

### 3.1 Registers are not caches

| Registers | Caches |
|:--|:--|
| Named explicitly by instructions | Hold copies of memory automatically |
| Hold operands and results | Managed by hardware |
| Visible to the compiler | Mostly transparent to application code |

[⬆ Back to contents](#-table-of-contents)

---

## 4. Cache levels: L1, L2 and L3

### 4.1 L1

The closest, smallest and fastest level, usually split into an instruction cache and a data cache (**Harvard-style** organization), so fetches and data accesses can happen at the same time.

```text
              CPU core
             /        \
      +---------+  +---------+
      | L1 I$   |  | L1 D$   |
      +---------+  +---------+
```

### 4.2 L2 and L3

```text
   +-----------+        +-----------+
   |  Core 0   |        |  Core 1   |
   | L1 I / D  |        | L1 I / D  |
   +-----+-----+        +-----+-----+
         |                    |
   +-----+-----+        +-----+-----+
   |    L2     |        |    L2     |
   +-----+-----+        +-----+-----+
         +---------+----------+
                   |
            +------+------+
            |     L3      |
            +------+------+
                   |
                 DRAM
```

L2 is larger and slower than L1. Depending on the design it is private or shared. L3, where present, is usually shared. Not every Cortex-A has one.

### 4.3 Private vs shared

A **private** cache serves one core; a **shared** cache serves several. Private caches mean different cores can hold copies of the same location (see [Section 11](#11-cache-coherency)).

[⬆ Back to contents](#-table-of-contents)

---

## 5. Cache lines

A **cache line** is the block of contiguous bytes that the cache allocates and transfers.

### 5.1 Size

With 64-byte lines, accessing any byte in `0x1000`–`0x103F` can bring in that whole block. 64 bytes is common but not universal.

### 5.2 Why a whole line?

Spatial locality. A 16-element `int` array (16 × 4 = 64 bytes), suitably aligned, fits in one line: one miss, then hits.

### 5.3 Alignment

Lines are aligned to their size:

```text
0x1000-0x103F | 0x1040-0x107F | 0x1080-0x10BF
```

> [!IMPORTANT]
> Maintenance works on whole lines, including every line that only partly overlaps your buffer. This matters greatly for DMA.

[⬆ Back to contents](#-table-of-contents)

---

## 6. Cache organization

| Organization | A memory block can go | Trade-off |
|:--|:--|:--|
| Direct-mapped | In exactly one line | Simple and fast, but many conflicts |
| Fully associative | In any line | Flexible, but expensive lookup |
| Set-associative | In any way of one set | Balanced, widely used |

### 6.1 Direct-mapped (4 lines)

```text
Block 0 -> line 0     Block 2 -> line 2     Block 4 -> line 0  (conflicts with 0)
Block 1 -> line 1     Block 3 -> line 3
```

### 6.2 4-way set-associative

```text
         Way 0    Way 1    Way 2    Way 3
Set 0  [      ] [      ] [      ] [      ]
Set 1  [      ] [      ] [      ] [      ]
Set 2  [      ] [      ] [      ] [      ]
```

### 6.3 How an address is split

Example: 32 KB, 4-way, 64-byte lines gives 32768 / (4 × 64) = **128 sets**.

```text
+--------------------+--------------+---------------+
|        tag         | index 7 bits | offset 6 bits |
+--------------------+--------------+---------------+
                       selects set    byte in line
```

The tags in the selected set are compared to find a hit.

[⬆ Back to contents](#-table-of-contents)

---

## 7. Cache hit and cache miss

```text
Address --> lookup --> found ------> HIT:  return data
                   \-> not found --> MISS: ask next level, fill line, return data
```

### 7.1 Three kinds of miss

| Miss | Cause |
|:--|:--|
| Compulsory (cold) | First access to a block |
| Capacity | Working set is larger than the cache |
| Conflict | Too many blocks compete for one set |

### 7.2 Hit rate

```text
Hit rate = hits / accesses × 100      e.g. 900 / 1000 = 90 %
```

Hit rate alone does not determine performance, because each level has a different latency.

### 7.3 Average memory access time (AMAT)

```text
AMAT = L1 hit time + L1 miss rate × L1 miss penalty
     = 1 ns + 0.05 × 10 ns
     = 1.5 ns
```

The L1 miss penalty can itself be expanded: L2 hit time + L2 miss rate × L2 miss penalty.

[⬆ Back to contents](#-table-of-contents)

---

## 8. Write policies

| Feature | Write-through | Write-back |
|:--|:--|:--|
| A write updates | Cache and next level | Cache only, for now |
| Dirty bit | Not normally needed | Used |
| Memory traffic | Higher | Lower |
| Complexity | Lower | Higher |

Write buffers stop the core from waiting on every lower-level write.

### 8.1 Dirty lines

A dirty line has been modified but not yet written to the level below.

```text
CPU writes counter = 20
  cache: 20 (dirty)     DRAM: 10 (old)
later eviction or clean
  cache: 20 (clean)     DRAM: 20
```

Actual policies depend on the implementation and memory attributes.

[⬆ Back to contents](#-table-of-contents)

---

## 9. Replacement policies

When a set is full, one line must be evicted.

| Policy | Victim |
|:--|:--|
| LRU | Least recently used |
| FIFO | Oldest inserted |
| Random | Pseudo-random choice |

Real processors often use approximations. Do not assume exact LRU.

[⬆ Back to contents](#-table-of-contents)

---

## 10. Instruction cache vs data cache

The **I-cache** holds fetched instructions and the **D-cache** holds data. Separate paths reduce contention.

### 10.1 Self-modifying code

If software writes new instructions, they may sit in the D-cache while the I-cache still holds old ones. The two are not necessarily coherent with each other.

```asm
DC  CVAU, X0     // clean D-cache line to Point of Unification
DSB ISH
IC  IVAU, X0     // invalidate I-cache line
DSB ISH
ISB
```

For a range, repeat the `DC` and `IC` steps for every line, keeping the barriers around each loop. Other cores also need a context synchronization before running the new code. In user space, use `__builtin___clear_cache()`.

This matters for JIT compilers, dynamic code generation, bootloaders and firmware updates.

[⬆ Back to contents](#-table-of-contents)

---

## 11. Cache coherency

### 11.1 The problem

```text
Both cores read shared_counter = 10 into their L1 caches.
Core 0 writes 20.
Without coherency, Core 1 keeps reading its stale 10.
```

### 11.2 The solution

Coherency hardware invalidates or updates other copies as the protocol requires:

```text
Core 0 modifies line --> interconnect --> Core 1 copy invalidated
                                          Core 1's next read gets new data
```

### 11.3 Coherency vs consistency

| Cache coherency | Memory consistency |
|:--|:--|
| Writes to the **same** location | Ordering across **different** locations |
| Keeps cached copies in agreement | Defines which reorderings observers may see |

A coherent system can still observe operations in different orders, which is why barriers and synchronization exist.

[⬆ Back to contents](#-table-of-contents)

---

## 12. MESI and MOESI

These protocols are useful mental models. A given Cortex-A may use a different or implementation-specific scheme.

### 12.1 States

| State | Meaning | Dirty? |
|:--|:--|:--:|
| **M** Modified | Only copy, modified | Yes |
| **O** Owned (MOESI only) | Dirty, others may hold shared copies; this cache supplies the data | Yes |
| **E** Exclusive | Only copy, clean | No |
| **S** Shared | Possibly several copies | No in MESI |
| **I** Invalid | Not usable | — |

### 12.2 Example: writing a shared line

```text
              Core 0    Core 1
Both read       S         S
Core 0 writes   M         I
```

**Owned** avoids having to write dirty data to memory just because another core wants to read it.

### 12.3 Why you should care

They explain invalidations, core-to-core transfers, coherency traffic and false sharing. You do not implement them yourself.

[⬆ Back to contents](#-table-of-contents)

---

## 13. Coherency in multicore Cortex-A

### 13.1 Coherent interconnect

Arm's coherent interconnect protocols include **AMBA ACE** and **CHI**. Plain AXI on its own does not provide hardware coherency.

```text
   Core 0 (L1)        Core 1 (L1)
        |                  |
   +----+------------------+----+
   |   Coherent interconnect    |---- Shared L2 / L3
   +-------------+--------------+
                 |
          Memory controller ---- DRAM
```

### 13.2 Coherency does not replace synchronization

```c
// Core 0 and Core 1 both run:
shared_counter++;
```

Both can read the same old value, so one update is lost. You still need atomics, locks and correct memory ordering.

### 13.3 False sharing

```c
struct Counters {
    int core0_counter;   // written by Core 0
    int core1_counter;   // written by Core 1
};
```

The variables are independent, but they share a line, so the line bounces between cores and performance drops. Fixes:

```c
struct Counters {
    _Alignas(64) int core0_counter;
    _Alignas(64) int core1_counter;
};
```

Per-core data and fewer shared writes also help.

[⬆ Back to contents](#-table-of-contents)

---

## 14. Cache maintenance

### 14.1 The three operations

| Operation | Effect |
|:--|:--|
| Clean | Write dirty data to a given point; line may stay valid |
| Invalidate | Discard the line; next access refetches |
| Clean and invalidate | Both, in that order |

> [!WARNING]
> Invalidating a dirty line without preserving it can lose data.

### 14.2 AArch64 instructions

| Instruction | Effect |
|:--|:--|
| `DC CVAC` | Clean by VA to Point of Coherency |
| `DC CIVAC` | Clean and invalidate by VA to PoC |
| `DC IVAC` | Invalidate by VA to PoC (not available at EL0) |
| `DC CVAU` | Clean by VA to Point of Unification |
| `IC IVAU` | Invalidate instruction cache by VA to PoU |

- **Point of Coherency (PoC):** where all observers, including relevant agents beyond the cores, see the same copy.
- **Point of Unification (PoU):** where instruction fetches, data accesses and table walks see the same copy.

### 14.3 When it is needed

Non-coherent DMA and devices, self-modifying code, firmware updates, buffers shared with other processors, and some mapping changes.

[⬆ Back to contents](#-table-of-contents)

---

## 15. DMA and coherency

A DMA engine moves data between memory and a device without the CPU copying it. Unless it sits on a coherent path, it does **not** see the CPU caches.

### 15.1 CPU to device (transmit)

```text
CPU writes AA BB    cache: AA BB (dirty)    DRAM: 00 00
DMA reads DRAM      --> sends 00 00   ✗

Fix: CPU writes --> CLEAN --> start DMA
```

### 15.2 Device to CPU (receive)

```text
DMA writes DRAM     DRAM: AA BB     cache: 00 00 (stale)
CPU reads           --> gets 00 00   ✗
```

Fix:

1. Clean and invalidate (or invalidate) the buffer **before** DMA, so no dirty line can be evicted over the new data.
2. Start DMA. The CPU does not touch the buffer.
3. Wait for completion.
4. Invalidate **again** before reading, because speculative prefetch may have refilled lines.

### 15.3 Summary

| Direction | Risk | Maintenance |
|:--|:--|:--|
| Transmit | DMA reads old data | Clean before |
| Receive | CPU reads stale data, or eviction overwrites DMA data | Maintain before, invalidate after |
| Bidirectional | Both | Clean and invalidate before, invalidate after |

Keep DMA buffers aligned to, and sized in multiples of, the cache line, so they share no line with unrelated data.

### 15.4 Hardware-coherent DMA

Some SoCs provide coherent DMA paths. Not every device or path is coherent, it must be configured correctly, and ordering rules still apply.

### 15.5 Linux DMA API

Drivers should use the API instead of issuing cache instructions.

| API | Purpose |
|:--|:--|
| `dma_alloc_coherent()` | Allocate memory for coherent access |
| `dma_map_single()` / `dma_unmap_single()` | Map / unmap a streaming buffer |
| `dma_sync_single_for_device()` | Hand the buffer to the device |
| `dma_sync_single_for_cpu()` | Hand it back to the CPU |

```c
dma_addr_t dma_addr;

dma_addr = dma_map_single(dev, buffer, size, DMA_TO_DEVICE);
if (dma_mapping_error(dev, dma_addr))
    return -ENOMEM;

/* program the DMA controller with dma_addr, wait for completion */

dma_unmap_single(dev, dma_addr, size, DMA_TO_DEVICE);
```

For receive, use `DMA_FROM_DEVICE`. The DMA address need not equal the virtual or physical address, and an IOMMU may translate it.

[⬆ Back to contents](#-table-of-contents)

---

## 16. Memory barriers

Arm has a **weakly ordered** memory model: other observers may see accesses in a different order from the source code.

### 16.1 The classic problem

```c
data = 100;
flag = 1;     // another core may see this before data
```

Both sides need ordering:

```asm
// Producer                     // Consumer
STR  W0, [X1]   // data         LDR  W2, [X3]   // flag
DMB  ISH                        // (branch back until flag is set)
STR  W2, [X3]   // flag         DMB  ISH
                                LDR  W0, [X1]   // data
```

`STLR` (store-release) and `LDAR` (load-acquire) express the same pattern.

> [!IMPORTANT]
> In C/C++, use atomics or locks. A barrier alone does not make ordinary shared variables race-free.

### 16.2 The three barriers

| Barrier | What it guarantees | Typical use |
|:--|:--|:--|
| `DMB` | **Orders** memory accesses; need not wait for completion | Sharing data between observers |
| `DSB` | Waits for required earlier operations to **complete** | Cache/TLB maintenance, some system changes |
| `ISB` | Later instructions are refetched with the **new state** | After system register or code changes |

### 16.3 Scopes

| Scope | Domain |
|:--|:--|
| `NSH` | Non-shareable (this core) |
| `ISH` | Inner Shareable |
| `OSH` | Outer Shareable |
| `SY` | Full system |

Match the scope to the observers: `ISH` is typical between cores, while devices may need a wider one. `ISB` takes no shareability scope.

[⬆ Back to contents](#-table-of-contents)

---

## 17. Shareability and memory attributes

Page-table descriptors set memory type, cacheability, shareability and permissions.

| Shareability | Meaning |
|:--|:--|
| Non-shareable | Not designated as shared |
| Inner Shareable | Typically the cores and coherent clusters |
| Outer Shareable | A wider, SoC-defined domain |

| Mapping type | Use |
|:--|:--|
| Normal cacheable | RAM and code |
| Normal non-cacheable | RAM that should bypass data caching |
| Device | Peripheral registers |

> [!IMPORTANT]
> Marking memory shareable does not make a non-coherent DMA controller coherent.

[⬆ Back to contents](#-table-of-contents)

---

## 18. Caches and the Linux kernel

Applications rarely manage caches. You will meet cache management in device and DMA drivers, allocators, architecture code, JITs and hypervisors.

- Never assume `CPU virtual address == DMA address`.
- Never assume a device is coherent. Use the DMA API.
- The kernel's architecture code handles cache and TLB maintenance, barriers and SMP synchronization.
- When executable memory changes, the kernel must make the instruction side see it.

**Automotive example:** an ECU with Ethernet, CAN, camera and DMA engines shares memory among many agents. Wrong coherency handling shows up as stale sensor data, corrupted buffers, broken camera frames and races.

[⬆ Back to contents](#-table-of-contents)

---

## 19. Cache vs TLB

| Feature | TLB | CPU cache |
|:--|:--|:--|
| Stores | Address translations | Data and instructions |
| Speeds up | Translation | Memory access |
| On a miss | Table walk | Fetch from the next level |
| Maintenance | Invalidate | Clean / invalidate |

```text
CPU --> VA --> TLB --> PA --> L1 --> L2/L3 --> DRAM
```

This shows logical roles. Real pipelines can overlap translation and cache lookup.

[⬆ Back to contents](#-table-of-contents)

---

## 20. Practical examples

### 20.1 Sequential vs random access

```c
for (int i = 0; i < SIZE; i++) sum += array[i];                 // cache-friendly
for (int i = 0; i < SIZE; i++) sum += array[random_index(i)];   // poor locality
```

### 20.2 A shared counter

`volatile` does **not** make `counter++` atomic. Use C11 atomics:

```c
#include <stdatomic.h>

atomic_int shared_counter = 0;

atomic_fetch_add(&shared_counter, 1);   // safe from any core
```

### 20.3 DMA transmission

```text
Prepare packet --> DMA map/sync --> DMA reads memory --> Ethernet
```

### 20.4 JIT code

```text
Generate code --> clean D-cache --> invalidate I-cache --> ISB --> execute
```

The `DSB` steps are shown in [Section 10](#10-instruction-cache-vs-data-cache).

[⬆ Back to contents](#-table-of-contents)

---

## 21. Summary

| Concept | Meaning |
|:--|:--|
| Cache line | Unit of allocation and transfer |
| Hit / miss | Block present / absent |
| Write-through / write-back | Propagate now / later |
| Dirty line | Modified, not yet propagated |
| Coherency | Cached copies agree |
| False sharing | Independent variables in one line |
| Clean / invalidate | Write out / discard |
| `DMB` / `DSB` / `ISB` | Order / complete / resynchronize |

### Final mental model

```text
   +---------+          +---------+
   | Core 0  |          | Core 1  |
   | L1 I/D  |          | L1 I/D  |
   +----+----+          +----+----+
        |                    |
   +----+--------------------+----+
   |    Coherent interconnect     |---- shared L2 / L3
   +--------------+---------------+
                  |
                DRAM <---- non-coherent DMA <---- peripheral
```

[⬆ Back to contents](#-table-of-contents)

---

## 22. Interview questions

Answer aloud first, then open each block.

<details><summary><b>1.</b> Why do we need cache memory?</summary>

To hide the large latency gap between CPU and DRAM.
</details>
<details><summary><b>2.</b> Temporal vs spatial locality?</summary>

Reusing the same data soon vs using nearby data soon.
</details>
<details><summary><b>3.</b> L1 vs L2 vs L3?</summary>

Increasing size and latency; L1 is per core, L3 is often shared and optional.
</details>
<details><summary><b>4.</b> Why separate instruction and data caches?</summary>

So fetches and data accesses proceed in parallel.
</details>
<details><summary><b>5.</b> What is a cache line?</summary>

The aligned block of bytes that is allocated and transferred.
</details>
<details><summary><b>6.</b> Direct-mapped vs set-associative?</summary>

One possible line vs any way within one set.
</details>
<details><summary><b>7.</b> Hit vs miss?</summary>

The block is, or is not, present in the cache.
</details>
<details><summary><b>8.</b> Compulsory, capacity and conflict misses?</summary>

First access; cache too small; too many blocks mapping to one set.
</details>
<details><summary><b>9.</b> Write-through vs write-back?</summary>

Write the next level immediately vs on eviction or clean.
</details>
<details><summary><b>10.</b> What is a dirty line?</summary>

A modified line not yet written to the level below.
</details>
<details><summary><b>11.</b> What is cache coherency?</summary>

Keeping cached copies of a location in agreement.
</details>
<details><summary><b>12.</b> Coherency vs consistency?</summary>

One location vs the ordering across locations.
</details>
<details><summary><b>13.</b> Explain MESI and MOESI.</summary>

Modified, Exclusive, Shared, Invalid; MOESI adds Owned, a dirty line that may be shared.
</details>
<details><summary><b>14.</b> Does coherency remove the need for mutexes and atomics?</summary>

No. It does not make read-modify-write atomic.
</details>
<details><summary><b>15.</b> What is false sharing?</summary>

Cores writing different variables in the same line.
</details>
<details><summary><b>16.</b> Clean vs invalidate?</summary>

Clean writes dirty data out; invalidate discards the copy.
</details>
<details><summary><b>17.</b> Why does DMA cause coherency problems?</summary>

A non-coherent device accesses memory without seeing CPU caches.
</details>
<details><summary><b>18.</b> How do you handle TX and RX?</summary>

TX: clean before. RX: maintain before and invalidate after. In Linux, use the DMA API.
</details>
<details><summary><b>19.</b> DMB vs DSB vs ISB?</summary>

Ordering, completion, instruction resynchronization.
</details>
<details><summary><b>20.</b> TLB vs CPU cache?</summary>

Caches translations vs caches memory contents.
</details>

[⬆ Back to contents](#-table-of-contents)

---

## 23. What comes next?

**Part 5: Multicore Architecture**

| Theme | Topics |
|:--|:--|
| System | Multicore Cortex-A, SMP vs AMP, private vs shared resources, clusters and interconnects |
| Bring-up | CPU boot, secondary cores, inter-processor interrupts |
| Software | Affinity and scheduling, spinlocks, mutexes, atomics |
| Correctness and speed | Race conditions, memory ordering, coherency, false sharing, Linux and embedded examples |

[⬆ Back to contents](#-table-of-contents)

---

## 24. References

1. [Arm Architecture Reference Manual for A-profile architecture](https://developer.arm.com/documentation/ddi0487/latest/)
2. [Arm Cortex-A Programmer's Guide](https://developer.arm.com/documentation/den0024/latest/)
3. [Arm Community: Architectures and Processors blog](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog)
4. [Linux Kernel: DMA API HOWTO](https://docs.kernel.org/core-api/dma-api-howto.html)
5. [Linux Kernel: Memory Barriers](https://docs.kernel.org/core-api/wrappers/memory-barriers.html)

[⬆ Back to contents](#-table-of-contents)
