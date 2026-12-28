# Cortex-A Architecture — Part 2: Execution Architecture and Privilege

> **Study notes · Arm Cortex-A · Part 2 of 10**
>
> How an A-profile processor controls *where* software executes, *how much privilege* it has, and *how execution moves* between applications, kernels, hypervisors and secure firmware.
>
> **Central idea:** Cortex-A does not rely on software convention alone to separate applications from the kernel. The processor provides privilege levels, controlled exception transitions, and registers that define the execution context.
>
> **Scope:** AArch64. AArch32 appears only for comparison. TrustZone and virtualization are covered here only as they relate to Exception Levels.

## ⚡ One-page summary

| Idea | Remember |
|:--|:--|
| EL0 / EL1 / EL2 / EL3 | Applications / OS kernel / Hypervisor / Secure Monitor (typical roles) |
| EL vs security state | **Privilege** vs **security domain**: two separate things |
| Exception entry | Saves `ELR_ELx` + `SPSR_ELx`, records `ESR_ELx` (and `FAR_ELx` if relevant), jumps via `VBAR_ELx` |
| General registers on entry | **Not** saved by hardware: software saves them |
| `SVC` | Application asks the kernel for a service |
| `ERET` vs `RET` | Return from exception vs return from function |
| Linux syscall | Number in `X8`, arguments in `X0`–`X5`, result in `X0` |

---

## 📚 Table of contents

**🧭 Part A: Why privilege exists**

