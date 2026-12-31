# Herlihy's consensus hierarchy and wait-free universality

## Basic idea

Herlihy's consensus hierarchy classifies shared-memory synchronization primitives by their *consensus number*: the maximum number of asynchronous processes that can solve wait-free consensus using only instances of that object and atomic read/write registers. Primitives at the top of the hierarchy ($\infty$) are *universal*: they can implement any deterministic sequential object wait-free.

## Key facts

- Consensus number $1$: atomic read/write registers (cannot solve 2-process wait-free consensus).
- Consensus number $2$: test-and-set, swap, fetch-and-add, FIFO queues, and stacks.
- Consensus number $2m-2$: $m$-register atomic assignment; an $n$-consensus object sits at level $n$.
- Consensus number $\infty$: compare-and-swap (CAS), load-linked/store-conditional (LL/SC), and memory-to-memory swap.
- Separation theorem: no object with consensus number $k$ can wait-free implement an object with consensus number $> k$ for more than $k$ processes.
- Universality theorem (Herlihy): any sequential object with a total specification admits a wait-free linearizable implementation from consensus-number-$\infty$ objects via a shared log, an *announce* array, and *helping* so stalled threads complete within bounded steps.
- Practical wait-free simulations (e.g., Timnat–Petrank) keep a lock-free fast path and invoke helping only when a thread experiences contention.

## Resources

- [Herlihy, “Wait-Free Synchronization” (ACM TOPLAS 1991)](https://doi.org/10.1145/114005.102808)
- [Timnat & Petrank, “A Practical Wait-Free Simulation for Lock-Free Data Structures” (PPoPP 2014)](https://doi.org/10.1145/2555243.2555261)
- [Consensus number](https://en.wikipedia.org/wiki/Consensus_number)
