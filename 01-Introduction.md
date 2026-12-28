# Cortex-A Architecture — Part 1: Introduction and Fundamentals

> **Study notes · Arm Cortex-A · Part 1 of 10**
>
> This chapter builds the mental model for the rest of the Cortex-A roadmap: what Cortex-A is, where it fits in an Arm-based system, how the families evolved, and the ideas behind AArch32 and AArch64.
>
> **Scope:** an architectural introduction. Exception Levels, MMU, caches, GIC, TrustZone, virtualization and boot firmware are covered in detail in later chapters.

## ⚡ One-page summary

| Idea | Remember |
|:--|:--|
| Cortex-A | A family of application-class **CPU cores** |
| SoC | The **whole chip** that integrates those cores |
| Armv8-A vs Cortex-A53 | **Architecture** (rules) vs **core** (implementation) |
| A / R / M | Application / Real-time / Microcontroller |
| MMU and TLB | Address translation and its cache |
| AArch64 | 64-bit state, `X0`–`X30`, A64 instruction set |
| ISA vs microarchitecture | **What** the CPU does vs **how** it does it |

---

## 📚 Table of contents

**🧭 Part A: The big picture**

- [1. Learning objectives](#1-learning-objectives)
- [2. The big picture: what is Cortex-A?](#2-the-big-picture-what-is-cortex-a)
- [3. Arm, Arm architecture, Cortex, and SoC: what is the difference?](#3-arm-arm-architecture-cortex-and-soc-what-is-the-difference)
- [4. Why does Cortex-A exist?](#4-why-does-cortex-a-exist)
- [5. Cortex-A vs Cortex-R vs Cortex-M](#5-cortex-a-vs-cortex-r-vs-cortex-m)

**🧩 Part B: Inside the hardware**

- [6. Where Cortex-A sits inside an SoC](#6-where-cortex-a-sits-inside-an-soc)
- [7. A simplified Cortex-A system architecture](#7-a-simplified-cortex-a-system-architecture)
- [8. The main architectural building blocks](#8-the-main-architectural-building-blocks)
- [9. Cortex-A processor families](#9-cortex-a-processor-families)

**🏛️ Part C: Architecture and execution**

- [10. ARM architecture versions: Armv7-A, Armv8-A, and Armv9-A](#10-arm-architecture-versions-armv7-a-armv8-a-and-armv9-a)
- [11. AArch32 vs AArch64](#11-aarch32-vs-aarch64)
- [12. Instruction set architecture and RISC](#12-instruction-set-architecture-and-risc)

**💻 Part D: Software and systems**

- [13. How software uses a Cortex-A processor](#13-how-software-uses-a-cortex-a-processor)
- [14. Cortex-A in Linux, Android, QNX, and automotive systems](#14-cortex-a-in-linux-android-qnx-and-automotive-systems)
- [15. Cortex-A compared with a typical Cortex-M system](#15-cortex-a-compared-with-a-typical-cortex-m-system)

**📝 Part E: Review and next steps**

- [16. Common misconceptions](#16-common-misconceptions)
- [17. Key terminology](#17-key-terminology)
- [Self-check questions](#self-check-questions)
- [18. What comes next?](#18-what-comes-next)
- [19. References and further reading](#19-references-and-further-reading)

---

## 1. Learning objectives

After studying this chapter, you should be able to:

- Explain what a Cortex-A processor is and what class of problems it is designed to solve.
- Distinguish the **Arm architecture**, a **Cortex-A processor core**, and a complete **System-on-Chip (SoC)**.
- Explain why Cortex-A systems commonly run rich operating systems such as Linux, Android, and QNX.
- Compare the design goals of Cortex-A, Cortex-R, and Cortex-M.
- Recognize the roles of the MMU, caches, GIC, memory controller, interconnect, and peripheral controllers.
- Distinguish an architecture version (for example, Armv8-A) from a processor implementation (for example, Cortex-A53).
- Explain the difference between AArch32 and AArch64 at a high level.
- Understand why a 64-bit processor is not simply a 32-bit processor with wider registers.
- Follow the broad path from an application through an operating system to hardware.

### Prerequisite knowledge

You do not need to know every detail of Cortex-M, but it helps to understand:

- CPU registers, instructions, and the fetch/decode/execute concept.
- Interrupts and exceptions.
- SRAM, Flash, and memory-mapped peripherals.
- Basic C/C++ compilation and linking.
- The purpose of an operating system and a device driver.

[⬆ Back to contents](#-table-of-contents)

---

## 2. The big picture: what is Cortex-A?

**Arm Cortex-A is a family of processor cores designed for application-class computing.** These cores are intended to run complex software stacks, often including a rich operating system, multiple user applications, networking, graphics, multimedia, and—in some systems—virtual machines.

Examples of devices that may use Cortex-A cores include:

- Smartphones and tablets.
- Single-board computers and embedded Linux devices.
- Network equipment and gateways.
- Automotive infotainment and cockpit systems.
- Advanced driver-assistance and domain-controller platforms.
- Industrial computers and human-machine interfaces.

The key idea is that Cortex-A is designed for systems where many software components must coexist safely and efficiently.

### 2.1 What does “application-class” mean?

An application-class system usually needs more than a loop that reads sensors and updates outputs. It may need to:

- Run several independent processes.
- Give each process its own protected address space.
- Load and execute programs dynamically.
- Support filesystems and networking.
- Manage large amounts of RAM and storage.
- Run complex graphical interfaces.
- Share processor time between many tasks.
- Isolate failures and restrict access to sensitive resources.
- Run a hypervisor and multiple guest operating systems.

These requirements strongly influence the processor architecture.

For example, imagine an automotive cockpit computer running:

- A graphical instrument cluster.
- Navigation.
- Bluetooth connectivity.
- Audio services.
- A diagnostic service.
- A Linux-based application environment.
- A separate guest operating system for another function.

The processor must support the mechanisms that allow these components to share the same physical hardware while remaining separated and coordinated.

### 2.2 Cortex-A is a processor core, not the whole computer

A Cortex-A core is one component of a larger chip. It does not, by itself, provide every feature required by a complete computer.

A typical system also needs memory, interconnects, interrupt controllers, timers, peripheral controllers, and often graphics or multimedia accelerators.

Keep this distinction in mind throughout the course:

> **Cortex-A is the CPU core architecture family. The SoC is the complete chip that integrates one or more CPU cores with the rest of the system.**

[⬆ Back to contents](#-table-of-contents)

---

## 3. Arm, Arm architecture, Cortex, and SoC: what is the difference?

These terms are related, but they are not interchangeable.

### 3.1 Arm

**Arm** is the company that develops and licenses processor IP and the Arm architecture. Semiconductor companies can license Arm technology and build products around it.

### 3.2 Arm architecture

The **Arm architecture** defines the programmer-visible rules that software relies on. These include:

- The instruction set and instruction encodings.
- General-purpose registers and architectural state.
- System registers and their defined behavior.
- Exception and privilege mechanisms.
- Memory-management architecture.
- Memory ordering rules.
- Security and virtualization architectural features.

An architecture specification defines what a compliant processor must do. It does not require every processor to use the same internal pipeline, cache size, or physical layout.

### 3.3 Cortex-A

**Cortex-A** is a family of processor core designs based on Arm architecture profiles and versions.

Examples include Cortex-A53, Cortex-A55, Cortex-A72, and Cortex-A76.

A Cortex-A core is a particular implementation of an architecture. Different cores can implement the same architecture version while having different microarchitectures and performance characteristics.

### 3.4 SoC — System-on-Chip

An **SoC** integrates major parts of a computer into one chip. Depending on the product, it can include:

- One or more Cortex-A CPU cores.
- GPU.
- Memory controller.
- Cache-coherent interconnect.
- GIC interrupt controller.
- DMA controllers.
- Ethernet, USB, PCIe, SPI, I²C, UART, and other interfaces.
- Video and image-processing accelerators.
- Security and cryptographic blocks.
- Debug and trace components.

### 3.5 The relationship

``` text
Arm (company)
   |
   +-- Defines and licenses the Arm architecture
   |       |
   |       +-- Armv7-A
   |       +-- Armv8-A
   |       +-- Armv9-A
   |
   +-- Develops processor IP
           |
           +-- Cortex-A53
           +-- Cortex-A55
           +-- Cortex-A72
           +-- Cortex-A76
                    |
                    v
             Integrated by a chip vendor
                    |
                    v
              Complete SoC
                    |
                    +-- CPU cores
                    +-- GPU
                    +-- Memory system
                    +-- Interrupt controller
                    +-- Peripherals
                    +-- Interconnect
```

> [!IMPORTANT]
> A chip vendor can combine Arm CPU IP with its own or third-party components and create a complete SoC. The SoC’s exact composition depends on the product.

[⬆ Back to contents](#-table-of-contents)

---

## 4. Why does Cortex-A exist?

The easiest way to understand Cortex-A is to consider the architectural requirements of a rich operating system.

### 4.1 Multiple applications must run independently

Suppose a device is running a browser, a media player, and a background network service.

Each application should behave as if it owns its own memory. A bug in one application should not normally allow it to overwrite another application’s memory.

This requires hardware support for memory protection and address translation.

Cortex-A systems therefore commonly use an **MMU (Memory Management Unit)**. The MMU translates virtual addresses used by software into physical addresses and checks access permissions.

We will study the MMU, page tables, and TLB in a later chapter.

### 4.2 Applications must not control the whole machine

An ordinary application should not be able to:

- Reconfigure the interrupt controller.
- Change page tables.
- Access arbitrary physical memory.
- Reprogram critical system registers.
- Disable system-wide protection mechanisms.

The processor therefore provides privilege levels and controlled transitions between less-privileged and more-privileged software.

In AArch64, the major Exception Levels are EL0, EL1, EL2, and EL3. Their detailed roles are covered in the next chapter.

### 4.3 The processor must support many simultaneous activities

A modern operating system may manage hundreds of threads. The CPU does not necessarily execute all of them simultaneously on one core. Instead, the scheduler selects which thread runs and for how long.

With multiple cores, several threads can execute at the same time.

The architecture and SoC must support:

- Multiple processing cores.
- Interrupt delivery.
- Timers.
- Synchronization.
- Coherent or explicitly managed memory sharing.

### 4.4 The system needs a rich memory hierarchy

Modern processors are much faster than external DRAM. Caches reduce the average time needed to access frequently used instructions and data.

Cortex-A systems therefore commonly use multiple cache levels and a sophisticated memory system.

This improves performance, but it introduces topics such as cache coherency, cache maintenance, and memory ordering.

### 4.5 The system may need virtualization and security isolation

Some platforms need multiple operating systems on one SoC. Others need a protected environment for cryptographic keys or trusted services.

Arm application-class architectures provide architectural support for virtualization and security mechanisms. The exact features available depend on the architecture version and processor implementation.

### 4.6 Summary: requirements and architectural mechanisms

| System requirement                 | Architectural mechanism                          |
|:-----------------------------------|:-------------------------------------------------|
| Isolate application memory         | MMU and virtual memory                           |
| Restrict privileged operations     | Exception Levels and privilege checks            |
| Respond to hardware events         | Exception mechanism and interrupt controller     |
| Improve average memory performance | Cache hierarchy                                  |
| Coordinate multiple CPU cores      | Synchronization and coherency mechanisms         |
| Run guest operating systems        | Virtualization extensions and hypervisor support |
| Isolate sensitive operations       | Security architecture, including TrustZone       |

These mechanisms are not independent. They cooperate to make a rich operating system possible.

[⬆ Back to contents](#-table-of-contents)

---

## 5. Cortex-A vs Cortex-R vs Cortex-M

Arm’s Cortex processor families target different classes of systems. The distinction is primarily about design goals and intended workloads—not simply clock frequency.

### 5.1 Cortex-A — Application processors

Cortex-A is designed for application-class systems.

Typical characteristics include:

- Support for rich operating systems.
- MMU-based virtual memory on the relevant application-class implementations.
- User and privileged execution.
- Sophisticated cache hierarchies.
- Multicore configurations in many products.
- Advanced exception and interrupt architecture.
- Optional or architecture-dependent security and virtualization features.

Typical software includes Linux, Android, and QNX.

### 5.2 Cortex-R — Real-time processors

Cortex-R is designed for systems that need high performance with predictable real-time behavior and safety-oriented features.

Typical application areas include:

- Storage controllers.
- Automotive control systems.
- Industrial control.
- Safety-related processing.
- Real-time communication and signal processing.

Depending on the core, Cortex-R implementations may provide tightly coupled memories, deterministic interrupt response characteristics, and hardware features useful for safety and reliability.

Cortex-R is not simply a slower Cortex-A. It is designed around a different set of priorities.

### 5.3 Cortex-M — Microcontrollers

Cortex-M is designed for microcontroller-class systems.

Typical characteristics include:

- A simpler programming and system model than application-class processors.
- Low interrupt latency and efficient exception handling.
- Common use in bare-metal firmware and RTOS-based applications.
- Integration into microcontrollers with Flash, SRAM, timers, GPIO, ADC, UART, SPI, and other peripherals.
- A memory-protection unit on some implementations; an MPU is not the same as a full virtual-memory MMU.

Typical software includes bare-metal applications, FreeRTOS, Zephyr, and other RTOSs.

### 5.4 Comparison table

| Characteristic       | Cortex-A                                | Cortex-R                            | Cortex-M                             |
|:---------------------|:----------------------------------------|:------------------------------------|:-------------------------------------|
| Main target          | Application computing                   | Real-time computing                 | Microcontrollers                     |
| Typical software     | Linux, Android, QNX                     | RTOS or specialized software        | Bare metal, RTOS                     |
| Virtual memory       | Commonly supported through an MMU       | Depends on implementation           | Generally no full virtual-memory MMU |
| Memory protection    | MMU and privilege mechanisms            | Implementation-dependent protection | MPU on some cores                    |
| Real-time focus      | Not primarily deterministic real-time   | Strong real-time focus              | Strong MCU real-time focus           |
| Typical system scale | Complex SoC                             | Real-time SoC                       | MCU                                  |
| Common use           | Application processor, gateway, cockpit | Control and safety systems          | Sensor/control nodes                 |

### 5.5 A realistic system can combine different Cortex families

A vehicle does not have to choose only one Cortex family.

For example, a vehicle architecture could use:

``` text
                 Vehicle platform
                       |
          +------------+------------+
          |                         |
    Application SoC            Control MCU
          |                         |
      Cortex-A                   Cortex-R/M
          |                         |
    Linux / QNX              RTOS / firmware
          |                         |
  HMI, connectivity,          Deterministic
  application services       control functions
          |                         |
          +------ Vehicle networks -+
```

This is a conceptual example, not a fixed automotive architecture. The actual design depends on safety goals, latency requirements, cost, software architecture, and the selected silicon.

[⬆ Back to contents](#-table-of-contents)

---

## 6. Where Cortex-A sits inside an SoC

A CPU core is not directly connected to every peripheral by a dedicated wire. In a modern SoC, components communicate through an interconnect.

### 6.1 Main SoC components

**CPU cluster:** One or more CPU cores. A cluster may also include shared cache or other cluster-level logic.

**Cache system:** Stores recently used instructions and data to reduce average memory-access latency.

**Interconnect:** Carries transactions between initiators and targets. It may support ordering, arbitration, and coherency features.

**Memory controller:** Manages access to external DRAM, such as LPDDR or DDR memory.

**GIC (Generic Interrupt Controller):** Receives, prioritizes, and routes interrupts to processing elements. The GIC is a distinct hardware block in the system architecture; it is not simply another name for the CPU’s interrupt logic.

**DMA controller:** Transfers data between memory and peripherals, or between memory regions, without requiring the CPU to copy every byte itself.

**Peripheral controllers:** Implement interfaces such as UART, SPI, I²C, USB, Ethernet, PCIe, and storage interfaces.

**GPU and accelerators:** Perform specialized work such as graphics, video encoding/decoding, image processing, or AI inference.

### 6.2 CPU core vs CPU cluster

A **CPU core** is an individual processing unit capable of executing instructions.

A **CPU cluster** groups multiple cores and may contain shared resources. The exact organization differs between processor generations and SoC designs.

For example, a cluster may have:

- Several CPU cores.
- Private L1 instruction and data caches per core.
- A shared L2 cache.
- Coherency logic.
- Cluster-level interfaces to the wider SoC.

Do not assume that every Cortex-A cluster has exactly the same cache arrangement. Always check the technical reference manual for the specific core and SoC.

[⬆ Back to contents](#-table-of-contents)

---

## 7. A simplified Cortex-A system architecture

The following diagram is conceptual. It illustrates common relationships, not the exact internal implementation of every Cortex-A processor or SoC.

``` text
+---------------------------------------------+
|  Applications     Browser | HMI | Services  |
+----------------------+----------------------+
                       | system calls
+----------------------v----------------------+
|  Operating system           Linux / QNX     |
+----------------------+----------------------+
                       |
+----------------------v----------------------+
|  Cortex-A CPU                               |
|  Instruction unit | Execution units         |
|  Registers | MMU/TLB | L1 I-cache, D-cache  |
+----------------------+----------------------+
                       |
=======================+=======================  SoC interconnect
   |            |            |            |            |            |
+--+-----+  +---+----+  +----+---+  +-----+----+  +----+----+  +----+-----+
| Shared |  |  GIC / |  |  DMA   |  |   DRAM   |  | Periph- |  | Acceler- |
| cache  |  | Timers |  | engines|  |   ctrl   |  | erals   |  | ators    |
+--------+  +--------+  +--------+  +-----+----+  +---------+  +----------+
                                          |
                                   External DRAM
```

### 7.1 A simplified instruction/data path

At a high level:

1.  The CPU fetches instructions from its instruction cache or from the memory hierarchy.
2.  Instructions are decoded and executed by the core’s internal execution machinery.
3.  Loads and stores access memory through the memory system.
4.  The MMU translates virtual addresses and checks permissions when address translation is enabled.
5.  Cache and interconnect logic determine how memory transactions are serviced.
6.  Data may ultimately be fetched from or written to external DRAM.

The real implementation is more sophisticated: modern cores may fetch and execute multiple instructions, speculate, execute out of order, and use multiple internal queues and execution units. We will study those details in the performance chapter.

[⬆ Back to contents](#-table-of-contents)

---

## 8. The main architectural building blocks

This section introduces the major blocks. It is intentionally a preview; each will receive a dedicated explanation later.

### 8.1 CPU core

The CPU core executes instructions. Its architectural state includes general-purpose registers, program counter behavior, status state, and system registers.

Internally, a high-performance core may contain:

- Instruction fetch and decode logic.
- Branch prediction.
- Integer execution units.
- Load/store units.
- Floating-point and SIMD execution units.
- Reorder and scheduling structures.
- Register renaming and other microarchitectural structures.

The exact implementation depends on the core.

### 8.2 MMU — Memory Management Unit

The MMU provides address translation and memory access control.

A program normally uses virtual addresses. The MMU translates those addresses into physical addresses according to translation tables configured by privileged software.

Conceptually:

``` text
Application virtual address
           |
           v
          MMU
           |
      Translation
      + permission
        checking
           |
           v
     Physical address
           |
           v
       Memory system
```

The MMU is fundamental to process isolation and virtual memory.

### 8.3 TLB — Translation Lookaside Buffer

Page-table translation can require memory accesses. The TLB caches recently used address translations so that the processor does not need to walk the page tables for every memory access.

> [!NOTE]
> A TLB is a translation cache, not a data cache.

### 8.4 Cache hierarchy

Caches hold copies of recently used instructions and data.

Common levels include:

- **L1:** Usually very close to a core and typically split into instruction and data caches.
- **L2:** Often larger and may be private to a core or shared by a cluster, depending on the design.
- **L3:** Present in some SoCs as a larger shared last-level cache.

Not every Cortex-A processor or SoC has all three levels.

### 8.5 GIC — Generic Interrupt Controller

The GIC manages interrupt delivery in systems that use the Arm Generic Interrupt Controller architecture.

It supports functions such as:

- Receiving interrupts from peripherals.
- Managing interrupt priority.
- Enabling and disabling interrupts.
- Routing interrupts to processing elements.
- Supporting software-generated and inter-processor interrupts, depending on the GIC version and configuration.

The GIC and the CPU’s exception mechanism work together. The GIC identifies and signals an interrupt; the CPU takes the corresponding exception when the interrupt is eligible to be handled.

### 8.6 Memory controller

The memory controller manages access to external memory devices, commonly DRAM.

It handles the low-level requirements of the memory technology and coordinates transactions between the SoC and memory.

### 8.7 Interconnect

The interconnect connects CPU cores, caches, memory controllers, DMA engines, and peripherals.

Some Arm-based systems use AMBA-family interfaces and protocols, such as AXI and ACE/CHI-related coherency technologies, depending on the design generation and implementation.

### 8.8 DMA

DMA engines move data without requiring the CPU to perform every individual load/store operation.

DMA is useful for high-throughput peripherals such as Ethernet, storage, audio, and camera interfaces.

However, DMA introduces important questions about cache coherency and memory ownership. A later chapter will explain why a CPU may temporarily observe stale cached data if the software and hardware do not follow the required coherency or cache-maintenance rules.

### 8.9 Timers

Timers provide time-related events used by the operating system and applications.

They can support:

- Scheduler timekeeping.
- Timeouts.
- Periodic activities.
- High-resolution time measurement.

The Arm Generic Timer architecture is commonly used in application-class systems, but the exact timer integration depends on the SoC.

[⬆ Back to contents](#-table-of-contents)

---

## 9. Cortex-A processor families

Cortex-A is not one processor. It is a family of different core designs developed for different performance, power, and area targets.

Examples include:

| Core | Architecture | General positioning |
|:--|:--|:--|
| Cortex-A5 | Armv7-A | Earlier, low-power application-class core |
| Cortex-A7 | Armv7-A | Efficient application-class core |
| Cortex-A9 | Armv7-A | Earlier performance-oriented multicore-capable core |
| Cortex-A15 | Armv7-A | Earlier high-performance application core |
| Cortex-A17 | Armv7-A | Earlier performance-oriented application core |
| Cortex-A32 | Armv8-A | 32-bit application-class core |
| Cortex-A35 | Armv8-A | Very power-efficient 64-bit application core |
| Cortex-A53 | Armv8-A | Efficient 64-bit application core |
| Cortex-A55 | Armv8.2-A | Efficient 64-bit core, successor in the A5x line |
| Cortex-A57 | Armv8-A | Earlier high-performance 64-bit core |
| Cortex-A72 | Armv8-A | High-performance 64-bit core |
| Cortex-A73 | Armv8-A | High-performance efficiency-oriented core |
| Cortex-A75 | Armv8.2-A | High-performance 64-bit core |
| Cortex-A76 | Armv8.2-A | High-performance 64-bit core |
| Cortex-A77 | Armv8.2-A | High-performance 64-bit core |
| Cortex-A78 | Armv8.2-A | High-performance 64-bit core |
| Cortex-A510 | Armv9-A | Armv9-era efficiency core |
| Cortex-A710 | Armv9-A | Armv9-era performance/efficiency core |
| Cortex-A715 | Armv9-A | Armv9-era performance core |
| Cortex-A720 | Armv9.2-A | Later Armv9-era performance core |
| Cortex-A520 | Armv9.2-A | Later Armv9-era efficiency core |
| Cortex-A725 | Armv9.2-A | Later Armv9-era performance core |

This table is an orientation aid, not a complete product catalog or a substitute for the official product pages.

### 9.1 Big and LITTLE processing

Some SoCs combine different Cortex-A core designs in one CPU cluster or processor complex.

For example:

- High-performance cores can handle demanding workloads.
- More power-efficient cores can handle lighter workloads.

This is commonly associated with Arm’s DynamIQ and big.LITTLE concepts, depending on the generation and design.

Conceptual example:

``` text
             CPU complex
                  |
        +---------+---------+
        |                   |
  +-----v------+      +-----v------+
  | Performance|      | Efficiency |
  | cores      |      | cores      |
  +------------+      +------------+
        |                   |
        +---------+---------+
                  |
          Shared system resources
```

The operating system scheduler can place work on suitable cores based on performance, power, and system policy.

### 9.2 Why core names matter

Knowing the core name helps you identify the implementation, but it does not tell you everything about the complete SoC.

For a real platform, also identify:

- The exact SoC model.
- Number and type of CPU cores.
- Cache sizes and sharing topology.
- Supported architecture features.
- GIC version and integration.
- Memory-controller capabilities.
- Interconnect and coherency capabilities.
- Available security and virtualization features.

> [!TIP]
> Use the core’s technical reference manual and the SoC vendor’s documentation when you need implementation-specific details.

[⬆ Back to contents](#-table-of-contents)

---

## 10. ARM architecture versions: Armv7-A, Armv8-A, and Armv9-A

A frequent source of confusion is the difference between an architecture version and a processor core name.

- **Armv8-A** is an architecture profile/version.
- **Cortex-A53** is a particular processor core implementation.
- A Cortex-A53 implements the Armv8-A architecture.
- Another core can implement the same architecture while having a very different internal microarchitecture.

### 10.1 Architecture profiles

Arm architecture profiles are designed for different system needs. The suffix is meaningful:

- **A profile:** Application-class systems.
- **R profile:** Real-time systems.
- **M profile:** Microcontroller systems.

The profile determines the architectural environment and features relevant to that class of system.

### 10.2 Armv7-A

Armv7-A is a 32-bit application architecture.

Important characteristics include:

- AArch32 execution.
- The traditional ARM and Thumb instruction-set states.
- Application-class privilege and exception mechanisms.
- Virtual-memory support through the VMSA/MMU architecture.
- Support for operating systems such as Linux and Android on suitable platforms.

Examples of processors based on Armv7-A include Cortex-A9 and Cortex-A15.

### 10.3 Armv8-A

Armv8-A introduced AArch64, a 64-bit execution state, while also defining AArch32 support in implementations that include it.

Important concepts include:

- AArch64 execution state.
- AArch32 execution state where implemented.
- A 64-bit general-purpose register model in AArch64.
- A revised exception-level model in AArch64.
- Updated virtual-memory and translation architecture.
- Architectural support for virtualization and security features.

Examples include Cortex-A53, Cortex-A57, Cortex-A72, and many later cores.

### 10.4 Armv9-A

Armv9-A builds on the Armv8-A foundation and adds or advances architectural capabilities across security, performance, and vector processing.

Relevant areas include:

- Security enhancements.
- Scalable Vector Extension (SVE) and, in later implementations, SVE2 support.
- Continued evolution of virtualization and memory-system capabilities.
- New architectural features across successive revisions.

Do not assume that every Armv9-A feature is present in every Armv9-A processor. Features depend on the architecture revision and the implementation.

### 10.5 High-level comparison

| Area              | Armv7-A                               | Armv8-A                                 | Armv9-A                                                         |
|:------------------|:--------------------------------------|:----------------------------------------|:----------------------------------------------------------------|
| AArch32           | Yes                                   | Yes, where implemented                  | Compatibility and support depend on implementation and revision |
| AArch64           | No                                    | Yes                                     | Yes                                                             |
| Main significance | 32-bit application architecture       | Introduced 64-bit AArch64               | Further evolution of the application architecture               |
| Virtual memory    | Supported                             | Expanded and revised                    | Continued evolution                                             |
| Security          | Application-profile security features | TrustZone and architecture enhancements | Additional security enhancements                                |
| Vector processing | NEON on supported implementations     | NEON in AArch64 implementations         | SVE/SVE2 on implementations that support them                   |

### 10.6 Architecture version does not equal performance

A newer architecture version does not automatically mean every processor based on it is faster than every older processor.

Performance depends on many factors:

- Microarchitecture.
- Clock frequency.
- Number of cores.
- Pipeline width and depth.
- Branch prediction.
- Cache sizes and latency.
- Memory bandwidth.
- Manufacturing process.
- Power and thermal limits.
- Workload characteristics.

[⬆ Back to contents](#-table-of-contents)

---

## 11. AArch32 vs AArch64

This is one of the most important concepts to understand before studying the rest of Cortex-A.

**AArch32 and AArch64 are execution states defined by the Arm architecture.** They describe different programmer-visible execution environments.

They are not simply two names for a 32-bit and 64-bit physical processor.

### 11.1 AArch32

AArch32 is the 32-bit execution state.

Its general-purpose register model includes 32-bit registers, and its instruction-set environment includes the ARM and Thumb instruction sets in the relevant architecture versions.

AArch32 is associated with older 32-bit application software and remains relevant when studying legacy systems and compatibility.

### 11.2 AArch64

AArch64 is the 64-bit execution state introduced with Armv8-A.

Its main programmer-visible registers include the general-purpose registers, plus `SP` and `PC` (which are special registers, not general-purpose ones):

- `X0`–`X30`: 64-bit general-purpose registers.
- `W0`–`W30`: The lower 32-bit views of the corresponding X registers.
- `SP`: Stack pointer, with architectural rules depending on the current exception level and stack selection.
- `PC`: Program counter, used by the instruction execution model.

AArch64 uses the A64 instruction set.

### 11.3 X registers and W registers

AArch64 provides a useful relationship between 64-bit and 32-bit register views.

For example:

``` asm
LDR X0, =0x123456789ABCDEF0   // pseudo-instruction: loads a 64-bit constant
MOV W1, #0x1234               // also clears bits [63:32] of X1
```

- `X0` is a 64-bit register.
- `W1` refers to the lower 32 bits of `X1`.
- Writing a W register zeroes the upper 32 bits of the corresponding X register.

Conceptual view:

``` text
             X0 (64 bits)
    +--------------------------------+
    |       64-bit register          |
    +--------------------------------+
    63                              0

             W0 (32 bits)
                    +----------------+
                    | lower 32 bits  |
                    +----------------+
                    31              0
```

The W and X names are two views of the same architectural general-purpose register, not two independent registers.

### 11.4 AArch64 register overview

| Register | Purpose                                                                                                                                                            |
|:---------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| X0–X7    | Commonly used for function arguments and return values under the standard procedure-call convention                                                                |
| X8       | Indirect result location register under the standard procedure-call convention; also used for the Linux system-call number in the Linux AArch64 syscall convention |
| X9–X15   | Caller-saved temporary registers under the standard procedure-call convention                                                                                      |
| X16–X17  | Intra-procedure-call temporaries                                                                                                                                   |
| X18      | Platform register; its use is platform/ABI-specific                                                                                                                |
| X19–X28  | Callee-saved registers under the standard procedure-call convention                                                                                                |
| X29      | Commonly used as frame pointer                                                                                                                                     |
| X30      | Link register                                                                                                                                                      |
| SP       | Stack pointer                                                                                                                                                      |
| PC       | Program counter                                                                                                                                                    |

These are common AArch64 software conventions. The architecture defines the registers, while an ABI such as AAPCS64 defines conventions for using them across function calls.

### 11.5 AArch32 vs AArch64 summary

| Characteristic                 | AArch32                                                  | AArch64                                                                  |
|:-------------------------------|:---------------------------------------------------------|:-------------------------------------------------------------------------|
| Execution state                | 32-bit                                                   | 64-bit                                                                   |
| General-purpose register width | 32 bits                                                  | 64 bits (`X` view)                                                       |
| Main instruction set           | A32/T32, depending on implementation and execution state | A64                                                                      |
| Register naming                | R0–R15 in the classic model                              | X0–X30, W0–W30, SP                                                       |
| Addressing capability          | 32-bit architectural address model                       | 64-bit architectural address model, with implemented address size limits |
| Typical use                    | Legacy and 32-bit software                               | Modern 64-bit operating systems and applications                         |

### 11.6 Does AArch64 mean every address is 64 bits?

No. AArch64 defines a 64-bit execution state and 64-bit general-purpose registers, but the implemented virtual and physical address sizes are configurable architectural properties and are typically smaller than the full 64-bit range.

For example, a processor may implement a virtual address size of 48 bits rather than using all 64 bits as a valid virtual address.

This matters because:

- A 64-bit register can hold a 64-bit value.
- That does not mean every 64-bit value is a valid virtual address.
- The MMU uses the implemented translation configuration and address-size rules.

We will study this carefully in the MMU chapter.

### 11.7 Does AArch64 automatically mean a processor can run AArch32?

No. AArch32 support depends on the processor implementation and the implemented architecture features. Some 64-bit Arm processors support AArch32 at certain Exception Levels; others do not.

Always check the processor documentation and the system’s execution configuration.

[⬆ Back to contents](#-table-of-contents)

---

## 12. Instruction set architecture and RISC

### 12.1 What is an ISA?

An **Instruction Set Architecture (ISA)** is the interface between software and the processor.

It defines the instructions that software can execute and the architectural behavior of those instructions.

An ISA specifies things such as:

- Available instructions.
- Instruction encodings.
- Registers.
- Data types and operand sizes.
- Addressing behavior.
- Exceptions and system instructions.
- Memory ordering rules.

The ISA is different from the processor’s microarchitecture.

### 12.2 ISA vs microarchitecture

The ISA defines what the processor must do. The microarchitecture defines how a particular processor implementation does it.

For example, two cores can implement the same A64 instruction set but use different:

- Pipeline structures.
- Execution-unit counts.
- Branch predictors.
- Cache designs.
- Out-of-order execution mechanisms.
- Clock and power-management strategies.

``` text
             Software
                |
                v
      +---------------------+
      | Instruction Set     |
      | Architecture (ISA)  |
      +---------------------+
                |
       Implemented by different
          microarchitectures
          /              \
         v                v
  +-------------+  +-------------+
  | Cortex-A core|  | Cortex-A core|
  | design A     |  | design B     |
  +-------------+  +-------------+
```

### 12.3 What does RISC mean?

RISC stands for **Reduced Instruction Set Computer**.

Historically, RISC design emphasizes a relatively regular instruction set and a load/store programming model:

- Arithmetic and logical instructions generally operate on registers.
- Loads transfer data from memory into registers.
- Stores transfer data from registers to memory.
- Instructions have relatively regular formats compared with many historical CISC designs.

Arm is commonly described as a RISC architecture.

However, do not interpret “reduced” as “weak,” “simple internally,” or “one instruction always takes one clock cycle.”

Modern Cortex-A processors are internally complex. They may use:

- Deep or multi-stage pipelines.
- Multiple instruction decoders.
- Out-of-order execution.
- Speculative execution.
- Branch prediction.
- Register renaming.
- Multiple execution units.

RISC describes important properties of the instruction-set design; it does not mean the physical implementation is simple.

### 12.4 Load/store example

Consider a conceptual operation:

``` c
int a = 10;
int b = 20;
int c = a + b;
```

A processor may need to:

1.  Load `a` from memory into a register.
2.  Load `b` from memory into another register.
3.  Add the register values.
4.  Store the result if required.

Conceptual assembly:

``` asm
LDR  R0, [address_of_a]  ; Load a
LDR  R1, [address_of_b]  ; Load b
ADD  R2, R0, R1          ; Add register values
STR  R2, [address_of_c]  ; Store c
```

This is illustrative pseudocode, not a complete assemble-ready program. Actual register names and instruction syntax depend on AArch32 or AArch64.

[⬆ Back to contents](#-table-of-contents)

---

## 13. How software uses a Cortex-A processor

A Cortex-A system normally runs several software layers.

A simplified view:

``` text
+--------------------------------------------------+
| User applications                                |
| Browser | HMI | Media player | Network service   |
+--------------------------------------------------+
                       |
                       | System calls / library APIs
                       v
+--------------------------------------------------+
| Operating system kernel                          |
| Scheduler | Memory management | Drivers         |
| Filesystems | Networking | Interrupt handling   |
+--------------------------------------------------+
                       |
                       | Privileged hardware access
                       v
+--------------------------------------------------+
| Cortex-A processor and SoC hardware              |
| CPU | MMU | Caches | GIC | Timers | DMA          |
| Interconnect | DRAM controller | Peripherals     |
+--------------------------------------------------+
```

### 13.1 User applications

Applications normally execute with restricted privileges.

They use operating-system APIs and libraries to request services such as:

- Opening files.
- Creating processes or threads.
- Sending network data.
- Allocating memory.
- Accessing devices through supported interfaces.

An application generally does not directly reconfigure the hardware.

### 13.2 Operating system

The kernel manages system resources.

Its responsibilities include:

- Scheduling threads.
- Managing virtual memory.
- Handling exceptions and interrupts.
- Providing device drivers.
- Managing filesystems.
- Implementing networking.
- Enforcing access control.

### 13.3 Device drivers

A device driver is software that controls or communicates with a hardware device through the operating system’s driver model.

For example, a UART driver may:

- Configure the UART controller.
- Set baud rate and framing.
- Enable interrupts or DMA.
- Transfer data.
- Handle receive and transmit events.

The driver usually executes in a privileged operating-system context, but its exact structure depends on the OS.

### 13.4 Hardware

The hardware performs the actual operations:

- CPU executes instructions.
- MMU translates addresses.
- GIC manages interrupt delivery.
- DMA moves data.
- UART transmits and receives serial data.
- Memory controller accesses DRAM.

The software/hardware relationship is central to embedded Linux and driver development.

[⬆ Back to contents](#-table-of-contents)

---

## 14. Cortex-A in Linux, Android, QNX, and automotive systems

Cortex-A is a hardware foundation. It does not require one specific operating system.

### 14.1 Embedded Linux

Linux uses the processor’s architecture features to provide:

- Processes and threads.
- Virtual memory.
- Kernel/user separation.
- Device drivers.
- Interrupt handling.
- Multicore scheduling.
- Filesystems and networking.

When studying Linux kernel internals, the Cortex-A architecture explains the hardware mechanisms underneath many kernel features.

### 14.2 Android

Android is built on the Linux kernel, with additional system services, runtime components, application frameworks, and platform interfaces.

Cortex-A processors commonly provide the application-class compute resources needed by Android devices.

### 14.3 QNX

QNX is a real-time operating system with a microkernel-based architecture. On application-class Arm processors, it uses the relevant Arm architectural facilities for memory management, exceptions, interrupts, and multicore execution.

QNX and Linux can also be deployed in separate virtual machines on suitable hardware with a suitable hypervisor.

### 14.4 Automotive computing

Modern automotive platforms may use Cortex-A processors for functions such as:

- Digital cockpit and instrument-cluster systems.
- Infotainment.
- Connectivity gateways.
- ADAS and domain computing.
- Centralized or zonal computing platforms.

A vehicle may combine Cortex-A application processors with Cortex-R or Cortex-M controllers for functions with different timing, safety, power, and cost requirements.

> [!IMPORTANT]
> A Cortex-A core alone does not make a system safety-certified or cybersecurity-compliant. Those properties depend on the complete hardware, software, development process, safety architecture, and evidence.

[⬆ Back to contents](#-table-of-contents)

---

## 15. Cortex-A compared with a typical Cortex-M system

This comparison connects the new material with familiar microcontroller concepts.

### 15.1 Typical Cortex-M microcontroller

``` text
              +--------------------+
              | Cortex-M CPU        |
              | Registers           |
              | NVIC                |
              | Optional MPU        |
              +----------+---------+
                         |
                   MCU bus system
                         |
          +--------------+--------------+
          |              |              |
       Flash            SRAM          Peripherals
                                      GPIO / UART
                                      SPI / I2C
                                      Timers / ADC
```

A typical Cortex-M microcontroller integrates the CPU, Flash, SRAM, and peripherals into one MCU. Firmware commonly runs directly on the hardware or under an RTOS.

### 15.2 Typical Cortex-A application processor

``` text
              +------------------------+
              |  Cortex-A CPU cluster  |
              |  Cores + private caches|
              +-----------+------------+
                          |
       =========+=========+=========+=========  Coherent interconnect
                |         |         |
          DRAM ctrl     GIC     Peripherals, DMA,
                |      Timers   accelerators
              DRAM              (UART, SPI, USB, PCIe)
```

A typical Cortex-A system has an external DRAM subsystem, a richer memory hierarchy, and the hardware support required by a complex operating system.

### 15.3 The most important conceptual differences

| Concept              | Typical Cortex-M system                       | Typical Cortex-A system                    |
|:---------------------|-----------------------------------------------|--------------------------------------------|
| Software model       | Bare metal or RTOS                            | Rich OS, often Linux/QNX/Android           |
| Addressing           | Usually direct physical addressing            | Virtual memory commonly used               |
| Protection           | Optional MPU                                  | MMU and privilege architecture             |
| Interrupt controller | NVIC                                          | GIC architecture                           |
| Privilege model      | Thread/Handler modes and privilege levels     | Exception Levels and security states       |
| Memory system        | Often simpler                                 | Multilevel caches and complex interconnect |
| Multicore            | Available on some MCUs                        | Common in application processors           |
| Virtualization       | Not a typical MCU feature                     | Supported by suitable implementations      |
| Typical DRAM         | Often internal SRAM; external memory optional | External DRAM is common                    |

These are typical system-level differences, not absolute rules for every product.

[⬆ Back to contents](#-table-of-contents)

---

## 16. Common misconceptions

### ❌ Myth 1: “Cortex-A is the same thing as Armv8-A”

✅ **Reality:** Cortex-A is a processor family. Armv8-A is an architecture version. A particular Cortex-A core implements a defined architecture version and feature set.

### ❌ Myth 2: “Every Cortex-A processor is 64-bit”

✅ **Reality:** Some Cortex-A cores are 32-bit only, while many later cores support AArch64. Check the architecture and implementation of the exact core.

### ❌ Myth 3: “A 64-bit CPU can address every byte in a 64-bit address space”

✅ **Reality:** The implemented virtual and physical address sizes are defined by the architecture configuration and implementation. A 64-bit register does not make every 64-bit value a valid address.

### ❌ Myth 4: “Cortex-A always runs Linux”

✅ **Reality:** Cortex-A is hardware. It can run different operating systems, a hypervisor, bare-metal firmware in specialized configurations, or other software.

### ❌ Myth 5: “Cortex-A is always faster than Cortex-M”

✅ **Reality:** This comparison is not useful without a workload. Cortex-A targets application-class computing, while Cortex-M targets microcontroller-class workloads. A Cortex-M can be the better choice for a small, low-power control task.

### ❌ Myth 6: “The GIC is inside every Cortex-A core”

✅ **Reality:** Do not assume that. The GIC is a system interrupt-controller architecture and is commonly implemented as a distinct SoC component. CPU interfaces and integration details depend on the GIC version and platform.

### ❌ Myth 7: “The CPU cache and RAM always contain identical data”

✅ **Reality:** Not necessarily. Caches hold copies of memory lines. Coherency mechanisms, cache maintenance, and memory attributes determine how updates become visible to other agents.

### ❌ Myth 8: “RISC means one instruction takes one clock cycle”

✅ **Reality:** Instruction latency and throughput depend on the instruction, dependencies, pipeline, execution units, cache behavior, and microarchitecture.

### ❌ Myth 9: “All Cortex-A cores have the same internal design”

✅ **Reality:** Cores differ in pipeline, execution width, cache configuration, branch prediction, power management, and supported architectural features.

[⬆ Back to contents](#-table-of-contents)

---

## 17. Key terminology

| Term              | Meaning                                                                           |
|:------------------|:----------------------------------------------------------------------------------|
| Arm architecture  | The programmer-visible architecture and rules implemented by compliant processors |
| Cortex-A          | Arm application-class processor core family                                       |
| Cortex-R          | Arm real-time processor core family                                               |
| Cortex-M          | Arm microcontroller processor core family                                         |
| SoC               | System-on-Chip; integrates CPU cores and other system components                  |
| ISA               | Instruction Set Architecture                                                      |
| Microarchitecture | Internal implementation of a processor                                            |
| AArch32           | 32-bit Arm execution state                                                        |
| AArch64           | 64-bit Arm execution state                                                        |
| MMU               | Memory Management Unit                                                            |
| TLB               | Translation Lookaside Buffer                                                      |
| Cache             | Small, fast memory holding copies of recently used data or instructions           |
| GIC               | Generic Interrupt Controller                                                      |
| DMA               | Direct Memory Access                                                              |
| DRAM              | Dynamic Random-Access Memory                                                      |
| SMP               | Symmetric Multiprocessing                                                         |
| Hypervisor        | Software layer that manages virtual machines                                      |
| TrustZone         | Arm security architecture that separates Secure and Non-secure states             |

[⬆ Back to contents](#-table-of-contents)

---

## Self-check questions

Try to answer each one before opening it.

<details>
<summary><b>1.</b> Is Cortex-A53 an architecture or a core?</summary>

A core. It implements the Armv8-A architecture.

</details>

<details>
<summary><b>2.</b> What is the difference between a CPU core and an SoC?</summary>

The core executes instructions. The SoC is the whole chip: cores plus memory system, GIC, DMA, peripherals and more.

</details>

<details>
<summary><b>3.</b> Which block translates virtual addresses, and which caches those translations?</summary>

The MMU translates; the TLB caches translations.

</details>

<details>
<summary><b>4.</b> What happens to the upper 32 bits of X3 when you write W3?</summary>

They become zero.

</details>

<details>
<summary><b>5.</b> Does every AArch64 processor run AArch32 code?</summary>

No. It depends on the implementation and the Exception Level.

</details>

<details>
<summary><b>6.</b> What does the GIC do?</summary>

Receives, prioritizes and routes interrupts to processing elements.

</details>

<details>
<summary><b>7.</b> Why can DMA lead to stale data?</summary>

The CPU may hold cached copies that do not match memory unless hardware coherency or cache maintenance handles it.

</details>

<details>
<summary><b>8.</b> ISA or microarchitecture: which one defines the branch predictor?</summary>

Microarchitecture.

</details>

[⬆ Back to contents](#-table-of-contents)

---

## 18. What comes next?

The next chapter is **Execution Architecture and Privilege**.

We will investigate how the processor controls which software is allowed to execute privileged instructions and access protected system resources.

The main topics will be:

1.  AArch64 execution state and processor state.
2.  Exception Levels: EL0, EL1, EL2, and EL3.
3.  User and kernel execution.
4.  Privileged and unprivileged access.
5.  Current Exception Level and system registers.
6.  System calls and the `SVC` instruction.
7.  Exception entry and return.
8.  Secure and Non-secure states.
9.  How Linux uses these mechanisms.

A useful mental model to carry forward:

``` text
Application
    |
    | Requests an OS service
    v
EL0: User application
    |
    | Controlled exception (for example, SVC)
    v
EL1: Operating-system kernel
    |
    | Driver / hardware-management operations
    v
SoC hardware
```

This is a simplified conceptual flow. The exact execution level and transition depend on the operating system, architecture state, and platform configuration.

[⬆ Back to contents](#-table-of-contents)

---

## 19. References and further reading

Use official Arm documentation for architecture rules and implementation-specific details.

1.  [Arm Developer — Architecture](https://developer.arm.com/Architectures)
2.  [Arm Developer — Cortex-A Processors](https://www.arm.com/products/silicon-ip-cpu/cortex-a)
3.  [Arm Architecture Reference Manuals](https://developer.arm.com/documentation/)
4.  [Arm Architecture Reference Manual for A-profile architecture](https://developer.arm.com/documentation/ddi0487/latest/)
5.  [Arm Cortex-A Series Programmer’s Guide for Armv8-A](https://developer.arm.com/documentation/den0024/latest/)
6.  [Arm AMBA specifications](https://www.arm.com/architecture/system-architectures/amba)

### How to use the references

- Use the **Arm Architecture Reference Manual** for architectural behavior and rules.
- Use the relevant **Cortex-A Technical Reference Manual (TRM)** for core-specific implementation details.
- Use the **SoC vendor documentation** for integration details such as memory maps, peripheral connections, clocks, and interrupt routing.
- Use the **operating-system documentation and source code** to see how Linux, QNX, or Android uses the hardware features.

> **Study rule:** Never assume a feature exists merely because it exists in a newer Arm architecture revision. Verify the architecture version, optional feature support, processor implementation, and SoC integration.

[⬆ Back to contents](#-table-of-contents)
