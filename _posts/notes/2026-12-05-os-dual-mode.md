---
title: "Dual-Mode Execution, Interrupts, Exceptions, and Context Switching"
categories:
  - Learning Notes
  - Operating System
tags: [os, kernel, user-mode, system-call, interrupt, exception, pcb, tcb, context-switch]
---

# Dual-Mode Execution and Context Switching

## 1. Dual-Mode Execution

Modern operating systems use hardware-supported execution modes to protect the OS from applications and isolate applications from privileged operations.

The CPU typically supports at least two privilege levels:

- **User mode:** Used by application code. It restricts access to privileged CPU instructions and protected resources.
- **Kernel mode:** Used by the operating system kernel. It allows execution of privileged instructions and access to protected hardware resources.

The exact implementation depends on the CPU architecture. For example, x86-64 uses privilege rings, with Ring 0 commonly used for the kernel and Ring 3 for user applications.

### Why do we need dual-mode execution?

Without privilege separation, an application could potentially:

- Modify hardware configuration.
- Access another process's memory.
- Disable interrupts.
- Modify page tables.
- Execute privileged CPU instructions.

This would compromise system stability and security.

Dual-mode execution ensures that applications cannot directly perform privileged operations. Instead, they must request services from the kernel through controlled mechanisms.

### Mode Bit

Conceptually, the CPU maintains a privilege state that determines which operations are permitted.

The CPU enforces privilege restrictions when instructions execute.

The OS cannot simply change a normal variable to enter kernel mode. Transitions must occur through hardware-defined mechanisms.

**Important:** User mode and kernel mode are execution privilege levels, not separate CPUs or separate processes.

A process can execute in user mode and temporarily enter kernel mode when one of its threads makes a system call or when an event requires kernel handling.

## 2. Mechanisms for Entering Kernel Mode

There are several mechanisms through which CPU execution transitions from user mode to kernel mode.

The three fundamental mechanisms are:

1. System calls
2. Interrupts
3. Exceptions

They all cause the CPU to transfer control to privileged kernel code, but they have different origins.

### 2.1 System Calls

A system call is the controlled interface through which an application requests a service from the operating system kernel.

Applications cannot directly perform privileged operations, so they request the kernel to perform them.

Examples include:

- `read()` – Read data from a file descriptor.
- `write()` – Write data to a file descriptor.
- `open()` – Open a file.
- `mmap()` – Map memory into an address space.
- `fork()` – Create a new process.

A typical system call flow:

1. An application calls a library function, such as `read()`.
2. The library prepares the system call number and arguments.
3. A special CPU instruction transfers execution to the kernel.
4. The CPU changes privilege level and transfers control to the kernel's system call entry point.
5. The kernel validates arguments and performs the requested operation.
6. The kernel places the result in the appropriate return register.
7. A return-from-system-call instruction restores user-mode execution.

On Linux x86-64, the `syscall` instruction is commonly used to enter the kernel, and `sysret` or `iretq` can be used to return, depending on the path.

**Important distinction:**

A library function and a system call are not necessarily the same thing.

For example, `printf()` is a C library function. It may eventually invoke the `write()` system call to send output to a file descriptor.

### 2.2 Interrupts

An interrupt is an asynchronous event that causes the CPU to temporarily stop its current execution and transfer control to an interrupt handler.

Interrupts commonly originate from hardware devices.

Examples:

- A network card receives a packet.
- A storage controller completes an I/O operation.
- A timer generates an interrupt.
- A keyboard generates an input event.

The interrupt handler allows the kernel to respond to the event.

For example, when a network card receives a packet, it can notify the CPU through an interrupt. The kernel then processes the event and handles the received data.

Interrupts are asynchronous because they can occur independently of the instruction currently being executed.

### Hardware Interrupt Flow

1. A hardware device generates an interrupt.
2. The CPU receives the interrupt.
3. The CPU saves the necessary execution state and transfers control to the registered interrupt handler.
4. The kernel handles the interrupt.
5. The CPU restores the interrupted execution state.
6. Execution resumes, or the kernel schedules another thread.

Interrupts are essential for asynchronous I/O and time-sharing.

For example, timer interrupts allow the scheduler to regain control periodically and make scheduling decisions.

### 2.3 Exceptions

An exception is a synchronous event generated by the CPU while executing an instruction.

Unlike hardware interrupts, exceptions are directly related to the instruction being executed.

