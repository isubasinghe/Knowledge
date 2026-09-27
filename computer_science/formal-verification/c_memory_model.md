# C memory model

## Basic idea

The C11 memory model defines how threads interact through atomic and non-atomic objects. It distinguishes compiler and hardware freedom from the ordering guarantees requested by the program. A data race involving a non-atomic object is undefined behaviour, while atomic operations can establish synchronization without requiring sequential consistency everywhere.

## Key formulas

- *Sequenced-before* orders evaluations within one thread.
- A release operation read by an acquire operation creates a *synchronizes-with* edge.
- *Happens-before* is the transitive closure of sequenced-before and synchronizes-with.
- Conflicting non-atomic accesses without happens-before, where at least one is a write, form a data race.
- Memory orders: `relaxed`, `acquire`, `release`, `acq_rel`, and `seq_cst`.
- Data-race-free programs using suitable synchronization behave sequentially consistently: DRF-SC.

## Resources

[https://en.cppreference.com/w/c/atomic/memory\_order](https://en.cppreference.com/w/c/atomic/memory_order)
