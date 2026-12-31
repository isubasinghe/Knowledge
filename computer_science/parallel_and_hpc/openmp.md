# OpenMP

## Basic idea

OpenMP is a directive-based API for shared-memory parallel programming in C, C++, and Fortran. It provides fork–join parallel regions, work-sharing loops, tasks, synchronization, reductions, scheduling policies, and affinity controls while leaving memory shared between threads.

## Key formulas

- `parallel for` partitions loop iterations among a team of threads.
- `schedule(static)` minimizes scheduling overhead; `schedule(dynamic)` can improve load balance for irregular work.
- A reduction combines thread-local values using an associative operator.
- Task dependencies express a DAG: `depend(in: ...)` and `depend(out: ...)` release work when its inputs are ready.
- Barriers establish ordering but reduce available parallelism when tasks finish at different times.
- OpenMP targets shared memory; MPI communicates between separate process address spaces.

## Resources

- [OpenMP](https://www.openmp.org/)
- [Parallel Smith-Waterman with OpenMP](https://www.isub.dev/reports/parallel-smith-waterman)