Examples:

- Division by zero.
- Invalid opcode.
- Page fault.
- General protection fault.
- Debug exception.

For example, when a process accesses a virtual address whose page is not currently mapped into physical memory, the CPU may generate a page fault.

The kernel's page fault handler determines how to handle it.

Possible outcomes include:

- Loading the required page from storage.
- Allocating a physical page.
- Handling a copy-on-write fault.
- Delivering a signal to the process if the access is invalid.

### Types of Exceptions

Exceptions are commonly classified into three categories:

| Type | Description | Example |
|---|---|---|
| Fault | Usually reported before the faulting instruction completes; execution may resume after correction | Page fault |
| Trap | Reported after the instruction completes | Breakpoint |
| Abort | Serious error; reliable restart may not be possible | Machine-check-related failures |

The exact classification and behavior depend on the CPU architecture.

### System Calls vs. Interrupts vs. Exceptions

| Property | System call | Interrupt | Exception |
|---|---|---|---|
| Origin | Application request | External hardware event | CPU-detected event |
| Timing | Intentional and synchronous | Asynchronous | Synchronous |
| Example | `read()` | Timer interrupt | Page fault |
| Enters kernel mode | Yes | Yes | Yes |
| Purpose | Request OS service | Handle external events | Handle instruction-related events |

A system call is often implemented using a special CPU instruction. It is not simply an ordinary hardware interrupt, even though both cause a transition into the kernel.

## 3. Kernel Threads

A kernel thread is a schedulable execution entity managed by the operating system kernel.

Kernel threads execute kernel code and are scheduled by the kernel scheduler.

They are different from user threads in terms of execution context and management.

Examples of Linux kernel threads include:

- `kworker` – Executes deferred kernel work.
- `ksoftirqd` – Handles deferred software interrupt processing.
- `kswapd` – Performs background memory reclamation.

Kernel threads do not have a normal user-space execution environment.

In Linux, a kernel thread generally has no independent user-space address space and runs kernel code using the kernel's address space.

### User Threads vs. Kernel Threads

| Property | User thread | Kernel thread |
|---|---|---|
| Execution | User and kernel mode | Kernel mode |
| Managed by | Kernel scheduler (for Linux native threads) | Kernel scheduler |
| User address space | Belongs to a process | No independent user address space |
| Purpose | Application execution | Background kernel work |

**Note:** A user thread can execute kernel code temporarily when making system calls or handling exceptions. This does not make it a kernel thread.

## 4. PCB and TCB

The OS must maintain information about processes and threads to manage their execution.

This information is stored in kernel data structures.

### 4.1 Process Control Block (PCB)

A Process Control Block is a conceptual data structure containing information about a process.

It allows the OS to manage the process throughout its lifecycle.

Typical process information includes:

- Process ID (PID).
- Process state.
- Address space information.
- Memory management information.
- Open file descriptors.
- Process credentials.
- Signal-related information.
- References to associated threads.

The PCB is a general OS concept. Actual kernel implementations may use different structures and divide this information among multiple objects.

### 4.2 Thread Control Block (TCB)

A Thread Control Block is a conceptual data structure containing information required to manage a thread.

Typical thread information includes:

- Thread ID (TID).
- Thread state.
- Program counter.
- CPU registers.
- Stack information.
- Scheduling information.
- Priority.
- References to the associated process.

The CPU execution context must be saved so that the thread can resume execution later.

### Relationship Between PCB and TCB

A process can contain multiple threads.

The process-level information is shared, while each thread maintains its own execution context.

```text
              Process (PCB)
             +------------------+
             | PID              |
             | Address Space    |
             | Open Files       |
             | Credentials      |
             |                  |
             |   Thread 1       |
             |  +------------+  |
             |  | TID        |  |
             |  | Registers  |  |
             |  | PC         |  |
             |  | Stack      |  |
             |  +------------+  |
             |                  |
             |   Thread 2       |
             |  +------------+  |
             |  | TID        |  |
             |  | Registers  |  |
             |  | PC         |  |
             |  | Stack      |  |
             |  +------------+  |
             +------------------+
```

### Linux Perspective

Linux does not implement a separate PCB and TCB exactly as described in traditional textbooks.

Instead, it uses the `task_struct` structure to represent schedulable tasks.

Both processes and threads are represented by `task_struct` objects.

Threads belonging to the same process share resources such as the address space and file descriptor table.

