---
title: "I/O Systems: Hardware, Software, and the Complete I/O Flow"
categories:
  - Learning Notes
  - Operating System
tags: [operating-systems, io, hardware, device-drivers, dma, interrupts, cpu, linux, memory]
---

# I/O Systems: Hardware, Software, and the Complete I/O Flow

## 1. Introduction

A computer interacts with many devices:

- Storage devices: HDDs, SSDs, NVMe drives.
- Network devices: Ethernet and Wi-Fi adapters.
- Input devices: keyboards, mice, and sensors.
- Output devices: displays, printers, and audio devices.

These devices need to exchange data with the CPU and main memory.

However, the CPU does not usually communicate directly with the physical device. Instead, several hardware and software components cooperate to manage the communication.

An I/O system provides the mechanisms to:

1. Send commands to devices.
2. Transfer data between devices and memory.
3. Detect operation completion.
4. Handle errors and device events.
5. Present a consistent interface to applications.

The key idea is that **I/O is a collaboration between hardware and software**.

---

## 2. Hardware vs. Software

Before understanding the I/O process, it is important to distinguish which components are physical hardware and which are software.

### 2.1 Hardware components

These are physical components implemented in electronic circuits.

| Component | Role |
|---|---|
| CPU | Executes instructions and runs operating-system code. |
| RAM | Temporarily stores programs, data, and I/O buffers. |
| I/O controller | Manages communication with a device or a class of devices. |
| DMA engine | Transfers data between a device and memory without requiring the CPU to copy every byte. |
| Bus / interconnect | Provides communication paths between hardware components. |
| Interrupt controller | Routes and prioritizes hardware interrupt requests. |
| IOMMU | Controls and translates device DMA memory accesses. |
| Physical device | Performs the actual operation, such as storing data or transmitting packets. |

Some controllers are integrated into the CPU or chipset rather than implemented as separate chips.

### 2.2 Software components

These are programs and operating-system components that configure hardware, issue commands, manage data, and handle completion.

| Component | Role |
|---|---|
| Application | Requests an I/O operation. |
| System call interface | Provides the entry point from user space into the kernel. |
| VFS / I/O subsystem | Provides common abstractions and dispatches operations to the appropriate subsystem. |
| Device driver | Knows how to operate a particular device or controller. |
| Kernel I/O subsystem | Manages higher-level operations, such as block I/O or networking. |
| Interrupt handler | Runs when the CPU receives an interrupt and software must handle the event. |
| Deferred work | Performs additional processing that should not happen inside the immediate interrupt handler. |
| Scheduler | Decides which runnable thread should execute. |

### 2.3 Hardware interfaces

Some concepts are neither separate software components nor physical connectors. They are interfaces or mechanisms through which hardware and software communicate.

| Interface / mechanism | Meaning |
|---|---|
| Device registers | Hardware-defined command, status, data, and configuration interfaces. |
| MMIO | Accesses device registers through mapped physical address ranges. |
| Port-mapped I/O | Accesses device registers through a separate I/O address space on architectures such as x86. |
| DMA mappings | Describe how a device accesses memory for DMA transfers. |
| Interrupts | Notify the CPU that an event needs attention. |
| DMA descriptors | Describe memory buffers and transfer operations for a DMA engine. |

---

## 3. Understanding Each Component

### 3.1 CPU

**Type: Hardware**

The CPU executes instructions, including instructions belonging to the operating system and device drivers.

During I/O, the CPU is responsible for:

- Executing application system calls.
- Running kernel I/O code.
- Running device drivers.
- Configuring device controllers.
- Preparing DMA operations.
- Handling interrupts.
- Processing I/O completion events.

The CPU does not necessarily move every byte of data between a device and RAM. This is where DMA becomes important.

### 3.2 RAM

**Type: Hardware**

RAM stores the data that applications and the operating system work with.

For example, when an application reads a file:

1. The kernel prepares a memory buffer.
2. The storage controller may transfer data directly into that buffer using DMA.
3. The application eventually receives the data.

