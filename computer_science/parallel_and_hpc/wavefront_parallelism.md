# Wavefront parallelism

## Basic idea

Wavefront parallelism schedules a multidimensional computation by dependency frontiers. Work items on one frontier are independent and run concurrently; later frontiers wait only for the predecessors they consume. It is common in dynamic programming, stencil computations, image processing, and tiled numerical kernels.

## Key formulas

- For dependencies $(i-1,j)$, $(i,j-1)$, and $(i-1,j-1)$, all cells with equal $i+j$ form a parallel anti-diagonal.
- An $m\times n$ grid has $m+n-1$ scalar wavefronts.
- Wavefront width grows to $\min(m,n)$ and then shrinks, so available parallelism varies over time.
- Tiling replaces cells with blocks, improving locality and reducing synchronization frequency.
- A global barrier after every frontier is simple but can be replaced by task dependencies for finer-grained scheduling.

## Resources

[Parallel Smith-Waterman with OpenMP](https://www.isub.dev/reports/parallel-smith-waterman)
