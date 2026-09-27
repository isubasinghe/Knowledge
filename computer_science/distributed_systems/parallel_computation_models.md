# Parallel computation models

## Basic idea

Parallel models expose different costs. PRAM idealizes shared memory and counts synchronous steps; BSP charges for local work, bulk communication, and barriers; LogP models latency, per-message overhead, network capacity, and processor count.

## Key formulas

- PRAM variants distinguish concurrent access: EREW, CREW, CRCW, and their conflict-resolution rules.
- Work is the total operation count $T_1$; span $T_\infty$ is the critical path.
- A BSP superstep costs approximately $w+gh+L$: maximum local work $w$, maximum communicated words $h$, inverse bandwidth $g$, and barrier latency $L$.
- LogP parameters are latency $L$, overhead $o$, gap $g$, and processors $P$.
- LogGP adds a per-byte gap $G$ to distinguish long messages from short ones.
- A useful model must make communication, synchronization, and load imbalance visible enough to predict the target machine.

## Resources

- [Parallel random-access machine](https://en.wikipedia.org/wiki/Parallel_random-access_machine)
- [Bulk synchronous parallel](https://en.wikipedia.org/wiki/Bulk_synchronous_parallel)
- [LogP machine](https://en.wikipedia.org/wiki/LogP_machine)
