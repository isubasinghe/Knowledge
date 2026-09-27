# Cache coherence

## Basic idea

Cache coherence ensures that cores eventually agree on the value and write order of each individual memory location despite holding private cached copies. In invalidate-based protocols, a writer obtains exclusive ownership of a cache line and invalidates other copies. Coherence traffic therefore makes data layout part of concurrent-program performance.

## Key facts

- MESI states are Modified, Exclusive, Shared, and Invalid.
- A write to a shared line requires ownership and invalidates other cached copies.
- False sharing occurs when cores modify different values that occupy the same cache line.
- Cache-line transfer can carry data directly between cores without a round trip to DRAM.
- Coherence concerns a single location; a memory-consistency model constrains ordering across multiple locations.
- Padding, batching, ownership partitioning, and reduced synchronization can lower coherence traffic.

## Resources

[https://en.wikipedia.org/wiki/Cache\_coherence](https://en.wikipedia.org/wiki/Cache_coherence)
