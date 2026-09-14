# Processes & Scheduler

Tsukasa provides a preemptive multitasking kernel with a POSIX-compatible process abstraction, multi-level priority scheduling, thread context switching, POSIX signal handling, and Shared Memory (SHM) IPC.

---

## 1. Process Control Block (`process_t`)

Defined in `proc/process.h`, each process is represented by a Process Control Block:

```c
struct process {
    uint32_t pid;                     // Process ID (1..255)
    uint32_t ppid;                    // Parent Process ID
    uint32_t pgid;                    // Process Group ID
    uint32_t sid;                     // Session ID
    uint32_t uid, gid;                // User and Group IDs
    uint32_t cpu_id;                  // CPU core assignment

    process_state_t state;            // Lifecycle state
    int exit_code;                    // Exit return code
    int wait_status;                  // Status for waitpid

    uint64_t kernel_rsp;              // Saved kernel stack pointer
    void *kernel_stack;               // Allocated kernel stack (32 KiB)
    uintptr_t kernel_stack_phys;      // Physical address of kernel stack
    void *user_stack;                 // Userspace stack (8 MiB default)
    uint64_t user_entry;              // Userspace entrypoint

    vm_space_t vm_space;              // Process virtual memory space (PML4)
    uint32_t shm_attachment_count;    // Active Shared Memory attachments

    int tty_id;                       // Attached virtual TTY
    char cwd[PROCESS_CWD_MAX];        // Current working directory
    char cmdline[PROCESS_CMDLINE_MAX];// Command line arguments
    fd_entry_t fds[32];               // Per-process File Descriptor Table

    uint32_t priority;                // Priority level (0..255, default 128)
    uint32_t time_slice;              // Timeslice ticks remaining
    uint64_t sched_ticks;             // Total CPU runtime ticks

    uint64_t signal_mask;             // Blocked signals bitmask
    uint64_t signal_pending;          // Pending unhandled signals
    signal_action_s sig_actions[64];  // Registered signal handlers

    process_t *parent;                // Pointer to parent process
    process_t *children[32];          // Pointers to child processes
    uint32_t child_count;             // Number of live children
};
```

---

## 2. Process Lifecycle States

Processes transition through standard POSIX-compatible lifecycle states:

```
                  +---------------+
                  |    CREATED    |
                  +---------------+
                          | (spawn / exec)
                          v
       +-----------> [  READY   ] <-----------+
       |                  |                   |
       | (timeslice)      | (scheduler pick)  | (event / wake)
       |                  v                   |
       |             [ RUNNING  ]             |
       |              /    |    \             |
       +-------------+     |     +------------+
                           |
             +-------------+-------------+
             |                           |
             v                           v
       [  BLOCKED  ]               [  SLEEPING ]
       (I/O, pipe, wait)           (sleep / delay)
             |
             v (exit / kill)
       [  ZOMBIE   ]
             |
             v (waitpid harvested by parent)
       [   DEAD    ] -> (Resources freed to PMM)
```

- **`PROCESS_CREATED`:** PCB initialized, stacks allocated, page table constructed.
- **`PROCESS_READY`:** Enqueued in the run-queue ready for execution.
- **`PROCESS_RUNNING`:** Currently executing instructions on the CPU.
- **`PROCESS_BLOCKED`:** Waiting for file I/O, IPC message, pipe data, or child process.
- **`PROCESS_SLEEPING`:** Paused until a timer threshold expires.
- **`PROCESS_ZOMBIE`:** Execution ended; retaining exit status until harvested by parent via `waitpid`.
- **`PROCESS_DEAD`:** Resources, page tables, and stacks reclaimed by kernel.

---

## 3. Preemptive Multi-Level Priority Scheduler

The scheduler (`proc/scheduler.c`, `proc/process.c`) implements priority-based preemptive round-robin scheduling:

1. **256 Priority Levels:** Priority spans from `0` (lowest / idle) to `255` (highest / real-time), with normal applications at `128`.
2. **Deterministic Run-Queues:** The scheduler maintains separate linked-list queues for each priority band. It always selects the highest priority non-empty queue.
3. **Timeslices:** When a process is scheduled, it is assigned a timeslice (default $4\text{ ticks} = 40\text{ ms}$).
4. **Preemption on Timer Tick (`IRQ 0`):**
   - The PIT $100\text{ Hz}$ interrupt handler calls `process_schedule_tick(current_rsp)`.
   - Decrements the running process's `time_slice`.
   - When `time_slice == 0`, the scheduler saves the running context, moves the process to the tail of its priority queue, selects the next ready process, and performs a context switch.

---

## 4. Context Switching Assembly (`switch.s`)

Context switching is performed at the assembly level in `proc/switch.s`:

