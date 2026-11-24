# Memory Management

Tsukasa implements a multi-tier `x86_64` memory architecture:
1. **Physical Memory Manager (PMM):** 4 KiB frame bitmap allocator.
2. **Virtual Memory Manager (VMM):** 4-level `x86_64` page table manager with Higher-Half Direct Map (HHDM), PAT Write-Combining (`MMU_FLAG_WC`), and syscall user-pointer validation.
3. **Kernel Dynamic Heap:** Constant-time Two-Level Segregated Fit (**TLSF**) allocator.
4. **Kernel Object Caching:** Fixed-size **SLAB** caches.
5. **Unified Bounded LRU Page Cache:** Shared 4 KiB page cache (`mm/pagecache.c`) backing block filesystems (`ext4` and `FAT32`).

---

## 1. Physical Memory Manager (PMM)

The PMM (`mm/pmm.c`, `mm/pmm.h`) manages physical 4 KiB frames using a bitmap derived from the Limine memory map (`tsukasa_boot_info`):
* Reserves low memory (`< 1 MiB`), loaded kernel sections, and boot modules (`initrd.tar.lz4`, Limine blobs).
* Marks usable regions free (`pmm_alloc`, `pmm_alloc_pages`, `pmm_free`, `pmm_free_pages`).
* Exposes metrics (`pmm_total_page_count`, `pmm_used_page_count`, `pmm_free_page_count`) to `/proc` and `sysfetch`/`free`.

---

## 2. Virtual Memory Manager (`mm/vmm_x64.c`)

Manages 4-level canonical `x86_64` paging (`PML4 -> PDPT -> PD -> PT`) and Limine's HHDM (`g_hhdm_offset`):

### Page Mapping Flags (`include/paging.h`)
| Flag | Value | Meaning |
| :--- | :--- | :--- |
| `PAGING_MAP_READ` | `1ULL << 0` | Present / readable page |
| `PAGING_MAP_WRITE` | `1ULL << 1` | Read/Write allowed (`R/W`) |
| `PAGING_MAP_EXEC` | `1ULL << 2` | Executable (clears `NX` bit 63 when supported) |
| `PAGING_MAP_USER` | `1ULL << 3` | Ring-3 accessible (`U/S`) |
| `PAGING_MAP_GLOBAL` | `1ULL << 4` | Global across `CR3` reloads (`G`) |
| `PAGING_MAP_DEVICE` | `1ULL << 5` | Uncacheable MMIO (`PCD` + `PWT`) |
| `PAGING_MAP_WC` / `MMU_FLAG_WC` | `1ULL << 6` | Write-Combining via `IA32_PAT` entry |

### PAT Write-Combining (`MMU_FLAG_WC`)
* `vmm_x64_init_pat_cpu()` programs `MSR_IA32_PAT` consistently across the BSP and every AP (`sys/smp.c` tracks per-CPU `pat_msr`) when `CPUID` reports PAT support, falling back cleanly to uncacheable (UC) on CPUs without PAT.
* Both kernel framebuffer mappings (`vmm_map_wc_region()` in `kernel_main.c`) and userspace `/dev/fb0` mappings (`fb_mmap()` in `drv/fb.c`) use `PAGING_MAP_WC` for high-throughput pixel blits without stalling on UC bus writes.

### Syscall User-Pointer Validation
`vmm_validate_user_ptr()` enforces strict Ring-3 pointer safety before any syscall reads or writes user buffers:
* Rejects higher-half kernel addresses and non-canonical ranges.
* Handles `len == 0` pointers safely without bypassing address-range validation.
* Verifies every page in `[ptr, ptr + len)` is mapped with `USER` (and `WRITE` when writing), returning `-EFAULT` otherwise.

### Per-Process Address Spaces (`mm/vm_space.c`)
* `vmm_create_address_space()` copies the upper 256 PML4 entries (`256..511`) from the kernel master PML4 so interrupts and syscalls remain mapped, while isolating lower-half user entries (`0..255`).
* Mixed `4 KiB` / `2 MiB` (`PDE_PS`) ranges are pre-checked atomically in `unmap_pages_nolock()` and `vmm_protect_pages()` before mutating PTEs.

---

## 3. TLSF Heap & SLAB Allocator

* **TLSF (`mm/heap.c`, `mm/tlsf.c`):** Provides deterministic `O(1)` kernel allocations over a dynamically expandable pool (`tlsf_add_pool()`), with clamped `fl`/`sl` indices and arithmetic overflow guards.
* **SLAB (`mm/slab.c`):** Caches fixed-size kernel objects directly from PMM pages.

---

## 4. Unified Bounded LRU Page Cache (`mm/pagecache.c`)

Added to unify block-storage caching across `ext4` and `FAT32`:
* **Object & Page Keyed:** Indexes cached `4 KiB` blocks by `(obj_id, page_index)` through `pagecache_ops_t` (`readpage`, `writepage`) callbacks.
* **Active / Inactive LRU Lists & Bounded Limits:** Tracks `total_pages`, `active_pages`, `inactive_pages`, `dirty_pages`, `max_pages`, and `low_free_watermark` (`pagecache_set_limits()`, `pagecache_stats()`).
* **Pinned & Busy Page Protection:** Active users hold `pin_count`; dirty eviction writes back safely before reclaiming physical frames.
* **Synchronization:** `pagecache_sync_obj()` and `pagecache_sync_all()` flush dirty pages on `fsync()`, `sync()`, `umount2()`, and kernel shutdown/reboot (`vfs_shutdown()`).

---

## Planned Upgrades
See the [Development Roadmap](Roadmap) for upcoming memory work: a zoned buddy PMM with `struct page` refcounts, per-process RB-tree VMAs, synchronous SMP TLB shootdowns, demand-paged file-backed `mmap`, copy-on-write `fork()`, and SMEP/SMAP/UMIP/ASLR hardening.