RAM is also used for:

- Application memory.
- Kernel data structures.
- I/O buffers.
- DMA descriptors and queues.
- Filesystem and network caches.

A DMA engine does not normally transfer data into an arbitrary application virtual address. The operating system and DMA API arrange an appropriate device-accessible address and mapping.

### 3.3 I/O Controller

**Type: Hardware**

An I/O controller is hardware that manages communication between the computer and a device.

It provides a programming interface through which software can configure and control the device.

Depending on the device, a controller may:

- Accept commands.
- Maintain device status.
- Manage data transfers.
- Maintain command queues.
- Generate interrupts.
- Perform DMA transfers.

Examples:

| Controller | Device / interface |
|---|---|
| AHCI controller | SATA storage devices |
| NVMe controller | NVMe SSDs |
| USB host controller (xHCI) | USB devices |
| Ethernet controller / NIC | Network communication |
| GPU command processor | Graphics workloads |

Controllers may be integrated into a motherboard chipset, CPU package, or the device itself.

**Important:** A controller is not the same as a device driver.

The controller is hardware. The driver is software that knows how to operate that hardware.

### 3.4 Device Driver

**Type: Software**

A device driver is operating-system code that knows how to communicate with a particular device or controller.

It acts as the software interface between the kernel and the hardware.

A driver typically:

- Initializes the controller.
- Configures device registers.
- Creates and manages command queues.
- Prepares DMA transfers.
- Handles interrupts.
- Reports completion and errors to the kernel.

For example, Linux has different drivers for SATA/AHCI, NVMe, USB, and Ethernet controllers.

The driver translates higher-level kernel requests into hardware-specific operations.

An application generally does not need to know whether a storage device uses SATA or NVMe. The kernel's storage stack and corresponding driver handle those differences.

### 3.5 Device Registers

**Type: Hardware interface**

Device registers are hardware-defined locations implemented by a device or its controller.

They provide a way for software to communicate with hardware.

Common register categories include:

| Register | Purpose |
|---|---|
| Control / command | Start or configure an operation. |
| Status | Report the current device state. |
| Data | Exchange data through the register interface. |
| Configuration | Configure device behavior. |

The CPU accesses device registers using two common mechanisms.

**Memory-mapped I/O (MMIO)**

Device registers are assigned addresses within the physical address space.

The CPU accesses them using load/store instructions.

**Port-mapped I/O (PMIO)**

On x86, some device registers are accessed through a separate I/O address space using instructions such as `IN` and `OUT`.

For example:

```asm
in al, 0x60
out 0x64, al
```

The numbers are I/O port addresses, not physical connectors on the computer.

In modern systems, PCIe device controllers commonly expose registers through MMIO regions described by PCIe Base Address Registers (BARs).

### 3.6 DMA (Direct Memory Access)

**Type: Hardware mechanism, configured by software**

DMA allows a device or controller to transfer data between itself and RAM without requiring the CPU to copy every byte.

Without DMA, the CPU might need to repeatedly read data from a device interface and write it into memory.

With DMA:

1. The CPU prepares the operation.
2. The driver arranges a DMA-accessible memory buffer.
3. The driver configures the controller or its DMA engine.
4. The controller transfers the data.
5. The controller reports completion, commonly through an interrupt.

The CPU is free to perform other work while the transfer is in progress.

DMA is particularly useful for high-throughput devices such as:

- NVMe SSDs.
- Network interface cards.
- GPUs.
- High-speed storage controllers.

**Important distinction:**

DMA does not mean the CPU is completely uninvolved.

The CPU still configures the operation, prepares memory mappings and descriptors, handles completion, and processes errors.

The difference is that the CPU does not have to execute an instruction for every byte transferred.

#### DMA engine

A DMA engine is the hardware responsible for carrying out DMA transfers.

It may be:

- Part of an I/O controller.
- Integrated into a device.
- A separate DMA controller in some systems.