```nasm
global process_switch_context
process_switch_context:
    ; RAX = pointer to old process struct
    ; RDI = pointer to new process struct

    ; 1. Save callee-saved registers of old task
    push rbx
    push rbp
    push r12
    push r13
    push r14
    push r15
    pushfq

    ; 2. Save current RSP to old_process->kernel_rsp
    mov [rax + OFF_KERNEL_RSP], rsp

    ; 3. Load new RSP from new_process->kernel_rsp
    mov rsp, [rdi + OFF_KERNEL_RSP]

    ; 4. Switch CR3 page table if address spaces differ
    mov rdx, [rdi + OFF_CR3]
    mov rcx, cr3
    cmp rcx, rdx
    je .same_cr3
    mov cr3, rdx
.same_cr3:

    ; 5. Update TSS.RSP0 for Ring 3 privilege transitions
    mov rax, [rdi + OFF_STACK_TOP]
    mov [tss_rsp0], rax

    ; 6. Restore callee-saved registers of new task
    popfq
    pop r15
    pop r14
    pop r13
    pop r12
    pop rbp
    pop rbx
    ret
```

---

## 5. Kernel Synchronization and SMP Safety

Tsukasa provides primitives designed for multi-core Symmetric Multiprocessing (SMP) and interrupt-safe synchronization:

### Architectural Spinlocks (`include/spinlock.h`)
* `spin_lock_irqsave(&lock, flags)`: Saves processor flags (`RFLAGS`) via `pushfq` and disables interrupts (`cli`) before acquiring the test-and-set spinlock.
* `spin_unlock_irqrestore(&lock, flags)`: Releases the spinlock and restores the exact previous `RFLAGS` via `popfq` with compiler memory barriers (`"memory"`, `"cc"`). This prevents nested critical sections from prematurely re-enabling interrupts or modifying processor state.

### Wait Queues (`sys/wait_queue.h`, `sys/wait_queue.c`)
Used by VFS pipes, sockets, and device drivers to coordinate sleep and wakeup cycles without lost-wakeup race conditions:
* `wait_queue_prepare_to_wait(h, entry)`: Acquires the queue spinlock with IRQ save, links the calling process, transitions state to `PROCESS_BLOCKED`, and unlocks the queue.
* `wait_queue_finish_wait(h, entry)`: Removes the entry from the queue and restores the process to `PROCESS_RUNNING` upon returning from scheduler yield.
* `wait_queue_wake_all(h)`: Wakes all blocked threads waiting on a condition and marks them `PROCESS_READY`.

### Fast User-Space Mutexes (Futex, `sys/futex.c`)
Provides high-performance userland synchronization via the `sys_futex` system call:
* `FUTEX_WAIT`: Blocks the calling process on a 32-bit user memory address if the current value matches the expected integer.
* `FUTEX_WAKE`: Wakes a specified number of waiter processes queued on the target physical address.

---

## 6. Signal Subsystem

Tsukasa implements POSIX signals (`proc/signal.c`):
* 64-bit Signal Mask (`signal_mask`): Blocks specific signals from delivery.
* Pending Bitfield (`signal_pending`): Stores queued signals.
* Signal Actions:
  * `SIGNAL_ACTION_DEFAULT` (`0`): Terminate process (`SIGINT`, `SIGKILL`, `SIGSEGV`).
  * `SIGNAL_ACTION_IGNORE` (`1`): Discard signal without action.
  * `SIGNAL_ACTION_HANDLER` (`2`): Transfers execution to registered user signal handler.
* Core Signals Supported:
  * `SIGINT` (2): Terminal interrupt (Ctrl+C).
  * `SIGKILL` (9): Immediate termination.
  * `SIGTERM` (15): Polite termination request.
  * `SIGUSR1` (10): Custom user-defined application signal.
* Syscall Controls: `sys_kill`, `sys_sigaction`, `sys_sigprocmask`.

---

## 7. Shared Memory (SHM) IPC

The SHM subsystem (`ipc/shm.c`) allows inter-process communication:
* `shm_create(size)`: Allocates contiguous physical pages and registers a global SHM identifier.
* `shm_attach(shm_id, addr)`: Maps the shared physical frames into the calling process's page table at the requested virtual address.
* `shm_detach(shm_id)`: Unmaps the pages from the process page table.
* `shm_destroy(shm_id)`: Releases the underlying physical frames when all active attachments are detached.

---

## 8. Process Creation and Lifecycle Management

* `process_spawn_kernel(name, entry)`: Creates an independent kernel thread running within the unified kernel address space.
* `process_spawn_user(path, argv, envp)`: Spawns an isolated userspace executable from an ELF64 binary with dedicated standard file descriptors (`stdin`, `stdout`, `stderr`) and working directory.
* `process_waitpid(caller_pid, target_pid, options, status_out)`:
  * Blocks the caller until the specified child process changes state.
  * Supports `WNOHANG` for non-blocking status polling.
  * Reaps zombie child processes, freeing their kernel stack, thread descriptors, and returning memory to the allocator.

