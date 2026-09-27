# Non-uniform memory access

## Basic idea

In a NUMA machine, memory access latency and bandwidth depend on which processor owns the memory controller serving a page. Performance therefore depends on placing memory near the threads that use it, pinning work deliberately, and avoiding unnecessary movement across sockets.

## Key facts

- Local memory is usually faster than remote memory reached over an inter-socket link.
- First-touch placement assigns a physical page to the NUMA node of the thread that first writes it.
- Parallel initialization can distribute a large array according to the later work partition.
- Thread migration can turn formerly local accesses into remote accesses; affinity stabilizes placement.
- Interleaving pages can balance bandwidth when all workers access the same large region.
- NUMA effects can limit speedup even when the computational work is evenly divided.

## Resources

- [Linux NUMA memory policy](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html)
- [Parallel Smith-Waterman with OpenMP](https://www.isub.dev/reports/parallel-smith-waterman)
