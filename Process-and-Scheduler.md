# Processes & Scheduler

Tsukasa implements a preemptive multitasking `x86_64` kernel with Ring-3 exception isolation, interruptible system calls, a 256-level priority scheduler, SMP AP work-queue draining, wait queues, futexes, signals, and Shared Memory (SHM).

---

## 1. Process Control Block (`proc/process.h`)

Key fields of `struct process` (`PROCESS_MAX_COUNT = 256`):
* **Identity & Hierarchy:** `pid`, `ppid`, `pgid`, `sid`, `uid`, `gid`, `parent`, `children[PROCESS_MAX_CHILDREN]`.
* **Execution Context:** `kernel_rsp`, `kernel_stack` (`32 KiB`), `user_stack` (`8 MiB`), `user_entry`, `vm_space_t` (per-process `PML4`), `cpu_id`.
* **Scheduling:** `state`, `priority` (`0..255`, default `128`), `time_slice` (`4` ticks = `40 ms` at `100 Hz`), `sched_ticks`, `exit_code`, `wait_status`.
* **Files & Streams:** `fds[PROCESS_MAX_OPEN_FILES]` (**256** open file descriptors per process), `tty_id`, `cwd[256]`, `cmdline[256]`, `umask`.
* **Signals & IPC:** `signal_mask`, `signal_pending`, `sig_actions[64]`, `shm_attachment_count`.

---

## 2. Process Lifecycle & Ring-3 Isolation

```text
  CREATED -> READY <---> RUNNING -> (exit / fatal signal) -> ZOMBIE -> (wait4 reap) -> DEAD
               ^           |
               |      BLOCKED / SLEEPING
               +---- (wait queue / futex / nanosleep wake)
```

* **Ring-3 Fault Isolation:** Hardware CPU exceptions triggered while `CS` is in Ring 3 (`(cs & 3) == 3`) such as `#PF`, `#GP`, `#UD`, or `#DE` isolate cleanly inside `arch/x86_64/cpu/idt.c`, terminating/signaling the offending user task with diagnostics rather than halting the kernel.
* **Kernel Stack Protection (`IST1`):** `#DF` and `#NMI` switch automatically onto dedicated per-CPU `IST1` stacks so corrupted or exhausted kernel stacks never silently triple-fault.
* **Spawn-Only Process Creation & Reaping:** User executables are currently spawned via `sys_spawn` / `sys_spawn_ex` (`elf64_spawn`). Exited child processes (including background startup helpers such as `net-bootstrap`) are reparented cleanly and reaped by `/bin/init` (PID 1) via `wait4`/`WNOHANG`.

---

## 3. Scheduler & Yield Mechanics (`proc/scheduler.c`, `proc/switch.s`)

1. **256 Priority Run-Queues:** Always selects the highest-priority runnable task with round-robin rotation on timeslice expiration (`40 ms`).
2. **Dedicated Yield Interrupt (`int 0x40`):** `process_yield()` triggers vector `0x40` rather than PIT timer vector `0x20`, preventing voluntary yields (for example, inside `nanosleep` or spin-free IPC waits) from artificially advancing system ticks or inflating CPU-usage metrics in `/proc/stat`.
3. **Interruptible System Calls (`sti`):** Blocking syscall paths run with interrupts enabled after `swapgs` and per-CPU `%gs` scratch state preservation, ensuring PIT ticks, storage IRQs, and preemption continue while tasks wait inside the kernel.
4. **Blocking Sleep (`sys_nanosleep`):** Puts callers into `PROCESS_SLEEPING` until deadline expiration instead of busy-waiting, keeping idle desktop CPU load near 1-2%.

---

## 4. SMP Execution Model (`sys/smp.c`)

* `smp_init()` brings every AP online with its own GDT, TSS (`IST1`), IDT, Local APIC, and hardware `IA32_PAT` state.
* Currently, the primary preemptive scheduler runs on the BSP behind `g_sched_lock`, while APs execute `work_queue_drain_loop()` for deferred kernel work items (`sys/work_queue.c`).
* **Synchronization Primitives:** `spin_lock_irqsave` / `spin_unlock_irqrestore` (`include/spinlock.h`), wait queues (`sys/wait_queue.c`) preventing lost-wakeup races, and futexes (`sys/futex.c` `FUTEX_WAIT` / `FUTEX_WAKE`).

---

## 5. Signals & Shared Memory (SHM)

* **Signals (`proc/signal.c`):** 64-bit masks (`signal_mask`, `signal_pending`), default actions, ignore, and handlers managed via `sys_rt_sigaction`, `sys_rt_sigprocmask`, `sys_rt_sigpending`, and `sys_kill`.
* **Shared Memory (`ipc/shm.c`):** Allocates multi-page physical regions (`sys_shm_create`) and maps them into client and compositor address spaces (`sys_shm_attach`, `sys_shm_detach`, `sys_shm_destroy`) for zero-copy Project Vanilla window buffers.

---

## Planned Upgrades
See the [Development Roadmap](Roadmap) for upcoming scheduler and process milestones: COW `fork()`, standard `execve()` with `PT_INTERP` + ELF `auxv`, full `rt_sigreturn` + `SIGCHLD`, PTYs + `termios` + job control, kernel threads/`clone()`, HPET/TSC/LAPIC timers, `XSAVE`, and per-CPU SMP runqueues.