This is achieved through Linux task creation and resource-sharing mechanisms such as `clone()`.

The execution context is represented by additional architecture-specific structures, including `thread_struct`.

## 5. Context Switching

A context switch is the process of stopping one execution context and restoring another so that the CPU can execute it.

The scheduler decides which runnable thread should execute next.

Context switching allows multiple threads to share a limited number of physical CPU cores.

### Why Do We Need Context Switching?

Consider a system with one CPU core and three runnable threads:

- Thread A
- Thread B
- Thread C

Only one thread can execute on that core at a time.

The scheduler distributes CPU time among these threads.

When the OS switches from Thread A to Thread B, it must preserve A's execution state and restore B's execution state.

This operation is called a context switch.

### Context Switch Steps

A simplified context switch involves:

1. The current thread stops executing.
2. Its CPU execution state is saved.
3. The scheduler selects another runnable thread.
4. The kernel switches to the new thread's execution context.
5. The new thread's saved CPU state is restored.
6. Execution resumes from the new thread's previous execution point.

The execution state typically includes:

- General-purpose registers.
- Program counter / instruction pointer.
- Stack pointer.
- Architecture-specific control state.

Some additional state, such as floating-point and vector registers, may also need to be preserved.

### Context Switch Between Threads of the Same Process

When switching between two threads belonging to the same process:

- CPU execution state changes.
- The kernel switches the current thread.
- The address space generally remains the same.
- The memory mapping context does not normally need to change.

### Context Switch Between Different Processes

When switching between threads belonging to different processes:

- CPU execution state changes.
- The kernel switches the current thread.
- The active address space may change.
- Memory management state may need to be updated.

Address-space changes can have additional performance costs, such as affecting TLB behavior.

Modern processors and operating systems use optimizations to reduce these costs.

### Context Switch Is Not the Same as Mode Switch

These two concepts are often confused.

**Mode switch:**

The CPU changes privilege level, for example, from user mode to kernel mode.

**Context switch:**

The CPU changes the executing thread.

Examples:

| Event | Mode switch | Context switch |
|---|---|---|
| System call that returns to the same thread | Yes | Not necessarily |
| Interrupt handled without scheduling | Yes | Not necessarily |
| Timer interrupt followed by scheduling another thread | Yes | Yes |
| Switching between two threads of the same process | Usually involves kernel execution | Yes |

A mode switch does not necessarily mean a context switch.

Likewise, a context switch is generally performed by the kernel and involves privileged execution.

## 6. Putting Everything Together

Consider a running application that requests data from a file.

```text
+-----------------------------+
|       User Application      |
|                             |
|       read(fd, buf, size)   |
+--------------+--------------+
               |
               | System Call
               v
+-----------------------------+
|          Kernel             |
|                             |
|   System Call Handler       |
|           |                 |
|           v                 |
|     File System             |
|           |                 |
|           v                 |
|      Storage Driver         |
+--------------+--------------+
               |
               | I/O Request
               v
        Storage Device
               |
               | Interrupt
               v
+-----------------------------+
|          Kernel             |
|                             |
|     Interrupt Handler       |
|                             |
|     Complete I/O            |
|                             |
|     Wake Up Thread          |
|                             |
|     Scheduler               |
+--------------+--------------+
               |
               v
+-----------------------------+
|       User Application      |
|                             |
|     Resume Execution        |
+-----------------------------+
```

This example demonstrates several OS mechanisms working together:

1. The application executes in user mode.
2. It invokes a system call to request file data.
3. The CPU transitions into kernel mode.
4. The kernel initiates an I/O operation.
5. The thread may block while waiting for the operation to complete.
6. The device generates an interrupt when the operation completes.
7. The kernel handles the interrupt and makes the waiting thread runnable.
8. The scheduler eventually selects that thread.
9. The thread resumes execution and returns to user mode.

## 7. Key Takeaways

- Dual-mode execution provides hardware-enforced privilege separation.
- System calls provide a controlled interface for applications to request kernel services.
- Interrupts notify the CPU about asynchronous external events.
- Exceptions are synchronous events generated during instruction execution.
- Kernel threads execute kernel work independently of normal user-space processes.
- PCB and TCB are conceptual structures for managing processes and threads.
- Linux represents schedulable tasks using `task_struct`.
- Context switching allows multiple threads to share physical CPU resources.
- A mode switch changes CPU privilege; a context switch changes the executing thread.