Modern PCIe devices often perform bus-master DMA themselves: the device initiates memory transactions over PCIe to transfer data.

### 3.7 DMA Descriptors and Queues

**Type: Data structures in RAM, managed by software and consumed by hardware**

A DMA descriptor describes a transfer operation.

It can contain information such as:

- DMA address of a buffer.
- Buffer length.
- Transfer direction or operation flags.
- Ownership or completion status.

The driver prepares descriptors in memory and makes them available to the controller.

The controller reads these descriptors and performs the requested transfers.

For example, an NVMe driver uses submission and completion queues to communicate with the NVMe controller.

This is an important distinction:

- The queue and descriptors are data structures in memory.
- The driver creates and manages them.
- The hardware controller consumes them and performs the operations.

### 3.8 Interrupts

**Type: Hardware notification mechanism, handled by software**

An interrupt is a notification that tells the CPU that an event requires attention.

For example:

- A storage operation has completed.
- A network packet has arrived.
- A USB device has generated an event.
- A hardware error has occurred.

A typical interrupt flow is:

1. A device or controller generates an interrupt.
2. An interrupt controller routes it to a CPU.
3. The CPU enters an appropriate interrupt-handling context.
4. The kernel executes the registered interrupt handler.
5. The handler acknowledges or processes the event.
6. Additional work may be deferred to a suitable kernel context.

On modern systems, interrupts are commonly message-signaled (MSI/MSI-X) or delivered through architecture-specific interrupt mechanisms.

#### Top half and bottom half

Linux drivers often divide interrupt processing into two parts.

**Top half (immediate interrupt handler):**

- Runs in interrupt context.
- Performs urgent work.
- Acknowledges or identifies the interrupt.
- Schedules additional processing if needed.
- Must not sleep.

**Bottom half (deferred processing):**

- Handles work that does not need to run immediately.
- May process completed I/O requests.
- May wake waiting threads.
- Can use mechanisms such as softirqs, workqueues, or threaded interrupts.

Softirqs cannot sleep. Workqueues and threaded interrupt handlers run in process context and can sleep when appropriate.

### 3.9 IOMMU

**Type: Hardware**

An IOMMU (Input-Output Memory Management Unit) controls device access to system memory.

It provides functionality similar in concept to the CPU's MMU, but for DMA initiated by devices.

Its responsibilities can include:

- Translating device-visible DMA addresses.
- Restricting which memory regions a device can access.
- Isolating devices from one another.
- Supporting secure device assignment and virtualization.

For example, when a virtual machine uses a passed-through PCIe device, the IOMMU helps restrict that device's DMA access to memory assigned to the VM.

---

## 4. How Hardware and Software Communicate

The CPU and device driver need a way to control the hardware.

The main mechanisms are:

### 4.1 MMIO and Port-mapped I/O

These mechanisms let the CPU access device registers.

```text
CPU
 |
 | MMIO load/store
 | or port I/O instructions
 v
Device Controller
 |
 v
Device registers
```

The driver uses operating-system and architecture-specific accessors to interact with those registers.

For example, Linux drivers commonly use:

```c
readl(register_address);
writel(value, register_address);
```

These are kernel APIs for accessing MMIO registers. They also provide architecture-appropriate access semantics and ordering guarantees.

### 4.2 DMA

DMA transfers bulk data between a device and RAM.

```text
Device Controller <------> RAM
          DMA
```

The CPU configures the transfer, but the hardware performs the actual data movement.

### 4.3 Interrupts

Interrupts notify the CPU when an event occurs.

```text
Device Controller
        |
        | Interrupt
        v
Interrupt Controller
        |
        v
       CPU
        |
        v
 Kernel interrupt handler
```

### 4.4 Polling

Polling is another way to discover device status.

The CPU repeatedly checks a status register until the operation completes or a condition changes.

```c
while (!(readl(status_register) & READY)) {
    /* Wait for device */
}
```

Polling is simple but consumes CPU time while waiting.

