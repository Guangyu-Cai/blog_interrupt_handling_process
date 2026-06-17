# Interrupt Handling Process

> [中文版](README_CN.md)

## 1. Overview

System calls, interrupts, and exceptions form the three gateways through which the CPU transitions from user mode (CPL=3) to kernel mode (CPL=0). The complete flow consists of four stages:

1. A system call, hardware interrupt, or processor exception occurs.
2. The hardware performs a set of atomic preparatory operations and transfers control to the kernel entry point.
3. The operating system kernel saves the remaining register context, identifies the event type, and dispatches to the corresponding handler (during which a higher-priority interrupt may be serviced if the kernel has re-enabled interrupts).
4. The kernel restores the previously saved context and returns execution to user mode.

---

## 2. Hardware Preparation (atomic, uninterruptible)

The CPU executes the following steps atomically upon receiving an interrupt or exception. No other interrupt can preempt this hardware sequence.

### 2.1 Signal Reception

- **External interrupts**: The interrupt controller (e.g., 8259 PIC via the `INTR` pin, or the Local APIC via the system bus / APIC bus) signals the CPU. Modern x86-64 systems predominantly use the APIC architecture, which delivers interrupts through inter-processor interrupt (IPI) messages rather than a dedicated `INTR` pin.
- **Internal exceptions and traps**: Detected directly by the CPU's internal logic (e.g., division by zero, page fault, debug trap).

### 2.2 Obtaining the Interrupt Vector Number

- For external interrupts, the CPU issues an interrupt acknowledge cycle to read an 8-bit vector number (0–255) from the interrupt controller.
- For exceptions and traps, the vector number is predefined by the CPU architecture.
- For the legacy `int 0x80` system call, the vector number is explicitly encoded in the instruction (i.e., `0x80`).

### 2.3 Interrupt Descriptor Table (IDT) Lookup

The CPU indexes into the Interrupt Descriptor Table using the vector number to locate the corresponding gate descriptor. Key behaviors:

- **Interrupt and trap gates** (used for external interrupts and exceptions) **do not undergo a DPL privilege check**. These events are asynchronous and hardware-triggered; the CPU unconditionally accepts them regardless of the current CPL.
- **Call gates** or software-triggered gates (e.g., the legacy `int 0x80` system-call gate) do enforce a DPL check: the instruction may only be executed if `CPL ≤ gate DPL`. System-call gates are therefore assigned DPL=3 so that user-mode code (CPL=3) can invoke them.
- If the transition involves a privilege-level change (e.g., CPL=3 to CPL=0), the CPU performs a **stack switch**: it loads the kernel-mode stack pointer (`RSP0`) from the Task State Segment (TSS).

```
IDT Layout (illustrative):
+--------+--------------------------------+
| 0x00   | Divide Error Handler           |
| 0x01   | Debug Exception Handler        |
| ...    | ...                            |
| 0x0E   | Page Fault Handler (#PF)       |
| 0x20   | Timer Interrupt Handler (IRQ0) |
| 0x21   | Keyboard Interrupt (IRQ1)      |
| ...    | ...                            |
| 0x80   | System Call Entry (legacy)     |
+--------+--------------------------------+
```

### 2.4 Privilege-Level Transition

When the target gate descriptor indicates a numerically lower CPL (higher privilege, e.g., from 3 to 0):

- The code segment selector is updated to the kernel code segment (`CS` with CPL=0).
- The stack segment selector is switched to the kernel stack. In x86-64 long mode, **SS is forced to a null selector** by hardware; the kernel stack pointer is loaded from the `RSP0` field of the current TSS. (Unlike 32-bit protected mode, x86-64 TSS does not contain `SS0`/`SS1`/`SS2` fields.)

### 2.5 Automatic Context Saving (Hardware)

The CPU pushes a subset of the current execution context onto the kernel stack (or the new stack, if a stack switch occurred). The push order is:

```
SS (if privilege level changed)
RSP (if privilege level changed)
RFLAGS
CS
RIP
Error Code (certain exceptions only; see below)
```

Key points:

