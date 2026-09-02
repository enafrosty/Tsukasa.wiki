# Memory Management

Tsukasa implements a three-tier memory architecture:
1. **Physical Memory Manager (PMM):** Frame-level bitmap allocator.
2. **Virtual Memory Manager (VMM):** 4-level x86_64 page table manager with Higher-Half Direct Map (HHDM).
3. **Kernel Dynamic Heap:** Two-Level Segregated Fit (**TLSF**) allocator providing $O(1)$ allocations.

---

## 📦 1. Physical Memory Manager (PMM)

The PMM (`mm/pmm.c`, `mm/pmm.h`) is responsible for tracking all 4 KiB physical memory frames.

```
Physical Address Space (4 KiB Frame Alignment)
[ 0x00000000 .. 0x00100000 ] -> Reserved (BIOS, IVT, BDA, VGA Text Buffer)
[ 0x00100000 .. Kernel End ] -> Reserved (Kernel .text, .rodata, .data, .bss)
[ Modules Start .. End      ] -> Reserved (initrd.img ramdisk payload)
[ Usable RAM Frame Ranges   ] -> Tracked as FREE (Bit = 1) in PMM Bitmap
```

### Bitmap Frame Allocator
- **State Representation:** 1 bit per 4 KiB frame (`1 = free`, `0 = allocated / reserved`).
- **Initialization (`pmm_init`):**
  - Parses either the Limine `tsukasa_boot_info` memory map or the Multiboot memory map.
  - Marks regions with type `TSUKASA_BOOT_MEM_USABLE` as free.
  - Explicitly protects low memory ($< 1\text{ MiB}$), kernel code/data segments, and loaded boot modules.
- **Allocation API:**
  - `uintptr_t pmm_alloc(void)`: Allocates a single 4 KiB physical page.
  - `uintptr_t pmm_alloc_pages(size_t count)`: Allocates contiguous physical frames using a first-fit linear scan.
  - `void pmm_free(uintptr_t phys)`: Releases a single physical page.
  - `void pmm_free_pages(uintptr_t phys, size_t count)`: Releases contiguous physical pages.
- **Introspection:** `pmm_total_page_count()`, `pmm_used_page_count()`, `pmm_free_page_count()`.

---

## 🌐 2. Virtual Memory Manager (VMM `x86_64`)

The 64-bit VMM (`mm/vmm_x64.c`, `mm/vmm_x64.h`) manages x86_64 4-level page tables:

```
Virtual Address (48-bit Canonical):
  47           39 38           30 29           21 20           12 11            0
 +---------------+---------------+---------------+---------------+---------------+
 |  PML4 Index   |   PDPT Index  |   PD Index    |   PT Index    |  Page Offset  |
 |   (9 bits)    |   (9 bits)    |   (9 bits)    |   (9 bits)    |   (12 bits)   |
 +---------------+---------------+---------------+---------------+---------------+
        |               |               |               |               |
        v               v               v               v               v
     [PML4] --------> [PDPT] ---------> [PD] ---------> [PT] ------> Physical Frame
```

### Higher-Half Direct Map (HHDM)
Limine maps all physical memory into the kernel address space starting at `g_hhdm_offset`. The VMM provides translation macros:
```c
uintptr_t vmm_phys_to_virt(uint64_t phys_addr) {
    return (uintptr_t)(phys_addr + g_hhdm_offset);
}

uint64_t vmm_virt_to_phys(uintptr_t virt_addr) {
    return (uint64_t)virt_addr - g_hhdm_offset;
}
```

### Page Protection Flags
Page table entries support fine-grained architectural bits:
- `PAGING_MAP_READ` (`0x01`): Page is present.
- `PAGING_MAP_WRITE` (`0x02`): Read/Write allowed (`R/W` bit).
- `PAGING_MAP_USER` (`0x04`): Ring 3 userspace accessible (`U/S` bit).
- `PAGING_MAP_EXEC` (`0x08`): Executable (clears the No-Execute `NX` bit 63).
- `PAGING_MAP_GLOBAL` (`0x10`): Global page across CR3 swaps (`G` bit).
- `PAGING_MAP_DEVICE` (`0x20`): Uncacheable device MMIO (Cache Disable `CD` + Write-Through `WT`).

### Memory Mapping Functions
- `vmm_map_pages(pml4, virt, phys, count, flags)`: Walks or dynamically allocates intermediate tables (PDPT, PD, PT) and creates page mappings.
- `vmm_unmap_pages(pml4, virt, count)`: Clears PTEs and invalidates TLB entries.
- `vmm_protect_pages(pml4, virt, count, flags)`: Modifies protection flags on existing page mappings.
- `vmm_map_io_region(phys_base, size, &virt_base)`: Safely maps device MMIO (e.g. Framebuffer, LAPIC, NIC registers) with uncacheable attributes.
- `tlb_flush_range(pml4, virt, count)`: Selectively flushes CPU TLB using `invlpg` for ranges $\le 32$ pages, or reloads `CR3` for larger batches.

---

## ⚡ 3. Two-Level Segregated Fit (TLSF) Kernel Heap

Tsukasa replaces traditional linked-list heap allocators with the **TLSF** (Two-Level Segregated Fit) algorithm (`mm/heap.c`, `mm/tlsf.c`).

### Why TLSF?
- **$O(1)$ Constant Time:** Both `kmalloc` and `kfree` execute in bounded, deterministic time regardless of heap fragmentation.
- **Low Fragmentation:** Segregates free blocks by major power-of-two size classes (First Level) and subdivided linear intervals (Second Level).
- **Self-Healing Safety Headers:** Every allocation is prepended with a validation header:
```c
typedef struct heap_alloc_header {
    uint64_t magic; // 0x4850414C4C4F434F ("HPALLOCO")
    size_t size;    // Requested allocation size in bytes
} heap_alloc_header_t;
```

### Dynamic Heap Growth
1. `heap_init()` allocates an initial **$1\text{ MiB}$** ($256$ pages) memory pool from PMM.
2. If `kmalloc()` exhausts the current pool, it automatically invokes `pmm_alloc_pages()` (minimum $32$ pages / $128\text{ KiB}$) and registers the new memory block with `tlsf_add_pool()`.
3. `kfree()` verifies the `HEAP_ALLOC_MAGIC` signature before releasing memory. If a corrupted header or double-free is detected, it logs a warning via `kprintf` and safely rejects the operation.

### Heap Statistics API
```c
heap_stats_t stats;
heap_get_stats(&stats);
// stats.pool_bytes          -> Total memory managed by TLSF
// stats.allocated_bytes     -> Currently live heap allocations
// stats.peak_allocated_bytes-> High-water mark of memory usage
```

---

## 👥 4. Process Virtual Address Spaces (`vm_space_t`)

Each process in Tsukasa owns an isolated Virtual Memory Space:
- `vmm_create_address_space(uint64_t *pml4_out)`: Allocates a new physical page for the PML4 table.
- **Kernel Sharing:** Automatically copies the upper 256 PML4 entries (`256..511`) from the master kernel PML4. This ensures that the kernel code, HHDM, heap, and hardware devices remain consistently mapped in every process context.
- **User Isolation:** The lower 256 PML4 entries (`0..255`) represent isolated userspace memory, ensuring processes cannot access or corrupt each other's memory.
- `vmm_destroy_address_space(pml4)`: Walks and frees all user-level page tables (PT, PD, PDPT) and returns physical frames to the PMM upon process exit.
