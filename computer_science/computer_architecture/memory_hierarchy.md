# Memory hierarchy

## Basic idea

A memory hierarchy combines small fast storage with progressively larger slower storage. Caches exploit temporal and spatial locality, TLBs cache virtual-to-physical translations, and prefetchers attempt to move data before demand accesses stall execution.

## Key formulas

- $AMAT=t_{hit}+r_{miss}p_{miss}$.
- Cache location: block address maps to a set; associativity determines candidate lines within that set.
- Working sets larger than a cache level create capacity misses; conflicting mappings create conflict misses.
- A TLB miss requires a hardware or software page-table walk.
- Huge pages increase TLB reach but increase allocation granularity and fragmentation risk.
- Roofline bound: performance $\leq\min(P_{peak},\ bandwidth\times arithmetic\ intensity)$.
- Hardware prefetchers detect streams, strides, or correlations and issue speculative fills before demand accesses.
- Prefetch timeliness, accuracy, and coverage trade latency reduction against wasted bandwidth and cache pollution.

## Resources

[https://en.wikipedia.org/wiki/Memory\_hierarchy](https://en.wikipedia.org/wiki/Memory_hierarchy)
