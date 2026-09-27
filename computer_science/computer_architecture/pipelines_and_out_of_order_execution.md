# Pipelines and out-of-order execution

## Basic idea

Pipelining overlaps stages of multiple instructions. Out-of-order processors go further by executing ready instructions before older stalled ones while retiring results in program order, preserving precise architectural state.

## Key formulas

- $\mathrm{CPI}=\mathrm{CPI}_{base}+\mathrm{stall\ cycles/instruction}$.
- Throughput can approach one or more instructions per cycle even when individual instruction latency is longer.
- Data hazards: read-after-write is a true dependency; write-after-read and write-after-write are removed by register renaming.
- A reorder buffer commits completed instructions in order and supports recovery after misspeculation.
- A load/store queue tracks memory dependencies and ordering.
- Branch prediction exposes speculative instruction-level parallelism; a misprediction flushes younger work.

## Resources

[https://en.wikipedia.org/wiki/Out-of-order\_execution](https://en.wikipedia.org/wiki/Out-of-order_execution)
