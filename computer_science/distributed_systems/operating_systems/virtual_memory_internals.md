# Virtual-memory internals

## Basic idea

Virtual memory translates per-process virtual addresses through multilevel page tables. TLBs cache translations, while operating systems coordinate page-table changes across cores and preserve permissions during mapping, unmapping, and context switches.

## Key facts

- A multilevel radix tree allocates lower page-table levels only for populated address ranges and indexes each level with part of the virtual address.
- A TLB miss invokes a hardware or software page-table walk; huge pages trade larger allocation units for greater TLB reach.
- ASIDs or PCIDs tag translations by address space and reduce flushes on context switches.
- After changing a mapping, the kernel invalidates stale translations on relevant cores using a TLB shootdown and inter-processor interrupts or deferred schemes.
- Page-table updates require ordering so hardware walkers never observe invalid intermediate states.
- Copy-on-write initially shares read-only mappings and allocates a private page on a write fault.

## Resources

[https://en.wikipedia.org/wiki/Page_table](https://en.wikipedia.org/wiki/Page_table)