- **User-to-kernel vs. kernel-to-kernel**: If the interrupt fires while the CPU is already in kernel mode (CPL=0), the hardware **does not** push `SS`/`RSP` (no stack switch is needed). If it fires in user mode, the hardware pushes the **user-mode** `SS` and `RSP`.
- **Error codes**: Certain exceptions (e.g., page fault `#PF`, general protection fault `#GP`, segment not present `#NP`) push an additional **error code** onto the stack. Other exceptions and all external interrupts do not. The error code provides diagnostic information (e.g., the page-fault error code encodes whether the fault was caused by a page-not-present condition, a write access, or a user-mode access).
- **`syscall` instruction divergence** (see §2.6): The `syscall`/`sysret` fast-path mechanism does **not** utilize the stack at all for context saving.

### 2.6 Transfer to the Kernel Entry Point

The CPU loads the code segment selector and the instruction pointer (`RIP`) from the IDT gate descriptor and begins executing kernel code.

**The `syscall` / `sysret` fast path (x86-64)**:

Modern x86-64 kernels prefer the `syscall` instruction over the legacy `int 0x80` mechanism. `syscall` bypasses the IDT entirely and relies on Model-Specific Registers (MSRs):

- `CS`/`SS` are loaded from the `STAR` MSR (with CPL forced to 0).
- `RIP` is loaded from the `LSTAR` MSR.
- The old `RIP` is saved into `RCX` (not the stack).
- The old `RFLAGS` is saved into `R11` (not the stack).

Because `syscall` does not push anything to the stack, the kernel entry code must manually save the user-mode `RSP` and set up the kernel stack. The return instruction, `sysret`, restores `RIP` from `RCX` and `RFLAGS` from `R11`, and can only transition from CPL=0 back to CPL=3.

---

## 3. Operating System Takes Over

Once the CPU reaches the kernel entry point, the operating system assumes control and performs the following steps.

### 3.1 Saving the Full Register Context

The hardware saved only the minimal context. The kernel entry assembly stub saves the remaining state:

- All general-purpose registers (`RAX`, `RBX`, `RCX`, `RDX`, `RSI`, `RDI`, `RBP`, `R8`–`R15`) are pushed onto the kernel stack.
- For the `syscall` entry path, `RCX` and `R11` (which hold the user-mode `RIP` and `RFLAGS`) are preserved along with the other registers.
- If the handler may use floating-point or SIMD operations, the FPU/SSE/AVX state is saved via `fxsave`/`xsave` (typically deferred via the `TS` flag in `CR0` and lazy FPU switching).

The per-process kernel stack is **pre-allocated** at process creation time — each `task_struct` embeds a `thread_struct` containing the kernel stack pointer. The TSS `RSP0` field is updated accordingly during context switches so that the next user-to-kernel transition uses the correct stack.

### 3.2 Identifying the Event Type

The kernel reads the vector number, any error code pushed by the hardware, and the system call number (if applicable) to determine the event:

- **System call**: The system call number is extracted from `RAX`. Arguments are read from registers: `RDI`, `RSI`, `RDX`, `R10`, `R8`, `R9` (System V AMD64 ABI for syscalls).
- **External interrupt**: Identified by the vector number dispatched from the interrupt controller.
- **Exception**: Identified by the CPU-defined vector number and, where relevant, the error code.

### 3.3 Dispatching to the Kernel Handler

The kernel routes the event to the appropriate handler based on the event type:

**System Calls**

The system call dispatcher indexes into `sys_call_table` using the call number in `RAX` and invokes the corresponding kernel function. The execution path varies by category:

| System Call Category              | Kernel Entry    | Intermediate Layer(s)                      | Final Action                   |
| --------------------------------- | --------------- | ------------------------------------------ | ------------------------------ |
| Networking (e.g., `sendto`)       | `__x64_sys_sendto` | Socket layer → Protocol family → TCP/UDP → IP → Link layer | Network interface driver       |
| File / Device (e.g., `read`)      | `__x64_sys_read`   | VFS → Filesystem driver → Block I/O layer    | Disk or device driver          |
| Pure software (e.g., `getpid`)    | `__x64_sys_getpid` | None                                        | Returns kernel data directly   |