- [1. Learning objectives](#1-learning-objectives)
- [2. Why privilege levels are necessary](#2-why-privilege-levels-are-necessary)
- [3. AArch64 execution state: the foundation](#3-aarch64-execution-state-the-foundation)

**🏛️ Part B: Exception Levels and processor state**

- [4. Exception Levels (EL0–EL3)](#4-exception-levels-el0el3)
- [5. Exception Levels are not security states](#5-exception-levels-are-not-security-states)
- [6. Current Exception Level and processor state](#6-current-exception-level-and-processor-state)
- [7. Stack pointers and stack selection](#7-stack-pointers-and-stack-selection)
- [8. What makes an operation privileged?](#8-what-makes-an-operation-privileged)
- [9. System registers](#9-system-registers)

**⚙️ Part C: Exceptions**

- [10. How an exception works](#10-how-an-exception-works)
- [11. Exception entry: what the CPU does](#11-exception-entry-what-the-cpu-does)
- [12. Important exception registers](#12-important-exception-registers)
- [13. Exception return with ERET](#13-exception-return-with-eret)
- [14. SVC: requesting a service from the kernel](#14-svc-requesting-a-service-from-the-kernel)
- [15. System call walkthrough](#15-system-call-walkthrough)
- [16. Other ways exceptions can happen](#16-other-ways-exceptions-can-happen)
- [17. Exception vector table and VBAR_ELx](#17-exception-vector-table-and-vbar_elx)
- [18. Exception routing and the role of EL2/EL3](#18-exception-routing-and-the-role-of-el2el3)

**💻 Part D: Systems and practice**

- [19. AArch32 modes vs AArch64 Exception Levels](#19-aarch32-modes-vs-aarch64-exception-levels)
- [20. How Linux uses the privilege architecture](#20-how-linux-uses-the-privilege-architecture)
- [21. Practical assembly examples](#21-practical-assembly-examples)

**📝 Part E: Review**

- [22. Common misconceptions](#22-common-misconceptions)
- [23. Key terminology and register summary](#23-key-terminology-and-register-summary)
- [24. Knowledge check](#24-knowledge-check)
- [25. What comes next?](#25-what-comes-next)
- [26. References and further reading](#26-references-and-further-reading)

---

## 1. Learning objectives

After this chapter, you should be able to:

- Explain why an application must not run with unrestricted hardware privilege.
- Describe the purpose of EL0, EL1, EL2 and EL3.
- Distinguish the current Exception Level from the security state.
- Explain how AArch64, PSTATE and the execution context relate.
- Understand stack-pointer selection.
- Recognize privileged system-register accesses and why they can trap.
- Explain what happens when an exception is taken.
- Identify the roles of `ELR_ELx`, `SPSR_ELx`, `ESR_ELx`, `FAR_ELx` and `VBAR_ELx`.
- Explain how `SVC` requests a kernel service and how `ERET` restores context.
- Follow a simplified Linux AArch64 system-call path.
- Explain how EL2 and EL3 affect exception routing.

**Prerequisites:** CPU registers and the program counter, application vs kernel, basic assembly (branches, loads, stores, calls), and Part 1.

[⬆ Back to contents](#-table-of-contents)

---

## 2. Why privilege levels are necessary

Imagine a browser, a music player and a network service sharing one CPU, RAM and set of devices. If every application could access everything, one buggy or malicious program could:

- Read another application's memory.
- Modify the kernel.
- Reprogram the interrupt controller.
- Change memory translation settings.
- Disable protection mechanisms.
- Access hardware belonging to another process.

### 2.1 Unprivileged and privileged execution

```text
+---------------------------------------+
|           User applications           |
|  Browser     Music player     Service |
+-------------------+-------------------+
                    | controlled request
                    v
+---------------------------------------+
|        Operating-system kernel        |
|  Scheduler | MMU setup | Drivers      |
|  Filesystem | Networking | IPC        |
+-------------------+-------------------+
                    |
                    v
+---------------------------------------+
|               Hardware                |
|  CPU | Memory system | GIC | UART     |
+---------------------------------------+
```

Applications run with restricted privilege. The kernel runs with more and performs what applications may not do directly.

### 2.2 Privilege is enforced by hardware

This is not just a rule in OS documentation. The processor checks privilege when software attempts certain operations. For example, EL0 code cannot modify the translation-control registers the kernel uses at EL1. A forbidden attempt generates an exception instead of taking effect.

### 2.3 Why not run everything in the kernel?

A faulty application could corrupt kernel data or interfere with other programs. Running applications at EL0 and the kernel at EL1 creates a hardware-enforced boundary.

> [!IMPORTANT]
> Privilege separation does not automatically make software secure. The kernel must be correct, and requests to it must be validated.

[⬆ Back to contents](#-table-of-contents)

---

## 3. AArch64 execution state: the foundation

AArch64 is the 64-bit execution state of the Arm A-profile architecture. It defines:

- A 64-bit general-purpose register model.
- The A64 instruction set.
- The exception model, including entry and return rules.
- Architectural system registers.
- Memory-management and translation controls.

### 3.1 Three different questions

| Term | Question it answers |
|:--|:--|
| Execution state (AArch64) | Which instruction-set environment is in use? |
| Exception Level | How much privilege does the code have? |
| Security state | Which security domain is it in? |

An application at EL0 and a Linux kernel at EL1 both run AArch64, with different privilege.

### 3.2 Registers

AArch64 has 31 general-purpose registers:

- `X0`–`X30`, each 64 bits.
- `W0`–`W30`, the lower 32-bit views of the same registers. Writing `W0` zeroes the upper 32 bits of `X0`.

Special registers and state:

- `SP`: stack pointer.
- `PC`: program counter (not an ordinary general-purpose register).
- `PSTATE`: processor state fields.
- System registers such as `SCTLR_EL1` and `VBAR_EL1`.

### 3.3 The program counter

Software cannot freely read or write `PC` with ordinary register moves. Control flow changes through instructions:

| Instruction | Meaning |
|:--|:--|
| `B` | Branch |
| `BL` | Branch with link |
| `BR` | Branch to the address in a register |
| `RET` | Return from a subroutine |
| `ERET` | Return from an exception (also restores processor state) |

[⬆ Back to contents](#-table-of-contents)

---

## 4. Exception Levels (EL0–EL3)

AArch64 defines four Exception Levels. A higher number means more architectural privilege.

```text
   Highest privilege
        ^     +----------------------+
        |     | EL3  Secure Monitor  |
        |     +----------------------+
        |     | EL2  Hypervisor      |
        |     +----------------------+
        |     | EL1  OS kernel       |
        |     +----------------------+
        |     | EL0  Applications    |
        |     +----------------------+
   Lowest privilege
```

These are the usual software roles, not a mandatory stack.

### 4.1 EL0: user applications

The lowest privilege. Runs Linux user-space programs, Android apps and services, QNX processes, libraries and runtimes.

EL0 code cannot, for example, change the translation-table base register or reconfigure privileged GIC registers. It asks the OS through approved interfaces such as system calls.

### 4.2 EL1: operating-system kernel

Runs the Linux kernel or QNX Neutrino, plus kernel memory management, scheduler, interrupt handling and (depending on the OS design) device drivers.

EL1 responsibilities include:

- Configuring stage-1 address translation.
- Managing process address spaces.
- Handling system calls, and exceptions and interrupts routed to EL1.
- Scheduling and synchronization.
- Controlling devices through drivers.

### 4.3 EL2: hypervisor

EL2 supports virtualization. A hypervisor uses it to manage guest operating systems: virtual CPUs, guest execution, memory virtualization and virtual interrupts.

```text
             +-----------------------+
             |    EL2 Hypervisor     |
             +-----------+-----------+
                         |
              +----------+----------+
              |                     |
       +------v------+       +------v------+
       | Guest OS A  |       | Guest OS B  |
       | EL1 / EL0   |       | EL1 / EL0   |
       +-------------+       +-------------+
```

Not every system uses EL2. Linux running directly on hardware may only use EL2 during early boot, or leave it unused.

### 4.4 EL3: Secure Monitor and highest-privilege firmware

EL3 handles transitions between Secure and Non-secure states. Typical software is secure monitor firmware, such as Trusted Firmware-A runtime (BL31). A Secure Monitor Call (`SMC`) is the usual way to request its services.

### 4.5 Summary

| Level | Typical role | Example software |
|:--|:--|:--|
| EL0 | Unprivileged applications | Browser, Android app, user process |
| EL1 | OS kernel | Linux or QNX kernel |
| EL2 | Hypervisor | KVM or a type-1 hypervisor |
| EL3 | Secure monitor firmware | TF-A BL31 |

### 4.6 Does every system use all four?

No. A simple system may run an OS at EL1 with no hypervisor. A virtualization platform uses EL2. A platform with secure firmware uses EL3.

> [!TIP]
> Always distinguish **architecturally defined**, **implemented by the core**, and **actually used by the platform**.

[⬆ Back to contents](#-table-of-contents)

---

## 5. Exception Levels are not security states

**Exception Level describes privilege. Security state describes the security domain.** They are separate dimensions. Arm TrustZone provides Secure and Non-secure states.

| Level | Secure state | Non-secure state |
|:--|:--:|:--:|
| EL0 | ✅ | ✅ |
| EL1 | ✅ | ✅ |
| EL2 | ✅ if implemented (Secure EL2) | ✅ |
| EL3 | ✅ | — |

> [!NOTE]
> Armv9-A systems with the Realm Management Extension (RME) add Realm and Root states, and EL3 then runs in Root state.

### 5.1 A common TrustZone arrangement

```text
     Non-secure state                Secure state
  +--------------------+        +--------------------+
  | EL0 Applications   |        | EL0 Trusted apps   |
  +--------------------+        +--------------------+
  | EL1 Linux kernel   |        | EL1 Trusted OS     |
  +--------------------+        +--------------------+
  | EL2 Hypervisor     |                  |
  +---------+----------+                  |
            |                             |
  +---------+-----------------------------+----------+
  |                EL3 Secure Monitor                |
  +--------------------------------------------------+
```

This is illustrative. Not every platform has a trusted OS or uses EL2.

### 5.2 Statements to avoid

- ❌ "EL0 means Non-secure."
- ❌ "EL1 means Secure."
- ❌ "EL3 is just kernel mode."

A typical Linux application runs at Non-secure EL0 and the kernel at Non-secure EL1.

[⬆ Back to contents](#-table-of-contents)

---

## 6. Current Exception Level and processor state

### 6.1 PSTATE

PSTATE holds processor state: condition flags, interrupt mask bits, stack-pointer selection and other controls. It is not a general-purpose register. Software accesses it through specific instructions and system registers, subject to privilege.

### 6.2 CurrentEL

`CurrentEL` reports the current Exception Level in bits `[3:2]`.

| Bits `[3:2]` | Level |
|:--:|:--:|
| `01` | EL1 |
| `10` | EL2 |
| `11` | EL3 |

```asm
MRS X0, CurrentEL
```

> [!WARNING]
> `CurrentEL` cannot be read from EL0: the instruction is UNDEFINED there. It also does not tell you the security state.

### 6.3 Interrupt mask bits

| Bit | Masks |
|:--:|:--|
| `D` | Debug exceptions |
| `A` | SError |
| `I` | IRQ |
| `F` | FIQ |

Masking follows the architecture's exception and routing rules. A masked interrupt is not necessarily lost: that depends on the source, controller state and routing.

### 6.4 Condition flags

`N` (negative), `Z` (zero), `C` (carry) and `V` (overflow) are set by instructions such as comparisons and used by conditional branches. They are unrelated to the Exception Level.

[⬆ Back to contents](#-table-of-contents)

---

## 7. Stack pointers and stack selection

The stack holds return information, local variables, saved registers, exception context and temporary data.

### 7.1 One stack pointer per level

AArch64 defines `SP_EL0`, `SP_EL1`, `SP_EL2` and `SP_EL3`. The currently selected one is accessed as `SP`. At EL1, software can use either `SP_EL0` or `SP_EL1`.

### 7.2 User stack vs kernel stack

```text
Before:   EL0 application     SP = SP_EL0 (user stack)
                 |
                 |  exception to EL1
                 v
After:    EL1 kernel          SP = SP_EL1 (kernel stack)
```

The kernel therefore does not have to run on the application's stack. The exact selection depends on the EL and the PSTATE stack-selection setting.

### 7.3 Why it matters

User-controlled stack contents could endanger privileged code. Operating systems commonly keep a kernel stack per thread, so each thread's kernel execution can be suspended and resumed safely.

### 7.4 SPSel

`SPSel` chooses, for the current level, between `SP_EL0` and that level's own `SP_ELx`. It cannot select an arbitrary level's stack pointer.

[⬆ Back to contents](#-table-of-contents)

---

## 8. What makes an operation privileged?

Some instructions and system-register accesses are allowed only at certain Exception Levels.

### 8.1 Examples

- Configuring address translation and translation-table base registers.
- Changing system control registers.
- Setting exception vector bases.
- Modifying interrupt-controller controls.
- Certain cache and TLB maintenance operations.
- Virtualization settings.

The kernel configures translation through `TTBR0_EL1`, `TTBR1_EL1`, `TCR_EL1`, `MAIR_EL1` and `SCTLR_EL1` (details in the MMU chapter).

### 8.2 When EL0 tries a privileged access

```text
EL0 application
      |  privileged system-register access
      v
CPU checks permission ---- allowed ----> operation proceeds
      |
      | not allowed
      v
Exception generated
      |
      v
Kernel (or higher-level) handler
```

This is commonly reported as an Undefined Instruction or a trapped system-register access, with details in the syndrome register. The class and target level depend on the instruction and configuration.

### 8.3 Privilege is layered, not unlimited

- EL1 does not have EL2's virtualization controls.
- EL1 does not have EL3's secure-monitor privileges.
- Non-secure code cannot freely access Secure-only resources.
- The MMU can restrict memory access even for privileged software.

[⬆ Back to contents](#-table-of-contents)

---

## 9. System registers

System registers control and report processor features.

### 9.1 Compared with general-purpose registers

| General-purpose registers | System registers |
|:--|:--|
| `X0`–`X30` | `SCTLR_EL1`, `VBAR_EL1`, `TTBR0_EL1`, … |
| Ordinary calculations and data | Control or report processor behavior |
| Normal execution rules | Restricted by Exception Level and configuration |
| Operands of arithmetic instructions | Accessed with `MRS` and `MSR` |

### 9.2 MRS and MSR

```asm
MRS X0, CurrentEL    // read: system register -> X0
MSR VBAR_EL1, X0     // write: X0 -> system register (privileged)
```

### 9.3 Registers to know

| Register | Purpose |
|:--|:--|
| `CurrentEL` | Current Exception Level |
| `SCTLR_EL1` | EL1 system control |
| `TTBR0_EL1`, `TTBR1_EL1` | Translation table bases |
| `TCR_EL1` | EL1 translation control |
| `MAIR_EL1` | Memory attribute encodings |
| `VBAR_EL1` | EL1 vector table base |
| `ELR_EL1` | Exception return address |
| `SPSR_EL1` | Saved processor state |
| `ESR_EL1` | Exception syndrome |
| `FAR_EL1` | Faulting virtual address |
| `HCR_EL2` | Hypervisor configuration |
| `SCR_EL3` | Secure configuration |

The `_ELx` suffix names the Exception Level the register belongs to. Not every register exists at every level.

[⬆ Back to contents](#-table-of-contents)

---

## 10. How an exception works

An **exception** is an event that interrupts normal sequential execution and transfers control to a handler. It includes system calls, interrupts, instruction and data faults, debug events and traps. It is not only "errors".

### 10.1 Two categories

| Category | Cause | Examples |
|:--|:--|:--|
| Synchronous | The instruction being executed | `SVC`, undefined instruction, memory fault |
| Asynchronous | Not tied to the current instruction | IRQ, FIQ, SError |

### 10.2 Source and target

The **source** is the context where the exception occurs. The **target** is the level that handles it.

```text
Source: EL0 application   Event: SVC                  Target: EL1 kernel
Source: EL1 kernel        Event: routed exception     Target: EL2 hypervisor
```

The target is set by the architecture and routing controls. It is not automatically "one level up".

### 10.3 Not always a problem

A system call is intentional, and an IRQ is normal operation. A data or instruction abort may indicate an invalid access or a translation or permission problem.

[⬆ Back to contents](#-table-of-contents)

---

## 11. Exception entry: what the CPU does

```text
 1. Determine the target EL
 2. Save the return address        -> ELR_ELx
 3. Save the previous state        -> SPSR_ELx
 4. Record the syndrome            -> ESR_ELx   (where one is provided)
 5. Record the fault address       -> FAR_ELx   (address-related faults)
 6. Change EL and processor state
 7. Select the stack pointer
 8. Jump to the exception vector
```

This is the architectural view. The internal implementation may do more.

### 11.1 Example: `SVC` from EL0 to EL1

| Before | After entry |
|:--|:--|
| Current EL = EL0 | Current EL = EL1 |
| `PC` at the `SVC` instruction | `ELR_EL1` = return address |
| User `PSTATE` | `SPSR_EL1` = previous `PSTATE` |
| `SP` = user stack | `ESR_EL1` = syndrome |

Execution then starts at the selected EL1 vector.

### 11.2 General registers are not saved automatically

> [!IMPORTANT]
> Hardware saves specific exception state only. It does **not** push `X0`–`X30` onto the kernel stack. The OS entry code must save what it needs.

If a handler overwrote `X0`–`X2` and returned without restoring them, the application would continue with corrupted state.

[⬆ Back to contents](#-table-of-contents)

---

## 12. Important exception registers

### 12.1 ELR_ELx: Exception Link Register

The address to return to after handling an exception taken to ELx (`ELR_EL1`, `ELR_EL2`, `ELR_EL3`). The exact value depends on the exception class. For `SVC`, execution resumes after the `SVC`.

### 12.2 SPSR_ELx: Saved Program Status Register

The saved processor state: previous execution state, Exception Level, stack selection, interrupt masks and condition flags. `ERET` restores from it.

### 12.3 ESR_ELx: Exception Syndrome Register

| Field | Meaning |
|:--|:--|
| `EC` (Exception Class) | General class of exception |
| `IL` (Instruction Length) | Instruction length, where applicable |
| `ISS` (Instruction Specific Syndrome) | Details that depend on `EC` |

For an AArch64 `SVC`, `EC` = `0x15` and `ISS` contains the `SVC` immediate.

### 12.4 FAR_ELx: Fault Address Register

The faulting virtual address, mainly for translation and memory-access faults. It is **not** meaningful for every exception.

### 12.5 VBAR_ELx: Vector Base Address Register

The base address of that level's exception vector table.

[⬆ Back to contents](#-table-of-contents)

---

## 13. Exception return with ERET

### 13.1 What it does

`ERET` takes the return address from `ELR_ELx`, restores processor state from `SPSR_ELx`, and resumes the context they describe: usually a lower EL, sometimes the same one.

### 13.2 The `SVC` round trip

```text
   EL0 application
         |
       SVC #imm
         v
   +---------------------+
   | Exception entry     |
   | ELR_EL1   saved     |
   | SPSR_EL1  saved     |
   | ESR_EL1   recorded  |
   +----------+----------+
              v
       EL1 kernel: handle request, restore registers
              |
            ERET
              v
   EL0 application continues
```

### 13.3 ERET vs RET

| Instruction | Purpose |
|:--|:--|
| `RET` | Ordinary subroutine return, usually via the link register |
| `ERET` | Exception return, restoring state from exception registers |

[⬆ Back to contents](#-table-of-contents)

---

## 14. SVC: requesting a service from the kernel

`SVC` (**Supervisor Call**) deliberately generates a synchronous exception so software can request a service from a more privileged level.

```asm
SVC #imm16    // 16-bit immediate encoded in the instruction
```

### 14.1 Why it exists

An EL0 application cannot access hardware or create processes by writing privileged registers. It asks through a controlled interface, and the OS validates the request.

### 14.2 SVC does not perform the service

`SVC` only causes the transition. The kernel does the work:

```text
Application wants to write to a file
  -> library prepares syscall arguments
  -> SVC
  -> kernel exception handler runs
  -> kernel reads the syscall number
  -> validates arguments and permissions
  -> performs the write
  -> returns the result
```

### 14.3 The immediate is not the syscall number

The immediate appears in the syndrome, and an OS may use it for its own conventions. Linux AArch64 puts the **syscall number in `X8`**.

[⬆ Back to contents](#-table-of-contents)

---

## 15. System call walkthrough

An application calls:

```c
write(1, buffer, length);
```

### 15.1 Linux AArch64 syscall convention

| Register | Purpose | For `write` |
|:--|:--|:--|
| `X8` | Syscall number | 64 |
| `X0` | Argument 1 / return value | file descriptor |
| `X1` | Argument 2 | buffer address |
| `X2` | Argument 3 | byte count |
| `X3`–`X5` | Arguments 4–6 | unused |

Syscall numbers are an OS ABI detail, not an Arm constant.

### 15.2 Assembly

```asm
// Assumes X0 = fd, X1 = buffer, X2 = count
MOV X8, #64      // Linux AArch64 number for write
SVC #0
// X0 now holds the result
```

### 15.3 Step by step

1. The application runs at EL0.
2. It places the syscall number and arguments in registers.
3. It executes `SVC`, normally handled at EL1.
4. Hardware saves the return address and state, and records the syndrome.
5. Kernel entry code saves general-purpose registers.
6. The kernel reads the syscall number and dispatches.
7. It validates arguments and permissions, then does the work (filesystem, terminal driver, pipe, …).
8. It places the result in `X0`.
9. It restores the user context and executes `ERET`.
10. The application resumes after the `SVC`.

### 15.4 A system call is not necessarily a context switch

A system call moves execution from user to kernel mode. The kernel may return straight to the same thread. A context switch happens only if the scheduler chooses another thread, for example when the current one blocks on I/O.

[⬆ Back to contents](#-table-of-contents)

---

## 16. Other ways exceptions can happen

### 16.1 IRQ

The normal interrupt request, usually from a peripheral through the GIC: UART receives data → interrupt asserted → GIC prioritizes and signals it → CPU takes the IRQ if eligible → handler runs.

### 16.2 FIQ

A separate interrupt exception type with its own routing and masking. It is not automatically higher priority than every IRQ: that also depends on GIC and platform configuration.

### 16.3 SError

An asynchronous system error, for example from the memory system. Sources and behavior are implementation-dependent.

### 16.4 Aborts and undefined instructions

- **Instruction Abort:** an instruction fetch fails, for example on a translation or permission fault.
- **Data Abort:** a load or store faults (translation failure, permission violation, some external memory errors).
- **Undefined Instruction:** the instruction or operation is not available in the current context.

### 16.5 Summary

| Exception | Meaning |
|:--|:--|
| `SVC` | Request to the OS |
| `HVC` | Hypervisor call |
| `SMC` | Secure Monitor call |
| IRQ | Interrupt request |
| FIQ | Fast interrupt request |
| SError | Asynchronous system error |
| Instruction Abort | Fetch fault |
| Data Abort | Data access fault |
| Undefined Instruction | Invalid or unavailable operation |

[⬆ Back to contents](#-table-of-contents)

---

## 17. Exception vector table and VBAR_ELx

### 17.1 What it is

A table of handler entry points. Each level that takes exceptions has its own, located by `VBAR_EL1`, `VBAR_EL2` or `VBAR_EL3`.

### 17.2 Organization

16 slots, `0x80` bytes (32 instructions) apart. The table is aligned to 2 KB.

| Exception taken from | Sync | IRQ | FIQ | SError |
|:--|:--:|:--:|:--:|:--:|
| Current EL, using `SP_EL0` | `0x000` | `0x080` | `0x100` | `0x180` |
| Current EL, using `SP_ELx` | `0x200` | `0x280` | `0x300` | `0x380` |
| Lower EL, AArch64 | `0x400` | `0x480` | `0x500` | `0x580` |
| Lower EL, AArch32 | `0x600` | `0x680` | `0x700` | `0x780` |

### 17.3 Why separate slots?

The entry code knows the exception type and source immediately. Slots usually hold small assembly stubs that branch to larger common handlers.

### 17.4 Setting VBAR_EL1

```asm
// X0 = address of a 2 KB-aligned vector table
MSR VBAR_EL1, X0
ISB               // make the change visible to later instructions
```

[⬆ Back to contents](#-table-of-contents)

---

## 18. Exception routing and the role of EL2/EL3

> [!WARNING]
> "EL0 exceptions go to EL1, EL1 to EL2, EL2 to EL3" is **not** a general rule.

The target depends on the exception type, source level, implemented features, routing controls set by higher-privilege software, and security state.

### 18.1 Direct Linux system

```text
EL0 Linux applications --SVC--> EL1 Linux kernel
```

### 18.2 Virtualized system

```text
EL0 guest application
        |
EL1 guest kernel
        |  trapped operation
        v
EL2 hypervisor   -> inspect or emulate, enforce isolation, resume guest
```

Only selected sensitive operations trap. Most guest instructions run directly on hardware.

### 18.3 Secure Monitor

```text
Non-secure software --SMC--> EL3 Secure Monitor --> Secure service, then return
```

[⬆ Back to contents](#-table-of-contents)

---

## 19. AArch32 modes vs AArch64 Exception Levels

AArch32 uses processor modes: User, System, Supervisor (SVC), Abort, Undefined, IRQ, FIQ (plus Hyp and Monitor where implemented). AArch64 uses EL0–EL3.

### 19.1 Why they differ

AArch64 has a revised exception model, not renamed modes. AArch32 has banked registers and mode-specific behavior that work differently.

### 19.2 Rough mapping (not one-to-one)

| AArch32 | AArch64 |
|:--|:--|
| User mode | EL0 |
| Privileged OS execution, commonly SVC mode | EL1 |
| Hyp mode | EL2 |
| Monitor mode | EL3 |

### 19.3 Two meanings of "SVC"

- **SVC mode** is an AArch32 processor mode.
- **`SVC`** is an instruction that raises a Supervisor Call exception. AArch64 has the instruction but no "SVC mode".

[⬆ Back to contents](#-table-of-contents)

---

## 20. How Linux uses the privilege architecture

Applications run at EL0. In a typical non-virtualized system the kernel runs at EL1 and manages processes, virtual memory, scheduling, drivers, interrupts, filesystems and networking.

### 20.1 System call path

```text
+-------------------------------+
| Application (EL0): write()    |
+---------------+---------------+
                v
+-------------------------------+
| C library: set X8, X0-X5      |
+---------------+---------------+
                v
+-------------------------------+
| SVC                           |
+---------------+---------------+
                v
+-------------------------------+
| CPU: ELR_EL1, SPSR_EL1, ESR   |
+---------------+---------------+
                v
+-------------------------------+
| Linux entry: save registers   |
+---------------+---------------+
                v
+-------------------------------+
| Dispatch, validate, execute   |
+---------------+---------------+
                v
+-------------------------------+
| Restore context, ERET         |
+---------------+---------------+
                v
+-------------------------------+
| Application resumes (EL0)     |
+-------------------------------+
```

### 20.2 Invalid memory access

The MMU detects an unmapped or forbidden access, and the CPU takes a Data Abort, commonly to EL1. Using `ESR_EL1` and `FAR_EL1`, the kernel may:

- Map or allocate a page (for example, demand paging) and retry.
- Deliver `SIGSEGV` if the access is invalid.
- Terminate the process if it cannot recover.

### 20.3 Interrupts

A device raises an interrupt independently of the running code. The GIC manages and signals it. If it is eligible and routed to EL1, the CPU takes an IRQ through the EL1 vector table, and the handler services the source. The GIC and the CPU exception logic cooperate but are separate components.

[⬆ Back to contents](#-table-of-contents)

---

## 21. Practical assembly examples

These are fragments, not complete boot code, and need a suitable privilege level.

| Task | Code |
|:--|:--|
| Read current EL (EL1 or higher) | `MRS X0, CurrentEL` |
| Read a system register | `MRS X1, SCTLR_EL1` |
| Set the vector base | `MSR VBAR_EL1, X0` then `ISB` |
| Raise a Supervisor Call | `SVC #0` |
| Return from an exception | `ERET` |
| Return from a function | `RET` |

To turn `CurrentEL` into a number:

```asm
MRS X0, CurrentEL
LSR X0, X0, #2      // X0 = 1, 2 or 3
```

[⬆ Back to contents](#-table-of-contents)

---

## 22. Common misconceptions

| ❌ Myth | ✅ Reality |
|:--|:--|
| EL0 is the same as Non-secure | Privilege and security state are separate |
| EL3 is the Linux kernel mode | Linux normally runs at EL1; EL3 is for the Secure Monitor |
| Every system uses EL2 and EL3 | A platform may not use them |
| Every exception goes to the next higher EL | Type, routing and configuration decide |
| `SVC` executes the kernel service | It raises an exception; the handler does the work |
| The CPU saves all registers on entry | Only specific exception state; software saves the rest |
| The `SVC` immediate is the syscall number | Linux uses `X8` |
| `RET` and `ERET` are interchangeable | Function return vs exception return |
| EL1 can do anything | EL2, EL3, security state and permissions still limit it |
| A system call always switches process | The same thread may return immediately |

[⬆ Back to contents](#-table-of-contents)

---

## 23. Key terminology and register summary

### 23.1 Terminology

| Term | Meaning |
|:--|:--|
| Exception Level (EL) | Architectural privilege level |
| AArch64 | 64-bit Arm execution state |
| PSTATE | Architectural processor state |
| Secure / Non-secure | TrustZone security states |
| SVC / HVC / SMC | Calls to the OS / hypervisor / Secure Monitor |
| IRQ / FIQ | Interrupt / fast interrupt exceptions |
| SError | Asynchronous system error |
| ERET | Exception return instruction |

### 23.2 Register quick reference

| Register | Type | Purpose |
|:--|:--|:--|
| `CurrentEL` | Read-only | Current EL |
| `SPSel` | Control | Select stack pointer |
| `SP_EL0`–`SP_EL3` | Stack pointers | One per level |
| `ELR_ELx` | Exception state | Return address |
| `SPSR_ELx` | Exception state | Saved processor state |
| `ESR_ELx` | Information | Syndrome |
| `FAR_ELx` | Information | Fault address |
| `VBAR_ELx` | Control | Vector table base |
| `HCR_EL2` | Control | Hypervisor configuration |
| `SCR_EL3` | Control | Secure configuration |

[⬆ Back to contents](#-table-of-contents)

---

## 24. Knowledge check

Answer first, then open each block.

<details><summary><b>1.</b> Why does a processor need privilege levels?</summary>

To stop applications from damaging the kernel, each other or the hardware.
</details>
<details><summary><b>2.</b> What is the difference between AArch64 and EL1?</summary>

AArch64 is an execution state; EL1 is a privilege level.
</details>
<details><summary><b>3.</b> At which level does a Linux application typically run?</summary>

EL0.
</details>
<details><summary><b>4.</b> At which level does the Linux kernel typically run?</summary>

EL1.
</details>
<details><summary><b>5.</b> What is EL2 used for?</summary>

Hypervisors and virtualization.
</details>
<details><summary><b>6.</b> What is EL3 commonly used for?</summary>

Secure Monitor firmware.
</details>
<details><summary><b>7.</b> Are Exception Levels and security states the same?</summary>

No. One is privilege, the other is the security domain.
</details>
<details><summary><b>8.</b> What does CurrentEL report?</summary>

The current Exception Level, in bits [3:2].
</details>
<details><summary><b>9.</b> What is the difference between SP_EL0 and SP_EL1?</summary>

Commonly the user stack pointer and the kernel stack pointer.
</details>
<details><summary><b>10.</b> Why can't EL0 modify SCTLR_EL1?</summary>

It is privileged; the attempt raises an exception.
</details>
<details><summary><b>11.</b> Synchronous vs asynchronous exception?</summary>

Synchronous comes from the executing instruction; asynchronous arrives independently of it.
</details>
<details><summary><b>12.</b> What does ELR_EL1 store?</summary>

The return address.
</details>
<details><summary><b>13.</b> What does SPSR_EL1 store?</summary>

The previous processor state.
</details>
<details><summary><b>14.</b> What is in ESR_EL1?</summary>

Exception class, instruction length and class-specific details.
</details>
<details><summary><b>15.</b> When is FAR_EL1 useful?</summary>

For address-related faults where it is valid.
</details>
<details><summary><b>16.</b> What is VBAR_EL1 for?</summary>

It holds the EL1 vector table base.
</details>
<details><summary><b>17.</b> Are all general registers saved automatically?</summary>

No. Software saves them.
</details>
<details><summary><b>18.</b> What does SVC do?</summary>

Raises a synchronous exception to request a service.
</details>
<details><summary><b>19.</b> Is the SVC immediate the Linux syscall number?</summary>

No. The number is in X8.
</details>
<details><summary><b>20.</b> What does ERET do?</summary>

Returns from an exception using ELR and SPSR.
</details>
<details><summary><b>21.</b> RET vs ERET?</summary>

RET returns from a function; ERET from an exception, restoring state.
</details>
<details><summary><b>22.</b> Does every system call cause a context switch?</summary>

No.
</details>
<details><summary><b>23.</b> Why might a guest OS cause an exception to EL2?</summary>

It attempted an operation the hypervisor configured to trap.
</details>
<details><summary><b>24.</b> AArch32 SVC mode vs the SVC instruction?</summary>

One is a processor mode; the other is an instruction that raises an exception.
</details>

### Practical reasoning exercises

**A. Service request.** A Linux application at EL0 executes `SVC`. Which exception is raised, who handles it, which registers hold the return address and state, and how does execution return?

<details><summary>Model answer</summary>

A synchronous Supervisor Call, handled at EL1. `ELR_EL1` holds the return address and `SPSR_EL1` the state. The kernel restores registers and executes `ERET`.
</details>

**B. Invalid access.** An application reads an unmapped address. What detects it, what exception results, which registers help, and what might Linux do?

<details><summary>Model answer</summary>

The MMU detects it, causing a Data Abort. The kernel reads `ESR_EL1` and `FAR_EL1`, then maps the page if the access is legitimate, or sends `SIGSEGV`.
</details>

**C. Virtualization.** A guest OS attempts an operation configured to trap. Why does it trap, which level handles it, what can the hypervisor do, and why don't all instructions trap?

<details><summary>Model answer</summary>

Trap controls at EL2 catch it. The hypervisor emulates, allows or denies it, then resumes the guest. Trapping everything would be very slow and is unnecessary for isolation.
</details>

**D. Exception state.** Why are both `ELR_EL1` and `SPSR_EL1` needed?

<details><summary>Model answer</summary>

One says **where** to resume, the other **in what state**. Neither contains the other's information.
</details>

[⬆ Back to contents](#-table-of-contents)

---

## 25. What comes next?

The next chapter is **Part 3: MMU and Virtual Memory**. Topics:

1. Physical vs virtual addresses.
2. Why operating systems use virtual memory.
3. MMU architecture and translation regimes.
4. Translation tables and page-table entries.
5. Translation levels.
6. Pages and block mappings.
7. TLB operation.
8. ASIDs and address-space isolation.
9. Memory permissions and access control.
10. Kernel and user address spaces.
11. Translation and permission faults.
12. How Linux manages process memory.

```text
EL0 application
      |  accesses a virtual address
      v
MMU: translation + permission checks
      |
      v
Physical memory
```

**Key idea:** Exception Levels control *who is executing and with what privilege*. The MMU controls *how addresses are translated and whether access is permitted*. Together they provide process isolation.

[⬆ Back to contents](#-table-of-contents)

---

## 26. References and further reading

1. [Arm Architecture Reference Manual for A-profile architecture](https://developer.arm.com/documentation/ddi0487/latest/)
2. [Arm Cortex-A Series Programmer's Guide for Armv8-A](https://developer.arm.com/documentation/den0024/latest/)
3. [Arm Developer: Architecture](https://developer.arm.com/Architectures)
4. [Trusted Firmware-A documentation](https://trustedfirmware-a.readthedocs.io/)
5. [Linux kernel documentation](https://docs.kernel.org/)
6. [Linux arm64 documentation](https://docs.kernel.org/arch/arm64/)

### How to use them

- Use the Architecture Reference Manual for exact rules.
- Use the Programmer's Guide for a more approachable explanation.
- Read Linux arm64 entry code after you understand the model.
- Use the processor's Technical Reference Manual for implementation details.

> **Study rule:** Separate architectural guarantees from OS conventions. EL0 and EL1 are architectural; running Linux applications at EL0 and the kernel at EL1 is a software configuration.

[⬆ Back to contents](#-table-of-contents)
