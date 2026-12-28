# Cortex-A Architecture — Part 3: MMU and Virtual Memory

> **Study notes · Arm Cortex-A · Part 3 of 10**
>
> How Cortex-A translates virtual addresses to physical addresses, how the MMU enforces permissions, and how operating systems isolate processes.
>
> **Central idea:** Every process can have its own virtual address space. The MMU translates each address software generates and checks whether the access is permitted.

## ⚡ One-page summary

| Idea | Remember |
|:--|:--|
| VA / IPA / PA | What software uses / guest "physical" / real physical |
| MMU | Translates and checks permissions |
| TLB | Cache of recent translations |
| Page tables | Hierarchical (L0–L3), stored in memory |
| `TTBR0_EL1` / `TTBR1_EL1` | Lower (Linux: user) / upper (Linux: kernel) table base |
| `TCR_EL1` / `MAIR_EL1` / `SCTLR_EL1.M` | Translation setup / memory types / MMU enable |
| ASID | Tags TLB entries per address space |
| TLB miss vs page fault | Normal table walk vs exception |
| 4 KB page | Low 12 bits are the offset, unchanged by translation |

---

## 📚 Table of contents

**🧭 Part A: Foundations**

- [1. Introduction and learning objectives](#1-introduction-and-learning-objectives)
- [2. Why do we need virtual memory?](#2-why-do-we-need-virtual-memory)
- [3. Physical vs virtual addresses](#3-physical-vs-virtual-addresses)
- [4. What is the MMU?](#4-what-is-the-mmu)
- [5. How address translation works](#5-how-address-translation-works)
- [6. Translation regimes and stages](#6-translation-regimes-and-stages)

**🗂️ Part B: Page tables**

- [7. Translation tables](#7-translation-tables)
- [8. Translation levels](#8-translation-levels)
- [9. Page table descriptors](#9-page-table-descriptors)

**🎛️ Part C: Registers and protection**

- [10. TTBR0_EL1 and TTBR1_EL1](#10-ttbr0_el1-and-ttbr1_el1)
- [11. TCR_EL1: translation control](#11-tcr_el1-translation-control)
- [12. MAIR_EL1: memory attributes](#12-mair_el1-memory-attributes)
- [13. Memory permissions](#13-memory-permissions)

**⚙️ Part D: TLB, switching and faults**

- [14. The TLB](#14-the-tlb)
- [15. ASID](#15-asid)
- [16. Context switching](#16-context-switching)
- [17. Memory faults](#17-memory-faults)
- [18. MMU initialization](#18-mmu-initialization)
- [19. TLB maintenance and barriers](#19-tlb-maintenance-and-barriers)

**💻 Part E: Systems**

- [20. Stage-2 translation and virtualization](#20-stage-2-translation-and-virtualization)
- [21. How Linux uses virtual memory](#21-how-linux-uses-virtual-memory)
- [22. MMU vs MPU](#22-mmu-vs-mpu)
- [23. Worked translation example](#23-worked-translation-example)

**📝 Part F: Review**

- [24. Common misconceptions](#24-common-misconceptions)
- [25. Terminology and registers](#25-terminology-and-registers)
- [26. Knowledge check](#26-knowledge-check)
- [27. What comes next?](#27-what-comes-next)
- [28. References](#28-references)

---

## 1. Introduction and learning objectives

On Cortex-M you usually work with physical addresses directly:

```c
#define GPIOA_BASE  0x40020000UL
#define GPIOA_MODER (*(volatile uint32_t *)(GPIOA_BASE))
```

Accessing `0x40020000` reaches that memory-mapped peripheral. There is generally no translation.

Cortex-A runs rich operating systems (Linux, Android, QNX) with many processes, such as a browser, a music player and a network service, whose memory must be protected from one another. That is the job of **virtual memory and the MMU**.

### 1.1 Learning objectives

- Explain why virtual memory exists, and VA vs PA.
- Describe translation, translation tables, levels and descriptors.
- Explain `TTBR0_EL1`, `TTBR1_EL1`, `TCR_EL1` and `MAIR_EL1`.
- Explain permissions, the TLB, ASIDs and context switches.
- Distinguish translation faults from permission faults.
- Describe how Linux uses the MMU, and Stage-1 vs Stage-2.

[⬆ Back to contents](#-table-of-contents)

---

## 2. Why do we need virtual memory?

Without isolation, this could overwrite another application's data:

```c
// Application A: what if this address belongs to Application B?
*(uint32_t *)0x20001000 = 100;
```

Problems without virtual memory:

1. Applications interfere with each other.
2. One faulty program can crash the system.
3. Memory allocation becomes difficult.
4. Programs must know the physical layout.
5. Running many processes becomes hard.

### 2.1 The main idea

Each application gets its own virtual address space, and the MMU maps it onto physical memory.

```text
App A virtual space ──VA──> [ MMU + tables A ] ──PA──┐
                                                     ├──> RAM
App B virtual space ──VA──> [ MMU + tables B ] ──PA──┘
```

Both can use identical virtual addresses and still reach different physical memory.

### 2.2 Benefits

| Benefit | What it gives you |
|:--|:--|
| Process isolation | No access to another process unless the OS shares a mapping |
| Memory protection | Read-only, non-executable and kernel-only memory |
| Simpler programming | No need to know the RAM layout |
| Demand paging | Pages are loaded when needed |
| Shared memory | Same physical memory in several address spaces (IPC) |
| Memory-mapped files | File contents accessed with memory operations |

[⬆ Back to contents](#-table-of-contents)

---

## 3. Physical vs virtual addresses

- **Physical address:** a location in the system's physical address space (RAM, ROM, peripherals). The map depends on the SoC, for example `0x80000000` may be DDR RAM.
- **Virtual address:** what software generates when translation is enabled. The current tables decide where it goes.

### 3.1 Same VA, different PA

| Process | Virtual address | Physical address |
|:--|:--|:--|
| Application A | `0x40000000` | `0x81000000` |
| Application B | `0x40000000` | `0x82000000` |

### 3.2 Possible mappings

- One virtual page to one physical page.
- Several virtual addresses to the same physical page.
- Different virtual addresses to different physical pages.
- A virtual address with no valid mapping at all.

[⬆ Back to contents](#-table-of-contents)

---

## 4. What is the MMU?

The **Memory Management Unit** is the hardware that translates addresses and checks permissions. It also:

- Applies memory attributes.
- Supports process isolation and virtual memory.
- Supports virtualization through additional translation stages.

### 4.1 Position in the system

```text
+------------------------+
| CPU core               |
| instruction fetch,     |
| load / store           |
+-----------+------------+
            | virtual address
            v
+------------------------+
| MMU (with TLB)         |
| translate + check      |
+-----------+------------+
            | physical address
            v
+------------------------+
| Memory system          |
+------+----------+------+
       v          v
      RAM    Peripherals
```

The MMU does not store the page tables. They live in memory, and recent translations are cached in the TLB.

### 4.2 MMU vs TLB

| MMU | TLB |
|:--|:--|
| Performs translation and protection checks | Caches recent translations |
| Uses translation-table information | Avoids repeated table walks |

[⬆ Back to contents](#-table-of-contents)

---

## 5. How address translation works

```asm
LDR X0, [X1]    // X1 holds a virtual address
```

### 5.1 Translation flow

```text
CPU generates virtual address
            |
            v
      TLB lookup ---- hit -----------------+
            |                              |
           miss                            |
            v                              |
   Page-table walk in memory               |
      |             |                      |
   invalid        valid --> fill TLB ------+
      |                                    |
      v                                    v
 Translation fault                  Permission check
                                     |            |
                                  allowed       denied
                                     v            v
                               Memory access   Permission fault
```

### 5.2 Step by step (`VA = 0x0000000040001234`)

1. Check the TLB.
2. On a hit, use the cached mapping; on a miss, walk the tables.
3. Get the physical page address.
4. Combine it with the page offset.
5. Check permissions.
6. If permitted, access physical memory.

### 5.3 Pages, not bytes

Memory is mapped in pages or larger blocks. With 4 KB (`0x1000`) pages, the low 12 bits are the offset inside the page and pass through unchanged (see [Section 23](#23-worked-translation-example)).

[⬆ Back to contents](#-table-of-contents)

---

## 6. Translation regimes and stages

The translation regime depends on the Exception Level and on whether virtualization is in use.

### 6.1 Stage-1

Controlled by the OS. Linux at EL1 uses it. It defines mappings, permissions and memory attributes, through `TTBR0_EL1`, `TTBR1_EL1`, `TCR_EL1`, `MAIR_EL1` and `SCTLR_EL1`.

```text
VA --> Stage-1 --> PA     (or IPA, when Stage-2 is enabled)
```

### 6.2 Stage-2

Controlled by a hypervisor. It limits which physical memory a guest can reach.

```text
Guest VA --> Stage-1 (guest OS) --> IPA --> Stage-2 (hypervisor) --> PA
```

### 6.3 Why two stages?

In an automotive ECU running Linux and QNX as guests, each guest manages its own virtual memory, while the hypervisor's Stage-2 mappings stop Linux from reaching QNX's memory.

[⬆ Back to contents](#-table-of-contents)

---

## 7. Translation tables

The information the MMU needs is stored in **translation tables** (page tables): descriptors in memory that describe how address ranges map.

### 7.1 Why pages?

Mapping every byte individually would be hopelessly expensive, so the address space is split into pages (for example 4 KB). Each is covered by a page entry or a larger block mapping.

### 7.2 What an entry holds

- Physical (output) address.
- Access permissions and execute-never bits.
- Memory attributes and shareability.
- Access flag and other control bits.

The exact format depends on descriptor type and level.

### 7.3 Physical pages need not be contiguous

| Virtual page | Physical page |
|:--|:--|
| `0x40000000` | `0x81000000` |
| `0x40001000` | `0x81001000` |
| `0x40002000` | `0x82000000` |

[⬆ Back to contents](#-table-of-contents)

---

## 8. Translation levels

AArch64 commonly uses up to four levels, **L0 to L3**. How many are used depends on the granule size, the virtual-address size and the configuration.

### 8.1 Why multiple levels?

One flat table for a huge address space would waste memory. With a hierarchy, lower tables exist only for regions that are actually mapped.

### 8.2 The walk (4 KB granule, 48-bit VA)

```text
 63      48 47    39 38    30 29    21 20    12 11        0
+----------+--------+--------+--------+--------+-----------+
| TTBR sel |   L0   |   L1   |   L2   |   L3   |  offset   |
|          | 9 bits | 9 bits | 9 bits | 9 bits |  12 bits  |
+----------+--------+--------+--------+--------+-----------+

TTBRx --> L0 table --> L1 table --> L2 table --> L3 table --> page
```

A descriptor at an intermediate level either points to the next table or, where permitted, maps a large block.

### 8.3 Block sizes (4 KB granule)

| Level | Each entry covers | Can map directly as |
|:--:|:--:|:--|
| L0 | 512 GB | (table only in the basic configuration) |
| L1 | 1 GB | 1 GB block |
| L2 | 2 MB | 2 MB block |
| L3 | 4 KB | 4 KB page |

Blocks let the kernel map large aligned RAM regions with far fewer descriptors, saving table memory and TLB space.

### 8.4 Translation granules

AArch64 defines **4 KB, 16 KB and 64 KB** granules. Support depends on the implementation.

> [!IMPORTANT]
> Do not assume every Cortex-A system uses 4 KB pages. Linux commonly does, but 16 KB and 64 KB builds exist.

[⬆ Back to contents](#-table-of-contents)

---

## 9. Page table descriptors

| Descriptor | What it does |
|:--|:--|
| Table | Points to the next-level table |
| Block | Maps a large region directly (e.g. 2 MB at L2) |
| Page | Maps one page at the final level |
| Invalid | Not mapped: access gives a translation fault |

### 9.1 Important fields

| Field | Purpose |
|:--|:--|
| Output Address | Physical address or next-table address |
| `AttrIndx` | Selects an attribute from MAIR |
| `AP` | Access permissions |
| `SH` | Shareability |
| `AF` | Access flag |
| `PXN` | Privileged Execute Never |
| `UXN` | Unprivileged Execute Never |
| `nG` | Not Global (entry is ASID-specific) |
| `NS` | Security attribute in applicable contexts |

The precise layout varies by level and type.

### 9.2 Access Flag (AF)

Records that a page or block has been accessed. Depending on configuration, hardware sets it or raises a fault for software to handle. The OS uses this for memory management.

### 9.3 PXN and UXN

They block execution from memory that should hold only data, such as the stack.

[⬆ Back to contents](#-table-of-contents)

---

## 10. TTBR0_EL1 and TTBR1_EL1

Both hold translation-table base addresses for EL1 Stage-1 translation.

| Register | Address range | Typical Linux use |
|:--|:--|:--|
| `TTBR0_EL1` | Lower | User space |
| `TTBR1_EL1` | Upper | Kernel space |

```text
+---------------------------+  high addresses
|   Kernel space: TTBR1_EL1 |
+---------------------------+
|   (unmapped gap)          |
+---------------------------+
|   User space:   TTBR0_EL1 |
+---------------------------+  low addresses
```

The exact split depends on the configuration.

```text
Process A: TTBR0_EL1 --> tables of A
Process B: TTBR0_EL1 --> tables of B
Kernel:    TTBR1_EL1 --> same kernel mappings
```

> [!NOTE]
> These registers hold the **table base**, not the mappings themselves.

[⬆ Back to contents](#-table-of-contents)

---

## 11. TCR_EL1: translation control

`TCR_EL1` tells the MMU how to interpret virtual addresses: address size, granule, where the walk starts, and how table walks access memory.

| Field | Purpose |
|:--|:--|
| `T0SZ` / `T1SZ` | Size of the lower / upper region |
| `TG0` / `TG1` | Granule for the lower / upper region |
| `SH0` / `SH1` | Shareability of table walks |
| `IRGN0`, `ORGN0` | Inner / outer cacheability of lower-region walks (`IRGN1`, `ORGN1` for upper) |

### 11.1 T0SZ example

```text
VA size = 64 - T0SZ
T0SZ = 16  -->  VA size = 48 bits
```

Supported sizes depend on the architecture and implementation.

[⬆ Back to contents](#-table-of-contents)

---

## 12. MAIR_EL1: memory attributes

The MMU must know not only **where** an address maps but **what kind** of memory it is. `MAIR_EL1` holds eight attribute encodings, and each descriptor picks one with `AttrIndx`.

```text
Descriptor AttrIndx = 0 --> MAIR Attr0 --> e.g. Normal memory
Descriptor AttrIndx = 1 --> MAIR Attr1 --> e.g. Device memory
```

The assignment of indexes is chosen by privileged software.

### 12.1 Normal vs Device memory

| Normal memory | Device memory |
|:--|:--|
| Code, stack, heap, data | UART, GPIO, timer and other registers |
| Cacheable options and optimizations | Strict access and ordering rules |

Writing a UART data register can transmit a byte. Caching or merging such writes would break the peripheral.

> [!IMPORTANT]
> `MAIR_EL1` defines attribute encodings. It does **not** map addresses.

[⬆ Back to contents](#-table-of-contents)

---

## 13. Memory permissions

### 13.1 Typical settings

| Region | Read | Write | Execute |
|:--|:--:|:--:|:--:|
| Code | ✅ | ❌ | ✅ |
| Read-only constants | ✅ | ❌ | ❌ |
| Data | ✅ | ✅ | ❌ |
| Stack | ✅ | ✅ | ❌ |

### 13.2 Privileged vs unprivileged

| Memory | EL0 | EL1 |
|:--|:--:|:--|
| Kernel | ❌ | ✅ |
| User | ✅ | Allowed subject to configuration |

The kernel must access user memory carefully during system calls. Features such as **PAN** (Privileged Access Never) block accidental kernel access to user memory.

### 13.3 W^X

**Writable XOR Executable:** a region should not normally be both. This is an OS policy enforced with hardware permission bits (`PXN`, `UXN`, `AP`).

[⬆ Back to contents](#-table-of-contents)

---

## 14. The TLB

The **Translation Lookaside Buffer** caches recent translations.

### 14.1 Why it matters

Without it, one data access could need four table reads first:

```text
read L0 --> read L1 --> read L2 --> read L3 --> read the data
```

### 14.2 Hit and miss

- **Hit:** the translation is cached and used directly.
- **Miss:** hardware walks the tables, then caches the result. A miss is **not** an error.

### 14.3 TLB miss vs page fault

| TLB miss | Page fault |
|:--|:--|
| Translation not cached | Access cannot complete under current mapping or permissions |
| Handled by hardware table walk | Raises an exception for software |
| Normal, even for valid pages | Invalid mapping or forbidden access |

[⬆ Back to contents](#-table-of-contents)

---

## 15. ASID

An **Address Space Identifier** tags translations so that different address spaces are not confused.

### 15.1 The problem and the fix

| Virtual page | Physical page | ASID |
|:--|:--|:--:|
| `0x40000000` | `0x81000000` | 10 (Process A) |
| `0x40000000` | `0x82000000` | 20 (Process B) |

Without tags, Process B could hit Process A's cached translation.

### 15.2 Benefits and details

- The OS need not flush the whole TLB on every process switch.
- Tagging applies to non-global (`nG = 1`) mappings; global kernel mappings match any ASID.
- The ASID is held in the upper bits of `TTBR0_EL1` or `TTBR1_EL1`; `TCR_EL1.A1` selects which one is used.
- ASIDs are 8 or 16 bits, depending on implementation and configuration.

[⬆ Back to contents](#-table-of-contents)

---

## 16. Context switching

A process switch usually changes the translation context as well as the registers.

1. Save the CPU context of A.
2. Choose B.
3. Switch the translation context (`TTBR0_EL1`) and ASID.
4. Resume B.

```text
TTBR0_EL1 = tables A, ASID 10
            |  context switch
            v
TTBR0_EL1 = tables B, ASID 20
```

Linux adds ASID allocation and TLB management on top of this. The kernel mapping stays in place through `TTBR1_EL1`.

**Threads of the same process** share an address space, so switching between them does not require changing the translation-table root.

[⬆ Back to contents](#-table-of-contents)

---

## 17. Memory faults

When an access cannot complete, the CPU takes an exception. An invalid user access typically gives a Data Abort routed to EL1.

### 17.1 Fault types

| Fault | Cause |
|:--|:--|
| Translation | No valid mapping |
| Permission | Mapping exists, access not allowed (e.g. write to read-only) |
| Access Flag | `AF` not set, when configured to fault |
| Alignment | Depends on access type and configuration; unaligned access does **not** always fault |

```c
int *ptr = (int *)0x12345000;   // assume unmapped
int value = *ptr;               // translation fault -> Data Abort
*ro_ptr = 100;                  // read-only page -> permission fault
```

### 17.2 What the kernel reads

| Register | Purpose |
|:--|:--|
| `ESR_EL1` | Exception class and syndrome |
| `FAR_EL1` | Faulting virtual address, when valid |
| `ELR_EL1` | Address of the instruction to return to |
| `SPSR_EL1` | Previous processor state |

### 17.3 Possible outcomes

Allocate a page, load it from storage, resolve copy-on-write, deliver `SIGSEGV`, or terminate the process.

[⬆ Back to contents](#-table-of-contents)

---

## 18. MMU initialization

### 18.1 Simplified flow

```text
Reset / boot
  --> initial CPU setup
  --> build translation tables
  --> set MAIR_EL1
  --> set TCR_EL1
  --> set TTBR0_EL1 / TTBR1_EL1
  --> required TLB / cache maintenance + barriers
  --> set SCTLR_EL1.M, then ISB
  --> virtual memory active
```

This is conceptual, not a complete boot recipe. Alignment, address ranges, cacheability and synchronization all matter.

### 18.2 SCTLR_EL1

The EL1 system control register. `M = 0` means the Stage-1 MMU is off, `M = 1` on. Other bits control caches, alignment and execution.

> [!IMPORTANT]
> Enabling the MMU is not just setting one bit. Tables, attributes and synchronization must be ready first.

### 18.3 Identity mapping

`VA = PA`, for example `0x80000000 -> 0x80000000`. When the MMU turns on, the next instruction fetch is already translated, so the running code must be mapped. An identity map is a simple way to ensure that.

[⬆ Back to contents](#-table-of-contents)

---

## 19. TLB maintenance and barriers

If the OS changes a table entry while the old translation is cached, the CPU may keep using the stale one.

### 19.1 TLBI examples

| Instruction | Scope (EL1 regime) |
|:--|:--|
| `TLBI VMALLE1` | All entries for the current VMID |
| `TLBI VAE1` | By virtual address |
| `TLBI ASIDE1` | By ASID |

Adding the `IS` suffix (e.g. `TLBI VAE1IS`) broadcasts to all cores in the Inner Shareable domain.

### 19.2 Barriers

| Barrier | Purpose |
|:--|:--|
| `DMB` | Orders memory accesses |
| `DSB` | Waits for prior operations to complete |
| `ISB` | Makes later instructions see state changes |

### 19.3 Changing a live mapping

Changing the output address of a live entry needs **break-before-make**:

```text
1. Write an invalid descriptor
2. DSB
3. TLBI
4. DSB
5. Write the new descriptor
6. DSB, then ISB where required
```

The exact requirements depend on the operation and regime: check the Arm ARM.

### 19.4 Multicore

Core 1 may still cache a mapping Core 0 just changed, so invalidation must reach every core. OSes call this **TLB shootdown**. On arm64, Linux can usually use broadcast `TLBI ...IS` instead of interrupting each CPU.

[⬆ Back to contents](#-table-of-contents)

---

## 20. Stage-2 translation and virtualization

### 20.1 Three address types

| Address | Meaning |
|:--|:--|
| VA | Used by guest applications and kernel |
| IPA | Result of guest Stage-1; the guest treats it as physical |
| PA | Real hardware address after Stage-2 |

### 20.2 Example

```text
VA 0x40000000 --Stage-1--> IPA 0x10000000 --Stage-2--> PA 0x80000000
```

The guest never needs to know the PA.

### 20.3 Isolation

A hypervisor can give each guest (say, Linux for infotainment and QNX for safety functions) separate memory. If a guest uses an IPA the hypervisor has not granted, Stage-2 faults.

### 20.4 EL2 registers

| Register | Purpose |
|:--|:--|
| `VTTBR_EL2` | Stage-2 table base |
| `VTCR_EL2` | Stage-2 translation control |
| `HCR_EL2` | Hypervisor configuration |
| `VMPIDR_EL2` | Virtual multiprocessor affinity |

[⬆ Back to contents](#-table-of-contents)

---

## 21. How Linux uses virtual memory

### 21.1 Simplified process layout

```text
High  +-----------------------------+
      | Kernel space (no EL0 access)|
      +-----------------------------+
      | Stack          (grows down) |
      +-----------------------------+
      | mmap region, shared libs    |
      +-----------------------------+
      | Heap           (grows up)   |
      +-----------------------------+
      | BSS                         |
      | Initialized data            |
      | Text (code)                 |
Low   +-----------------------------+
```

Real layouts vary with configuration and ASLR.

### 21.2 Regions

| Region | Holds | Usual permissions |
|:--|:--|:--|
| Text | Program code | R X |
| Data | Initialized globals and statics | R W |
| BSS | Zero-initialized globals and statics | R W |
| Heap | `malloc()` memory | R W |
| Stack | Calls and locals (one per thread) | R W |
| Mapped | Shared libraries, files, shared memory (`mmap()`) | Varies |

### 21.3 Copy-on-write

After `fork()`, parent and child share physical pages, mapped read-only:

```text
Parent ──┐
         ├──> shared physical page
Child  ──┘
```

On a write:

1. A permission fault occurs.
2. The kernel allocates a new page.
3. It copies the contents.
4. The writer gets a private writable mapping.

### 21.4 Demand paging

Only some of a process's pages need to be in RAM. Touching an absent one faults, and the kernel loads it and creates the mapping.

[⬆ Back to contents](#-table-of-contents)

---

## 22. MMU vs MPU

| Feature | MMU | MPU |
|:--|:--|:--|
| Purpose | Translation and protection | Protection |
| Virtual memory | Yes | No |
| Configuration | Page tables | Protection regions |
| Isolation | Separate address spaces | Region-based, no virtual spaces |
| Typical use | Cortex-A | Cortex-M |

```text
MPU: Region 0 = Flash (R X), Region 1 = SRAM (R W), Region 2 = Peripherals
MMU: A: VA 0x40000000 -> PA 0x81000000
     B: VA 0x40000000 -> PA 0x82000000
```

[⬆ Back to contents](#-table-of-contents)

---

## 23. Worked translation example

Given 4 KB pages, `VA = 0x40001234`, mapped to physical page base `0x81000000`.

| Step | Result |
|:--|:--|
| 1. Offset bits | log₂(4096) = 12 |
| 2. Split the VA | page base `0x40001000`, offset `0x234` |
| 3. Physical page base | `0x81000000` |
| 4. Combine | **PA = `0x81000234`** |

```text
PA = physical page base + page offset
```

Block mappings work the same way with a larger offset.

[⬆ Back to contents](#-table-of-contents)

---

## 24. Common misconceptions

| ❌ Myth | ✅ Reality |
|:--|:--|
| Virtual memory is another kind of RAM | It is an address-space abstraction |
| The MMU stores all page tables | They are in memory; the TLB caches translations |
| Every TLB miss is a page fault | A miss normally just walks the tables |
| Two processes cannot use the same VA | Each has its own translation context |
| VA must equal PA | They can differ completely |
| `TTBR0_EL1` holds all user entries | It holds the table base |
| `TTBR1_EL1` is always for the kernel | A Linux convention, not a requirement |
| Page tables hold only addresses | Also permissions, attributes and control bits |
| The MMU only translates | It also enforces permissions and attributes |
| Normal applications manage Stage-2 | The hypervisor does |
| A context switch must flush the TLB | ASIDs avoid that |
| All Cortex-A use 4 KB pages | 4, 16 and 64 KB exist |
| The MMU is a cache | Translation and caching are different things |
| Enabling the MMU is just `SCTLR_EL1.M` | Tables, attributes and synchronization come first |

[⬆ Back to contents](#-table-of-contents)

---

## 25. Terminology and registers

### 25.1 Terminology

| Term | Meaning |
|:--|:--|
| MMU | Memory Management Unit |
| VA / IPA / PA | Virtual / Intermediate Physical / Physical Address |
| TLB | Translation Lookaside Buffer |
| ASID | Address Space Identifier |
| Page | Fixed-size mapping unit |
| Descriptor | Entry describing a mapping or next table |
| Granule | Configured base page size |
| Demand paging | Loading pages when needed |
| Copy-on-write | Sharing until a write requires a copy |
| TLB shootdown | Invalidating translations across CPUs |
| Identity mapping | VA equals PA |
| W^X | Writable XOR Executable |

### 25.2 Registers

| Register | Purpose |
|:--|:--|
| `SCTLR_EL1` | System control, including MMU enable |
| `TTBR0_EL1` / `TTBR1_EL1` | Lower / upper table base |
| `TCR_EL1` | Translation configuration |
| `MAIR_EL1` | Memory attributes |
| `PAR_EL1` | Result of address-translation (`AT`) instructions |
| `VTTBR_EL2` / `VTCR_EL2` | Stage-2 base / configuration |
| `HCR_EL2` | Hypervisor configuration |

### 25.3 Instructions

| Instruction | Purpose |
|:--|:--|
| `MRS` / `MSR` | Read / write a system register |
| `TLBI` | Invalidate TLB entries |
| `DSB`, `DMB`, `ISB` | Barriers |

[⬆ Back to contents](#-table-of-contents)

---

## 26. Knowledge check

Answer first, then open each block.

### Conceptual

<details><summary><b>1.</b> Why do Cortex-A systems need virtual memory?</summary>

Isolation, protection and simpler multi-process programming.
</details>
<details><summary><b>2.</b> Physical vs virtual address?</summary>

Physical identifies a real location; virtual is what software uses and is translated.
</details>
<details><summary><b>3.</b> What does the MMU do?</summary>

Translates addresses and checks permissions and attributes.
</details>
<details><summary><b>4.</b> How can two processes use the same virtual address?</summary>

Each has its own translation tables.
</details>
<details><summary><b>5.</b> MMU vs TLB?</summary>

The MMU translates and checks; the TLB caches translations.
</details>
<details><summary><b>6.</b> What happens on a TLB hit?</summary>

The cached translation is used without a table walk.
</details>
<details><summary><b>7.</b> What happens on a TLB miss?</summary>

Hardware walks the tables and caches the result.
</details>
<details><summary><b>8.</b> Is a TLB miss a page fault?</summary>

Not necessarily.
</details>
<details><summary><b>9.</b> What is a translation table?</summary>

A table in memory of descriptors describing mappings.
</details>
<details><summary><b>10.</b> Why are tables hierarchical?</summary>

So unused regions need no lower-level tables.
</details>
<details><summary><b>11.</b> Table vs block descriptor?</summary>

One points to the next table; the other maps a large region.
</details>
<details><summary><b>12.</b> What is a translation granule?</summary>

The base page size of a translation configuration.
</details>
<details><summary><b>13.</b> Which granules does AArch64 define?</summary>

4 KB, 16 KB and 64 KB.
</details>
<details><summary><b>14.</b> What is TTBR0_EL1 for?</summary>

Table base for the lower region (user space in Linux).
</details>
<details><summary><b>15.</b> What is TTBR1_EL1 for?</summary>

Table base for the upper region (kernel space in Linux).
</details>
<details><summary><b>16.</b> What does TCR_EL1 configure?</summary>

Address sizes, granules and table-walk attributes.
</details>
<details><summary><b>17.</b> What does MAIR_EL1 configure?</summary>

Memory attribute encodings.
</details>
<details><summary><b>18.</b> Normal vs Device memory?</summary>

Normal is for RAM and allows optimizations; Device is for peripherals with strict rules.
</details>
<details><summary><b>19.</b> What are PXN and UXN?</summary>

Execute-never bits for privileged and unprivileged code.
</details>
<details><summary><b>20.</b> What is W^X?</summary>

No region is both writable and executable.
</details>
<details><summary><b>21.</b> What is an ASID?</summary>

A tag identifying the address space of a TLB entry.
</details>
<details><summary><b>22.</b> Why is TLB invalidation needed?</summary>

To remove stale translations after tables change.
</details>
<details><summary><b>23.</b> Why is TLB shootdown needed on multicore?</summary>

Other cores may cache the old translation.
</details>
<details><summary><b>24.</b> What does SCTLR_EL1.M do?</summary>

Enables the EL1 Stage-1 MMU.
</details>
<details><summary><b>25.</b> What is an identity mapping?</summary>

A mapping where VA equals PA.
</details>

### Practical

<details><summary><b>26.</b> An application writes to a read-only page. What happens?</summary>

Permission fault; the kernel usually sends SIGSEGV, unless it is copy-on-write.
</details>
<details><summary><b>27.</b> An application accesses an unmapped address?</summary>

Translation fault; the kernel resolves it if legitimate, else SIGSEGV.
</details>
<details><summary><b>28.</b> Why can Linux handle a page fault without killing the process?</summary>

It may be demand paging or copy-on-write.
</details>
<details><summary><b>29.</b> How does copy-on-write work?</summary>

Share read-only pages, then copy on the first write fault.
</details>
<details><summary><b>30.</b> Why change TTBR0 on a process switch?</summary>

The new process has different tables.
</details>
<details><summary><b>31.</b> Why not on a thread switch within one process?</summary>

The threads share the address space.
</details>
<details><summary><b>32.</b> Stage-1 vs Stage-2?</summary>

Stage-1 is controlled by the OS; Stage-2 by the hypervisor.
</details>
<details><summary><b>33.</b> VA, IPA and PA?</summary>

Software address, Stage-1 output in a VM, and real hardware address.
</details>
<details><summary><b>34.</b> How does a hypervisor isolate guests?</summary>

With separate Stage-2 mappings per guest.
</details>
<details><summary><b>35.</b> MMU vs MPU?</summary>

The MMU translates and protects; the MPU only protects.
</details>

### Calculation exercise

4 KB pages, `VA = 0x40005678`, physical page base `0x90001000`. Find the offset bits, virtual page base, offset and final PA.

<details><summary>Answer</summary>

Offset bits: 12. Virtual page base: `0x40005000`. Offset: `0x678`. **PA: `0x90001678`**.
</details>

[⬆ Back to contents](#-table-of-contents)

---

## 27. What comes next?

**Part 4: Cache Architecture and Memory System**

| Theme | Topics |
|:--|:--|
| Hierarchy | Memory hierarchy, SRAM vs DRAM, L1 I/D, L2, L3 |
| Organization | Cache lines; direct-mapped, set-associative, fully associative |
| Behavior | Hit and miss, write-through vs write-back, allocation and replacement policies |
| Coherency | MESI/MOESI, multicore coherency, shareability, DMA problems |
| Control | Cache maintenance, `DMB`, `DSB`, `ISB` |

```text
CPU --> VA --> MMU --> PA --> L1 --> L2 --> L3 --> DRAM
```

This is conceptual: real implementations differ, and L1 lookup can overlap translation.

- The MMU asks: *where does this address map, and is access allowed?*
- The cache asks: *can this be supplied from faster storage?*

[⬆ Back to contents](#-table-of-contents)

---

## 28. References

1. [Arm Architecture Reference Manual for A-profile Architecture](https://developer.arm.com/documentation/ddi0487/latest/)
2. [Arm Cortex-A Series Programmer's Guide for Armv8-A](https://developer.arm.com/documentation/den0024/latest/)
3. [Arm Developer Documentation](https://developer.arm.com/documentation/)
4. [Linux Kernel: Memory Management](https://docs.kernel.org/mm/)
5. [Linux ARM64 Documentation](https://docs.kernel.org/arch/arm64/)
6. [Linux ARM64 Memory Layout](https://docs.kernel.org/arch/arm64/memory.html)

### Recommended study order

1. Virtual vs physical addresses.
2. Translation.
3. Page tables and levels.
4. TTBR, TCR and MAIR.
5. Permissions.
6. TLB and ASIDs.
7. Trace a process switch.
8. Stage-2.
9. Read the Linux arm64 memory-management code.

> **Study rule:** The MMU translates and checks, the TLB caches translations, and the CPU caches hold instructions and data. Three different things that cooperate.

[⬆ Back to contents](#-table-of-contents)
