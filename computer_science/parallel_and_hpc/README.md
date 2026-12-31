# parallel and HPC

## Basic idea

Parallel and high-performance computing studies how to decompose computation across multiple processing elements while minimizing synchronization, communication, and memory-bandwidth bottlenecks. Theoretical bounds (Amdahl, Gustafson, Brent, Roofline) govern achievable speedup, while abstract machine models (PRAM, BSP, LogP) and programming models (OpenMP, MPI, work stealing) structure execution.

## Key formulas

- Amdahl's law (fixed problem size): $S(p)\le\dfrac{1}{f+(1-f)/p}$ with limit $1/f$.
- Gustafson's law (scaled problem size): $S_G(p)=p-f(p-1)$.
- Universal Scalability Law: $S(p)=\dfrac{p}{1+\alpha(p-1)+\beta p(p-1)}$.
- Brent's theorem: greedy scheduling achieves $T_p\le T_1/p+T_\infty$.
- BSP superstep cost: $w+gh+L$; point-to-point message cost: $T(n)=\alpha+\beta n$.
- Roofline bound: attainable performance $\le\min(P_{\text{peak}},\ B\cdot I)$ for bandwidth $B$ and arithmetic intensity $I$.
- I/O lower bounds (Hong–Kung / Loomis–Whitney): standard $n\times n$ matmul requires $\Omega(n^3/\sqrt{M})$ words transferred.