- Networking system calls traverse multiple protocol layers (socket, transport, network, link) before reaching the NIC driver. The path is **layered**, not a direct jump to the driver.
- File and device system calls pass through the **Virtual File System (VFS)** layer, which dispatches to the appropriate filesystem driver and ultimately to the block device or character device driver.
- System calls that require no hardware interaction (e.g., `getpid`, `getuid`) read kernel data structures and return immediately.

**External Interrupts**

The interrupt subsystem invokes the registered Interrupt Service Routine (ISR). For example, the timer interrupt triggers `timer_interrupt`, which updates jiffies, checks for expired timers, and may set the `TIF_NEED_RESCHED` flag.

**Exceptions**

The exception handler addresses the fault condition. For example, a page fault (`#PF`) is handled by `do_page_fault`, which may:
- Demand-page the missing page from disk (minor/major fault).
- Deliver a `SIGSEGV` signal to the process if the access is invalid.
- Handle a Copy-on-Write (CoW) violation.

### 3.4 Interrupt Nesting and Preemption

During interrupt handling, the CPU **automatically clears the Interrupt Flag (`IF`)** in `RFLAGS` upon entering the handler, effectively masking further maskable interrupts. The kernel may choose to re-enable interrupts (`sti`) inside the handler to allow **interrupt nesting**, where a higher-priority interrupt can preempt the current handler. Whether nesting is permitted is a kernel design choice (Linux generally keeps interrupt handlers brief and defers work to softirqs/tasklets).

If the current handler (e.g., the timer interrupt) detects that the running process has exhausted its time slice, it may set `TIF_NEED_RESCHED`. On the return path, the kernel checks this flag and may invoke the **scheduler** to switch to a different runnable task rather than resuming the preempted process.

### 3.5 Returning to User Mode

When the handler completes and no scheduling is required:

1. The kernel restores the general-purpose registers (and FPU/SIMD state if saved) from the kernel stack.
2. For the legacy `int` / interrupt-based path, the `iret` instruction is used. `iret` pops from the kernel stack in reverse order: `RIP`, `CS`, `RFLAGS`, `RSP`, `SS` (and any error code, which the kernel must have removed beforehand). `iret` supports arbitrary privilege-level transitions.
3. For the `syscall` entry path, the `sysret` instruction is used instead. `sysret` restores `RIP` from `RCX` and `RFLAGS` from `R11`, pops nothing from the stack, and can only return from CPL=0 to CPL=3.

`iret` and `sysret` are **not interchangeable** — they are paired with their respective entry mechanisms (`int`/interrupt gate and `syscall`).

---

## 4. Background Notes

User mode and kernel mode (CPL=3 and CPL=0) are **CPU hardware protection rings** built into the x86 architecture. The operating system *runs* in these rings — kernel code executes at CPL=0, user-space code executes at CPL=3 — but the OS itself does not "have" user and kernel modes as independent properties. Rather, the OS leverages the CPU's privilege-level mechanism to enforce isolation between its own trusted code and untrusted user processes.

The CPU executes kernel functionality only during these four entry points: (a) servicing a hardware interrupt, (b) executing a system call, (c) handling a processor exception, or (d) running the scheduler to switch to a new thread. At all other times, the CPU is either executing user-space code or idling in a low-power halt state.

For a user-space process, only system calls, interrupts, and exceptions can cause the CPU to transition from CPL=3 to CPL=0, thereby gaining access to kernel memory and redirecting the instruction pointer into kernel code.

**Memory access control** is enforced jointly by the CPU privilege level (CPL) and the Memory Management Unit (MMU) through page-table entries. Each page-table entry carries a **U/S (User/Supervisor) bit**:

- `U/S = 0`: Supervisor page — accessible only when CPL ≤ 2 (i.e., kernel mode).
- `U/S = 1`: User page — accessible from any privilege level.

Thus, "accessing kernel memory" requires not only CPL=0 but also that the target pages be mapped as Supervisor pages. Conversely, kernel-mode code can freely access user-space memory (subject to SMAP/SMEP mitigations on modern CPUs), which is essential for system calls like `read`/`write` that operate on user-provided buffers.
