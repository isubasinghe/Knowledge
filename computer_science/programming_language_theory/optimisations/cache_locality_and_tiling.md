# Cache locality and tiling

## Basic idea

Cache-aware code orders memory accesses so the active working set stays near the processor. Tiling splits a large iteration space into blocks that reuse data before eviction. Good layouts exploit spatial and temporal locality while keeping independently written data on separate cache lines.

## Key formulas

- Row-major address: $\operatorname{addr}(A[i][j])=B+(iN+j)\,w$ for row length $N$ and element width $w$.
- A tile should ideally keep its repeatedly accessed working set below the target cache capacity.
- Arithmetic intensity: $I=\text{operations}/\text{bytes transferred}$.
- False sharing occurs when threads modify distinct values in the same cache line, causing coherence traffic.
- Padding or ownership-aligned partitions can isolate independently written values by cache line.
- Tiling trades fewer cache misses for loop overhead, boundary handling, and sometimes less parallelism.

## Resources

[Parallel Smith-Waterman with OpenMP](https://www.isub.dev/reports/parallel-smith-waterman)
