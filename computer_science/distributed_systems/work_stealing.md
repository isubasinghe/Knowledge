# Greedy scheduling and work stealing

## Basic idea

A greedy scheduler runs any available ready work whenever a processor is idle. Work stealing implements this distributively: each worker consumes from its own deque and idle workers steal work from others, usually from the opposite end.

## Key formulas

- For a computation with work $T_1$ and span $T_\infty$, any scheduler needs $T_p\ge\max(T_1/p,T_\infty)$.
- A greedy scheduler gives $T_p\le T_1/p+T_\infty$ up to rounding, hence constant-factor optimality.
- Under randomized work stealing for a fully strict computation, expected running time is $T_1/p+O(T_\infty)$.
- Owners usually push and pop at one deque end; thieves steal from the other to reduce contention and take coarse-grained work.
- The classic space and communication bounds depend on computation structure, deque semantics, and scheduling assumptions.

## Resources

[https://en.wikipedia.org/wiki/Work_stealing](https://en.wikipedia.org/wiki/Work_stealing)
