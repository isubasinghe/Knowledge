# Message Passing Interface

## Basic idea

The Message Passing Interface (MPI) is a standard API for coordinating processes with separate address spaces, especially on clusters and supercomputers. Implementations such as Open MPI provide point-to-point operations, collective communication, process groups, and communicators without imposing a shared-memory model.

## Key formulas

- Each process has a rank $r\in\{0,\ldots,p-1\}$ within a communicator.
- Point-to-point communication: `Send` / `Recv` move data between specific ranks.
- Collectives include `Bcast`, `Scatter`, `Gather`, `Allgather`, `Reduce`, and `Allreduce`.
- A simple message-cost model is $T(n)=\alpha+\beta n$: startup latency $\alpha$ plus per-byte cost $\beta$.
- `Allgatherv` lets every rank receive variable-sized contributions from every other rank.
- Communication, synchronization, and load imbalance determine whether added processes improve runtime.

## Resources

- [MPI Forum specifications](https://www.mpi-forum.org/docs/)
- [Open MPI documentation](https://docs.open-mpi.org/)
- [A Distributed-Memory Simulation of the Andromeda-Milky Way Collision](https://www.isub.dev/reports/andromeda-milky-way)
