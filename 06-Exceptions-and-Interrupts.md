# Cortex-A Architecture — Part 6: Exception Handling and Interrupts

> **Study notes · Arm Cortex-A · Part 6 of 10**
>
> How a Cortex-A core reacts to system calls, faults and hardware interrupts, and how it gets back to what it was doing.
>
> **Central idea:** Hardware saves only a little state and jumps to a vector. Software does the rest.

## ⚡ One-page summary

| Idea | Remember |
|:--|:--|
| Exception vs interrupt | Every interrupt is an exception, not the reverse |
| Four types | Synchronous, IRQ, FIQ, SError |
| Mask bits | `DAIF`; in `DAIFSet`/`DAIFClr`: **D=8, A=4, I=2, F=1** |
| Vector table | 16 slots × 128 bytes, 2 KB aligned, at `VBAR_ELx` |
| Entry saves | `ELR_ELx` and `SPSR_ELx`, **not** `X0`–`X30` |
| Cause / address | `ESR_ELx` / `FAR_ELx` |
| Return | `ERET` |
| GIC | Delivers interrupts: acknowledge, handle, EOI |
| Linux | Short hard IRQ handler, defer the rest |

---

## 📚 Table of contents

**🧭 Part A: Concepts**

- [1. Introduction](#1-introduction)
- [2. What is an exception?](#2-what-is-an-exception)
- [3. Synchronous vs asynchronous](#3-synchronous-vs-asynchronous)
- [4. The four exception types](#4-the-four-exception-types)
- [5. Exception Levels and routing](#5-exception-levels-and-routing)
- [6. IRQ vs FIQ](#6-irq-vs-fiq)
- [7. Exception masking](#7-exception-masking)

**⚙️ Part B: The mechanism**

- [8. Exception vector table](#8-exception-vector-table)
- [9. VBAR_ELx](#9-vbar_elx)
- [10. Exception entry](#10-exception-entry)
- [11. Exception return: ERET](#11-exception-return-eret)
- [12. Exception registers](#12-exception-registers)
- [13. Data and instruction aborts](#13-data-and-instruction-aborts)
- [14. SVC and system calls](#14-svc-and-system-calls)

**🔔 Part C: Interrupts and software**

- [15. The GIC](#15-the-gic)
- [16. Interrupt handling in Linux](#16-interrupt-handling-in-linux)
- [17. AArch64 assembly examples](#17-aarch64-assembly-examples)
- [18. Cortex-A vs Cortex-M](#18-cortex-a-vs-cortex-m)
- [19. Complete flow](#19-complete-flow)

**📝 Part D: Review**

- [20. Summary](#20-summary)
- [21. Interview questions](#21-interview-questions)
- [22. What comes next?](#22-what-comes-next)
- [23. References](#23-references)

---

## 1. Introduction

An **exception** temporarily diverts the CPU from normal execution to a handler. Causes include:

- A peripheral interrupt.
- An invalid memory access.
- A system call.
- An undefined or trapped instruction.
- A hardware-reported system error.

In Cortex-A this involves Exception Levels, the vector table, exception registers, the GIC and the OS kernel.

> [!IMPORTANT]
> A page fault and an `SVC` are exceptions, but neither is an interrupt.

[⬆ Back to contents](#-table-of-contents)

---

## 2. What is an exception?

```text
Application (EL0) running
        |  exception
        v
CPU saves exception state
        v
Handler at a higher or same EL (e.g. kernel, EL1)
        v
Return to the interrupted code, if possible
```

The handler might resolve a memory fault, run a system call, service an interrupt, kill a process, report an error or pass control to another level.

| Term | Meaning |
|:--|:--|
| Exception | An event that changes normal execution flow |
| Interrupt | An asynchronous exception, usually from hardware |
| Exception / interrupt handler | The software that deals with it |

[⬆ Back to contents](#-table-of-contents)

---

## 3. Synchronous vs asynchronous

| Synchronous | Asynchronous |
|:--|:--|
| Caused by the instruction being executed | Independent of the current instruction |
| `SVC`, Data Abort, Instruction Abort, undefined instruction | IRQ, FIQ, SError |

**Synchronous examples**

```c
int value = *(int *)0xDEADBEEF;   // unmapped -> Data Abort
```

```asm
SVC #0                            // deliberate exception
```

Writing to a read-only page is another: the fault belongs to that exact store.

**Asynchronous examples:** a UART receives data, a timer expires, an Ethernet packet arrives, or hardware reports a system error, while the CPU runs unrelated code.

[⬆ Back to contents](#-table-of-contents)

---

## 4. The four exception types

| Type | Synchronous? | Typical source |
|:--|:--:|:--|
| **Synchronous** | Yes | Instruction execution |
| **IRQ** | No | Normal hardware interrupts (UART, timer, GPIO, network) |
| **FIQ** | No | Second interrupt line |
| **SError** | No | Asynchronous system error (memory system, interconnect) |

- **Synchronous** covers `SVC`, aborts, undefined instructions, alignment faults and trapped system register accesses.
- **FIQ** historically meant "fast interrupt". In AArch64, its priority and routing depend on GIC configuration and interrupt groups. It is not automatically faster than IRQ.
- **SError**, unlike a Data Abort, need not relate to the current instruction.

[⬆ Back to contents](#-table-of-contents)

---

## 5. Exception Levels and routing

| Level | Typical purpose |
|:--|:--|
| EL0 | Applications |
| EL1 | OS kernel |
| EL2 | Hypervisor |
| EL3 | Secure monitor |

An exception is taken to the same or a higher level, never a lower one.

### 5.1 Routing controls

| Register | Role |
|:--|:--|
| `SCR_EL3` | Routes selected exceptions to EL3; security configuration |
| `HCR_EL2` | Virtualization controls; routes and traps to EL2 |
| `SCTLR_ELx` | System behavior at that level |

```text
Guest app (EL0) -> Guest OS (EL1) --trapped operation--> Hypervisor (EL2) -> resume guest
```

[⬆ Back to contents](#-table-of-contents)

---

## 6. IRQ vs FIQ

| Feature | IRQ | FIQ |
|:--|:--|:--|
| Name | Interrupt Request | Fast Interrupt Request |
| Typical use | Normal device interrupts | Selected special or secure handling |
| Mask bit | `I` | `F` |
| Delivered by | GIC | GIC |

Priority is managed by the GIC.

> [!WARNING]
> FIQ is **not** a non-maskable interrupt. It can be masked, and its behavior depends on system configuration.

[⬆ Back to contents](#-table-of-contents)

---

## 7. Exception masking

`PSTATE.DAIF` holds four mask bits. A set bit masks that class.

| Flag | Masks | Value in `DAIFSet` / `DAIFClr` |
|:--:|:--|:--:|
| `D` | Debug exceptions | **8** |
| `A` | SError | **4** |
| `I` | IRQ | **2** |
| `F` | FIQ | **1** |

```asm
MSR DAIFSet, #2    // mask IRQ
MSR DAIFClr, #2    // unmask IRQ

MSR DAIFSet, #1    // mask FIQ
MSR DAIFClr, #1    // unmask FIQ
```

Whether an unmasked exception is taken also depends on routing and the interrupt controller.

> [!NOTE]
> Masking at the CPU does not stop the peripheral or GIC from recording an interrupt. It stays pending and can be taken after unmasking.

[⬆ Back to contents](#-table-of-contents)

---

## 8. Exception vector table

The vector table holds the entry point for each exception type and source context.

- 16 slots of 128 bytes (32 instructions) = **2 KB**, 2 KB aligned.
- Four groups of four: Synchronous, IRQ, FIQ, SError.

### 8.1 Offsets

| Source context | Sync | IRQ | FIQ | SError |
|:--|:--:|:--:|:--:|:--:|
| Current EL, using `SP_EL0` | `0x000` | `0x080` | `0x100` | `0x180` |
| Current EL, using `SP_ELx` | `0x200` | `0x280` | `0x300` | `0x380` |
| Lower EL, AArch64 | `0x400` | `0x480` | `0x500` | `0x580` |
| Lower EL, AArch32 | `0x600` | `0x680` | `0x700` | `0x780` |

The separate entries tell software where the exception came from, which execution state and stack were in use, and what kind it is. An AArch64-only OS may not use the AArch32 entries.

### 8.2 Skeleton

```asm
    .align 11                 // 2 KB alignment
vector_table:
    .align 7                  // each slot 128 bytes
    b   sync_current_sp0
    .align 7
    b   irq_current_sp0
    // ... 14 more slots
```

The slots contain **instructions**, not function pointers.

[⬆ Back to contents](#-table-of-contents)

---

## 9. VBAR_ELx

`VBAR_EL1`, `VBAR_EL2` and `VBAR_EL3` hold each level's table base.

```text
vector address = VBAR_ELx + offset

VBAR_EL1 = 0x80000000, Data Abort from AArch64 EL0 (offset 0x400)
         -> execution starts at 0x80000400
```

[⬆ Back to contents](#-table-of-contents)

---

## 10. Exception entry

Example: an EL0 application reads an invalid address.

| Step | What happens |
|:--:|:--|
| 1 | The MMU cannot complete the access: synchronous Data Abort |
| 2 | Target level is chosen (EL1 in typical Linux) |
| 3 | Return address goes to `ELR_EL1` |
| 4 | Old `PSTATE` goes to `SPSR_EL1` |
| 5 | `ESR_EL1` and `FAR_EL1` record cause and address |
| 6 | `PSTATE` is updated, EL and stack pointer switch, interrupts are masked |
| 7 | CPU jumps to `VBAR_EL1 + 0x400` |
| 8 | Handler saves registers and deals with the cause |

The value in `ELR` depends on the exception: for an abort it is the faulting instruction (so it can be retried), for `SVC` it is the next instruction.

> [!IMPORTANT]
> Hardware does **not** push `X0`–`X30`. Entry code must save what it needs. This differs from Cortex-M.

[⬆ Back to contents](#-table-of-contents)

---

## 11. Exception return: ERET

`ERET` restores `PSTATE` from `SPSR_ELx` and continues at the address in `ELR_ELx`.

```text
handle exception -> restore general registers -> ERET
                                    ELR_ELx  -> PC
                                    SPSR_ELx -> PSTATE
```

| `RET` | `ERET` |
|:--|:--|
| Function return through a register (usually `X30`) | Exception return restoring saved state |

[⬆ Back to contents](#-table-of-contents)

---

## 12. Exception registers

| Register | Holds |
|:--|:--|
| `VBAR_ELx` | Vector table base |
| `ELR_ELx` | Return address |
| `SPSR_ELx` | Previous `PSTATE`: flags, masks, execution state, EL and stack selection |
| `ESR_ELx` | Why the exception happened |
| `FAR_ELx` | Faulting virtual address, when valid |

`SPSR_ELx` does not contain general-purpose registers.

### 12.1 ESR_ELx fields

| Field | Meaning |
|:--|:--|
| `EC` | Exception class |
| `IL` | Instruction length |
| `ISS` | Class-specific details (for a Data Abort: access and fault status) |

| `EC` | Meaning |
|:--:|:--|
| `0x15` | `SVC` from AArch64 |
| `0x18` | Trapped `MSR`/`MRS`/system instruction |
| `0x20` / `0x21` | Instruction Abort from lower / same EL |
| `0x24` / `0x25` | Data Abort from lower / same EL |

`FAR_ELx` is not meaningful for every exception.

[⬆ Back to contents](#-table-of-contents)

---

## 13. Data and instruction aborts

| Data Abort | Instruction Abort |
|:--|:--|
| Fault during a data access | Fault during instruction fetch |
| Unmapped read, write to read-only, permission or alignment fault | Fetch from unmapped or execute-never memory |

Both can come from MMU translation or permission problems.

### 13.1 What Linux does with a Data Abort

```text
read ESR_EL1 (what) and FAR_EL1 (where)
        |
   valid region, page not present / copy-on-write? --> fix mapping, retry
        |
   invalid access --> SIGSEGV (or SIGBUS)
```

Not every abort means the program dies: demand paging relies on them.

[⬆ Back to contents](#-table-of-contents)

---

## 14. SVC and system calls

`SVC` (Supervisor Call) deliberately raises a synchronous exception to request a more privileged service.

```text
App (EL0) -> SVC #0 -> kernel (EL1) runs the syscall -> ERET -> App (EL0)
```

| Register (Linux AArch64 ABI) | Purpose |
|:--|:--|
| `X8` | System call number |
| `X0`–`X5` | Arguments |
| `X0` | Return value |

For `write(fd, buffer, count)`, the arguments go in `X0`–`X2` and the number in `X8`. This is the Linux convention, not a rule for every OS.

[⬆ Back to contents](#-table-of-contents)

---

## 15. The GIC

The **Generic Interrupt Controller** receives peripheral interrupts, prioritizes them, enables and disables them, routes them to cores and manages groups and security states.

| GIC | CPU |
|:--|:--|
| Priority and routing | Takes the IRQ/FIQ exception |
| Identifies the interrupt | Saves state and selects the vector |
| Tracks acknowledge and completion | Runs the handler |

### 15.1 Interrupt flow

```text
UART --> GIC --> IRQ to a core --> vector --> IRQ handler:
   1. acknowledge (read the interrupt ID)
   2. handle the device
   3. end of interrupt (and deactivate if required)
--> ERET
```

### 15.2 GICv2 vs GICv3

| GICv2 | GICv3 |
|:--|:--|
| Distributor | Distributor |
| CPU interface per core, memory-mapped | Redistributor per core; CPU interface usually via system registers |
| Up to 8 cores | Affinity routing, scales much further |

```text
                Distributor (shared interrupts)
              /                \
     Redistributor 0      Redistributor 1
          |                     |
        CPU 0                 CPU 1
```

### 15.3 GICv3 acknowledge and completion (Group 1)

| Register | Action |
|:--|:--|
| `ICC_IAR1_EL1` | Read to acknowledge; returns the interrupt ID (1023 = spurious) |
| `ICC_EOIR1_EL1` | Write at end of interrupt |
| `ICC_DIR_EL1` | Deactivate, when the EOI mode separates it |

> [!IMPORTANT]
> EOI and deactivation update the **GIC**. `ERET` returns the **CPU** from the exception. You need both.

[⬆ Back to contents](#-table-of-contents)

---

## 16. Interrupt handling in Linux

The kernel usually runs at EL1 (with VHE it can run at EL2).

### 16.1 Hard IRQ handler (top half)

Runs in interrupt context: keep it short and never sleep. Identify the source, check status, move urgent data, clear the device condition and defer the rest.

```c
irqreturn_t uart_irq_handler(int irq, void *dev_id)
{
    /* read status; if not our device, return IRQ_NONE */
    /* handle urgent data and clear the device condition */
    return IRQ_HANDLED;
}
```

### 16.2 Deferred processing

| Mechanism | Context | Can sleep? |
|:--|:--|:--:|
| Hard IRQ | Interrupt | No |
| Softirq | Softirq | No |
| Workqueue | Process (kernel worker) | Yes |
| Threaded IRQ | Dedicated kernel thread | Yes |

```text
hard IRQ --> urgent work --> defer to: softirq | workqueue | IRQ thread
```

### 16.3 Threaded IRQ

```c
ret = request_threaded_irq(irq, quick_check, thread_fn,
                           IRQF_ONESHOT, "mydev", dev);
```

The primary handler returns `IRQ_WAKE_THREAD` to run `thread_fn`. `IRQF_ONESHOT` keeps the line masked until the thread finishes.

### 16.4 Generic IRQ framework

| Item | Role |
|:--|:--|
| `irq_desc` | Describes one interrupt |
| `irq_chip` | Controller-specific operations |
| `irq_domain` | Maps hardware IRQ numbers to Linux IRQ numbers |
| `request_irq()` / `free_irq()` | Register / release a handler |

```c
ret = request_irq(irq, handler, flags, name, dev);
```

[⬆ Back to contents](#-table-of-contents)

---

## 17. AArch64 assembly examples

```asm
MRS X0, ESR_EL1      // cause
MRS X1, FAR_EL1      // fault address (when valid)
MRS X2, ELR_EL1      // return address
MRS X3, SPSR_EL1     // saved state

MSR VBAR_EL1, X0     // X0 = 2 KB-aligned vector table
ISB

SVC #0               // raise a synchronous exception
ERET                 // return from exception
```

These are fragments. A real handler also needs register save and restore, stacks, a full vector table and level configuration.

[⬆ Back to contents](#-table-of-contents)

---

## 18. Cortex-A vs Cortex-M

| Feature | Cortex-M | Cortex-A |
|:--|:--|:--|
| Purpose | Microcontrollers | Application processors |
| Interrupt controller | NVIC | Usually GIC |
| Privilege model | Thread/Handler modes, privileged/unprivileged | EL0–EL3 |
| Vector table | Handler **addresses** | Executable **code slots** |
| Register stacking | Automatic exception frame | Software |
| Return | `EXC_RETURN` value | `ERET` |
| Typical OS | FreeRTOS, Zephyr | Linux, Android, QNX |

```text
Cortex-M stacks automatically:  xPSR, PC, LR, R12, R3, R2, R1, R0
Cortex-A saves automatically:   ELR_ELx, SPSR_ELx
```

[⬆ Back to contents](#-table-of-contents)

---

## 19. Complete flow

A UART receives data while an application runs:

```text
 1. UART asserts its interrupt
 2. GIC selects a core and signals IRQ
 3. CPU takes the IRQ to EL1
 4. CPU saves ELR_EL1 and SPSR_EL1
 5. CPU jumps to VBAR_EL1 + 0x480
 6. Linux entry code saves registers
 7. Acknowledge at the GIC
 8. Run the device handler
 9. EOI / deactivate
10. Maybe reschedule
11. Restore registers, ERET
```

The interrupted application may not resume at once: if the interrupt woke a higher-priority task, Linux can run that first.

[⬆ Back to contents](#-table-of-contents)

---

## 20. Summary

| Concept | Remember |
|:--|:--|
| Synchronous / asynchronous | Tied to / independent of the current instruction |
| `DAIF` | Mask bits |
| `VBAR_ELx` | 16-slot vector table base |
| `ELR` / `SPSR` | Where to return / in what state |
| `ESR` / `FAR` | Why / which address |
| `ERET` | Exception return |
| GIC | Interrupt delivery |
| Hard IRQ / workqueue | Immediate / deferred, sleepable |

[⬆ Back to contents](#-table-of-contents)

---

## 21. Interview questions

<details><summary><b>1.</b> Exception vs interrupt?</summary>

An exception is any event that changes execution flow. An interrupt is an asynchronous exception, usually from hardware.
</details>
<details><summary><b>2.</b> Synchronous vs asynchronous?</summary>

Tied to the executing instruction vs independent of it.
</details>
<details><summary><b>3.</b> The four AArch64 exception types?</summary>

Synchronous, IRQ, FIQ, SError.
</details>
<details><summary><b>4.</b> What is VBAR_EL1?</summary>

The base address of the EL1 vector table.
</details>
<details><summary><b>5.</b> How big is the vector table?</summary>

16 slots × 128 bytes = 2048 bytes.
</details>
<details><summary><b>6.</b> ELR_EL1 vs SPSR_EL1?</summary>

Return address vs previous processor state.
</details>
<details><summary><b>7.</b> What is ESR_EL1 for?</summary>

The exception class and syndrome.
</details>
<details><summary><b>8.</b> What is FAR_EL1?</summary>

The faulting virtual address, when applicable.
</details>
<details><summary><b>9.</b> What does ERET do?</summary>

Restores state from SPSR and jumps to ELR.
</details>
<details><summary><b>10.</b> Are all registers pushed automatically?</summary>

No. Only ELR and SPSR hold return state; software saves the registers.
</details>
<details><summary><b>11.</b> IRQ vs FIQ?</summary>

Separate interrupt types with separate masks; priority and routing depend on the GIC and platform.
</details>
<details><summary><b>12.</b> GIC vs vector table?</summary>

The GIC delivers the interrupt; the CPU uses the vector table to find the handler.
</details>
<details><summary><b>13.</b> Why keep a hard IRQ handler short?</summary>

It cannot sleep, and long handlers increase latency.
</details>
<details><summary><b>14.</b> What is SVC for?</summary>

Requesting a kernel service from unprivileged code.
</details>
<details><summary><b>15.</b> What happens on an invalid address access?</summary>

The MMU faults, a Data Abort is taken, and the kernel resolves it or sends SIGSEGV.
</details>

[⬆ Back to contents](#-table-of-contents)

---

## 22. What comes next?

**Part 7: Memory Ordering and Synchronization**

| Theme | Topics |
|:--|:--|
| Ordering | Reordering, strong vs weak models, memory types, shareability, `DMB`/`DSB`/`ISB`, acquire/release |
| Atomics | `LDXR`/`STXR`, `LDAXR`/`STLXR`, exclusive monitors, LSE, spinlocks |
| Drivers | Linux barriers, DMA ordering, C and assembly examples |

[⬆ Back to contents](#-table-of-contents)

---

## 23. References

1. [Arm Architecture Reference Manual for A-profile architecture](https://developer.arm.com/documentation/ddi0487/latest/)
2. [Arm GIC Architecture Specification](https://developer.arm.com/documentation/ihi0069/latest/)
3. [Linux Kernel: Generic IRQ](https://docs.kernel.org/core-api/genericirq.html)
4. [Linux Kernel: IRQ](https://docs.kernel.org/core-api/irq/index.html)

[⬆ Back to contents](#-table-of-contents)
