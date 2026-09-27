# SIMD vectorization

## Basic idea

Single instruction, multiple data (SIMD) executes one operation across several packed values. Compilers can vectorize regular loops automatically, while architecture-specific intrinsics expose operations such as x86 AVX directly. Performance depends on data layout, alignment, dependencies, and memory bandwidth.

## Key formulas

- A $W$-bit register processes $W/b$ elements of width $b$ in one vector instruction.
- Ideal compute-bound speedup is at most the lane count, before instruction and memory overheads.
- Contiguous unit-stride loads are cheaper than gathers from unrelated addresses.
- Loop-carried dependencies can prevent vectorization; independent sequences can provide lane-level parallelism.
- Masks handle conditional lanes but still consume vector execution resources.
- SIMD and thread parallelism compose: vectorize within each thread and partition work across cores.

## Resources

[Parallel Smith-Waterman with OpenMP](https://www.isub.dev/reports/parallel-smith-waterman)
