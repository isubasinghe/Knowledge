# Memory fences

## Basic idea

Memory fences constrain the ordering or visibility of memory operations that hardware or compilers might otherwise reorder. Their exact meaning depends on both the language memory model and the target ISA.

## Key facts

- Acquire prevents later operations from moving before the acquire; release prevents earlier operations from moving after the release.
- A full fence constrains ordering in both directions, but does not by itself make non-atomic accesses race-free.
- On x86-TSO, locked operations and `mfence` handle cases not already ordered by the relatively strong model; ARM and RISC-V expose more fine-grained barriers.
- C and C++ fences participate in synchronization only through specified relations involving atomic operations; they are not portable hardware-barrier intrinsics.
- Compiler barriers constrain compile-time movement but need not emit an instruction or impose hardware ordering.
- Correct fence placement is proved against allowed executions, not by treating a fence as a global cache flush.

## Resources

[https://en.wikipedia.org/wiki/Memory_barrier](https://en.wikipedia.org/wiki/Memory_barrier)
