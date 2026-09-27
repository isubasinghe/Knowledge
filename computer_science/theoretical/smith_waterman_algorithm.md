# Smith–Waterman algorithm

## Basic idea

Smith–Waterman is a dynamic-programming algorithm for optimal local sequence alignment. Its computer-science interest lies in its regular matrix dependencies: each cell depends only on its north, west, and north-west neighbours, exposing parallelism along anti-diagonals.

## Key formulas

- $H_{i,j}=\max\{0,\ H_{i-1,j-1}+s(x_i,y_j),\ H_{i-1,j}-g,\ H_{i,j-1}-g\}$.
- The zero term allows a local alignment to begin anywhere.
- Traceback begins at the largest matrix entry and ends on reaching zero.
- For lengths $m$ and $n$: $O(mn)$ time and $O(mn)$ space with full traceback.
- Scores alone can be computed in $O(\min(m,n))$ space.
- Cells on the same anti-diagonal can execute concurrently once the preceding wavefronts complete.

## Resources

- [Smith and Waterman, “Identification of common molecular subsequences”](https://doi.org/10.1016/0022-2836(81)90087-5)
- [Parallel Smith-Waterman with OpenMP](https://www.isub.dev/reports/parallel-smith-waterman)
