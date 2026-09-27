# Storage engines

## Basic idea

A storage engine maps logical records and indexes onto memory and persistent devices. It balances read, write, and space amplification while coordinating caching, concurrency, logging, compaction, and recovery.

## Key facts

- B-trees optimize point and range access using page-sized, high-fanout nodes and in-place updates.
- LSM trees buffer writes, flush immutable sorted runs, and compact levels in the background.
- A buffer pool caches disk pages and controls eviction, flushing, and pinning.
- Write-ahead logging separates a sequential recovery record from later data-page writes.
- Bloom filters can avoid unnecessary lookups in immutable LSM runs.
- Important costs include read, write, and space amplification plus tail latency from compaction or flushing.

## Resources

[https://en.wikipedia.org/wiki/Database\_engine](https://en.wikipedia.org/wiki/Database_engine)
