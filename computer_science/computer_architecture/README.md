# computer architecture

## Basic idea

Computer architecture connects instruction-set semantics to processor organization and performance. It covers pipelines, execution units, registers, caches, virtual memory, coherence, interconnects, accelerators, and the hardware/software contract.

## Key formulas

- CPU time: $T=\text{instructions}\times\mathrm{CPI}\times\text{cycle time}$.
- Speedup: $S=T_{old}/T_{new}$.
- Average memory access time: $AMAT=t_{hit}+r_{miss}p_{miss}$.
- Little's law: concurrency $=\text{throughput}\times\text{latency}$.
- Amdahl's law bounds gains from accelerating only part of a workload.
- DMA transfers data between devices and memory; IOMMUs translate and isolate device accesses.
- LRU has the stack property, so increasing a fully associative LRU cache cannot increase misses.