It can still be useful for short operations or high-performance paths where avoiding interrupt overhead is worthwhile.

---

## 5. Complete I/O Operation: Reading from an SSD

Let's follow a real example: an application wants to read a file stored on an SSD.

Assume the requested data is not already available in the Linux page cache, so physical storage I/O is required.

### Step 1: Application requests data

An application calls:

```c
read(fd, buffer, size);
```

This is a system call.

The CPU executes the application code and transitions into kernel mode to execute the system call implementation.

### Step 2: Kernel processes the request

The kernel identifies the file and routes the operation through the appropriate components.

A simplified Linux path looks like:

```text
Application
    |
    v
read() system call
    |
    v
VFS
    |
    v
Filesystem
    |
    v
Page cache / file I/O
    |
    v
Block layer
```

The filesystem determines which storage blocks contain the requested file data.

The block layer manages and dispatches block I/O requests.

### Step 3: Device driver prepares the operation

The request reaches the appropriate storage driver.

For an NVMe SSD, the NVMe driver:

1. Creates an NVMe command.
2. Prepares the required DMA mappings.
3. Creates or updates submission queue entries.
4. Makes the command available to the controller.

The driver accesses controller registers through MMIO to notify the controller that new work is available.

### Step 4: Controller executes the command

The NVMe controller receives the command.

It communicates with the SSD's internal storage components and retrieves the requested data.

The controller uses DMA to transfer the data into the designated RAM buffers.

```text
                  CPU
                   |
                   | Driver configures command
                   v
             NVMe Controller
                   |
                   | Reads SSD data
                   v
                SSD NAND
                   |
                   | Data transfer using DMA
                   v
                  RAM
```

The CPU does not have to copy every byte from the SSD into RAM.

### Step 5: Controller reports completion

After the transfer completes, the controller updates its completion queue.

It can also generate an interrupt.

The interrupt is routed to a CPU, which runs the appropriate kernel interrupt handler.

The driver processes the completion event and informs the block layer that the request has finished.

### Step 6: Kernel completes the request

The kernel completes the pending I/O operation.

If the application was waiting for the read to finish, the kernel makes its thread runnable.

The scheduler eventually gives that thread CPU time.

### Step 7: Application receives data

The system call returns, and the application can access the requested data in its buffer.

The overall flow is:

```text
Application
    |
    | read()
    v
System call interface
    |
    v
VFS / Filesystem
    |
    v
Block layer
    |
    v
NVMe device driver
    |
    | MMIO: submit command
    v
NVMe controller
    |
    | Communicates with SSD
    v
SSD
    |
    | DMA: transfer data
    v
RAM
    |
    | Completion queue / interrupt
    v
CPU
    |
    v
Interrupt handler / driver
    |
    v
Block I/O completion
    |
    v
Scheduler wakes waiting thread
    |
    v
Application receives data
```

This is a conceptual flow. Real NVMe I/O uses queues, and command processing, DMA, and other operations can overlap. Completion can also be detected through polling instead of interrupts.

**Important:** Not every `read()` causes physical device I/O. If the requested data is already in the page cache, the kernel can satisfy the request directly from RAM.

---

## 6. The Three Main Responsibilities

A useful way to understand the entire architecture is to separate the responsibilities.

| Responsibility | Main component | What it does |
|---|---|---|
| Decide what operation to perform | Application / OS | Requests and manages I/O. |
| Configure and control the device | CPU / Device driver | Prepares commands and configures hardware. |
| Perform the physical operation | Device / Controller | Reads, writes, transmits, or receives data. |
| Move bulk data | DMA engine | Transfers data between device and RAM. |
| Notify completion | Interrupt mechanism / polling | Lets software discover completed operations. |
| Process completion | Driver / Kernel | Completes requests and wakes waiting threads. |

A useful mental model:

