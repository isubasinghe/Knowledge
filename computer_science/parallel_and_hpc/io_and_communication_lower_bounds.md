# I/O and communication lower bounds

## Basic idea

Moving data between memory levels or across network links costs far more time and energy than floating-point arithmetic. I/O and communication lower bounds establish fundamental limits on the minimum data movement any algorithm must perform—independent of implementation tricks—guiding the design of cache-oblivious and communication-avoiding HPC algorithms.

## Key formulas

- External-memory (DAM) model: fast memory size $M$, block size $B$; scanning takes $\Theta(N/B)$ I/Os and comparison sorting requires $\Theta\!\left(\frac{N}{B}\log_{M/B}\frac{N}{B}\right)$ I/Os (Aggarwal–Vitter).
- Red–blue pebble game (Hong–Kung): models fast memory of size $M$ as red pebbles and slow memory as blue pebbles; data movement equals the number of red–blue transitions.
- Matrix multiplication lower bound (Hong–Kung / Irony–Toledo–Tiskin): any standard $O(n^3)$ matmul algorithm requires $\Omega\!\left(\frac{n^3}{\sqrt{M}}\right)$ words transferred sequentially, and $\Omega\!\left(\frac{n^3}{P\sqrt{M}}\right)$ words per processor across $P$ processors.
- Loomis–Whitney inequality generalizes Hong–Kung geometrically: bounding the volume of loop iterations ($|S|$) by projections onto array index spaces ($|S| \le \prod_j |\pi_j(S)|^{s_j}$) yields communication lower bounds for arbitrary nested loops and tensor contractions (Ballard et al.).
- Bandwidth-latency message bound: if $W$ words must cross a link and memory holds at most $M$ words, at least $\Omega(W/M)$ messages are required, bounding latency overhead $\alpha$.
- Communication-avoiding algorithms (tiled matmul, 2.5D/3D matmul, tall-skinny QR, $s$-step Krylov methods) replicate or restructure computation to match these lower bounds.

## Resources

- [Hong & Kung, “I/O Complexity: The Red-Blue Pebble Game” (STOC 1981)](https://doi.org/10.1145/800076.802486)
- [Aggarwal & Vitter, “The Input/Output Complexity of Sorting and Related Problems” (CACM 1988)](https://doi.org/10.1145/48529.48535)
- [Ballard et al., “Communication Lower Bounds and Optimal Algorithms for Numerical Linear Algebra” (Acta Numerica 2014)](https://doi.org/10.1017/S0962492914000038)
