# blood-kernel

A from-scratch kernel written in [Blood](https://github.com/anomalyco/blood), with its structure
ported from Linux (`mm/`, `kernel/`, `arch/x86/`, `fs/`).

Status: early. Pure logic modules are tested; nothing boots yet.

| Module | Linux analogue | Tests |
| --- | --- | --- |
| `src/mm_frames.blood` | `mm/page_alloc.c` | frame bitmap allocator |
| `src/mm_paging.blood` | `arch/x86/mm/pgtable.c` | 4-level paging index math |
| `src/syscall_table.blood` | `arch/x86/entry/syscalls` | Linux x86-64 syscall numbers |
| `src/sched_runqueue.blood` | `kernel/sched/fair.c` | min-vruntime pick |
| `src/printk_ring.blood` | `kernel/printk` | log ring buffer |
| `src/proc_table.blood` | `kernel/fork.c`, `kernel/exit.c` | fork, exit, wait |
| `src/gdt.blood` | `arch/x86/kernel/cpu` | segment descriptors |
| `src/vfs_path.blood` | `fs/namei.c` | path normalization |

Run the tests (needs the Blood compiler, no LLVM):

```sh
blood test --engine vm src
```

CI runs the same command on every push (see `.github/workflows/test.yml`).

Not yet: a bare-metal x86-64 target in Blood, boot code, interrupts, real page tables, and a QEMU image.