- **CPU:** Executes instructions and coordinates operations.
- **Device driver:** Knows how to control a particular device.
- **I/O controller:** Provides the hardware interface and manages device operations.
- **DMA:** Moves bulk data without CPU copying every byte.
- **RAM:** Holds data and I/O buffers.
- **Interrupts:** Notify the CPU about events.
- **Kernel I/O subsystems:** Manage requests and provide common abstractions.
- **Scheduler:** Determines when a waiting application thread can run again.

---

## 7. A Hardware and Software Architecture Diagram

The following diagram separates the software stack from the hardware components.

```text
              USER SPACE
+----------------------------------+
|            Application           |
|                                  |
|           read() / write()       |
+----------------+-----------------+
                 |
                 | System call
                 v
              KERNEL SPACE
+----------------------------------+
|         VFS / I/O Subsystem      |
+----------------+-----------------+
                 |
                 v
+----------------------------------+
|       Filesystem / Block Layer   |
|       or Network Subsystem       |
+----------------+-----------------+
                 |
                 v
+----------------------------------+
|          Device Driver           |
|                                  |
|  - Configure registers           |
|  - Prepare DMA                   |
|  - Manage queues                 |
|  - Handle completion             |
+----------------+-----------------+
                 |
                 | MMIO / I/O ports
                 | DMA setup
                 v
              HARDWARE
+----------------------------------+
|         I/O Controller           |
|                                  |
|  - Command processing            |
|  - Device management             |
|  - DMA operations                |
+----------------+-----------------+
                 |
                 | Physical interface
                 v
+----------------------------------+
|           Physical Device        |
|                                  |
|        SSD / NIC / USB device    |
+----------------------------------+

       DMA DATA TRANSFER
+----------------+       +----------------+
| I/O Controller | <---> |      RAM       |
+----------------+       +----------------+

       INTERRUPT NOTIFICATION
+----------------+       +----------------+
| I/O Controller | ----> |      CPU       |
+----------------+       +----------------+
```

The CPU, RAM, controller, and physical device are hardware. The application, kernel subsystems, and driver are software. MMIO, DMA, and interrupts are hardware mechanisms exposed and coordinated through software.

---

## 8. Connection to Virtualization

I/O architecture is particularly important in virtualization.

A virtual machine needs access to physical or virtualized devices.

There are several approaches:

| Approach | Description |
|---|---|
| Device emulation | Hypervisor software emulates a hardware device interface. |
| Paravirtualized I/O | Guest and host use an optimized interface such as VirtIO. |
| PCI passthrough | A physical PCIe device is assigned to a VM. |
| SR-IOV | A physical device exposes multiple virtual functions that can be assigned independently. |

The IOMMU is especially important for passthrough because it restricts the memory a device can access through DMA.

For example, with PCI passthrough:

```text
Guest Application
       |
       v
Guest Kernel / Driver
       |
       v
Physical PCIe Device
       |
       | DMA
       v
IOMMU
       |
       v
Host Physical Memory
```

The hypervisor and IOMMU establish mappings and access restrictions so that the device accesses only the memory assigned to the guest.

Understanding this architecture is fundamental to understanding VirtIO, VFIO, PCI passthrough, SR-IOV, and high-performance storage and networking.

---

## 9. Final Takeaways

1. **Hardware performs physical operations.** CPU, RAM, controllers, DMA engines, interrupt controllers, and devices are hardware.
2. **Software controls hardware.** Device drivers and kernel I/O subsystems configure devices and manage requests.
3. **Device registers are the control interface.** Drivers use MMIO or port-mapped I/O to access them.
4. **DMA handles bulk data movement.** The CPU configures the operation, while hardware transfers the data.
5. **Interrupts report events.** They allow hardware to notify the CPU when attention is needed.
6. **The kernel coordinates the complete operation.** It manages requests, buffers, drivers, completion, and application synchronization.
7. **The scheduler manages waiting threads.** An application can sleep while I/O is in progress and resume when its operation completes.

The central principle is:

**Software decides and coordinates what should happen; hardware performs the physical operation; interrupts or polling communicate the result back to software.**
