# Parallel scaling

## Basic idea

Parallel scaling measures how effectively a program converts additional processors into lower runtime or greater throughput. Strong scaling keeps the problem size fixed; weak scaling grows the problem with the processor count. Serial work, communication, synchronization, and load imbalance ultimately limit scaling.

## Key formulas

- Speedup on $p$ processors: $S(p)=T_1/T_p$.
- Parallel efficiency: $E(p)=S(p)/p$.
- Amdahl's law: $S(p)\leq\dfrac{1}{f+(1-f)/p}$, where $f$ is the serial fraction.
- Maximum Amdahl speedup: $\lim_{p\to\infty}S(p)=1/f$.
- Gustafson's scaled speedup: $S_G(p)=p-f(p-1)$.
- Universal Scalability Law (Gunther): $S(p)=\dfrac{p}{1+\alpha(p-1)+\beta p(p-1)}$, capturing serialization ($\alpha$) and coherency/coordination delay ($\beta$) that can cause retrograde scaling.
- Work $T_1$ is total computation; span $T_\infty$ is the critical-path length and bounds parallelism by $T_1/T_\infty$.
- Greedy scheduling gives Brent's bound $T_p\le T_1/p+T_\infty$ (up to rounding conventions).
- Cost: $C(p)=pT_p$; a parallel algorithm is cost-optimal when $C(p)=\Theta(T_1)$.
- Apparent superlinear speedup can come from cache effects or from comparing different implementations; use equivalent work and baselines.

## Resources

- [https://en.wikipedia.org/wiki/Scalability](https://en.wikipedia.org/wiki/Scalability)
- [A Distributed-Memory Simulation of the Andromeda-Milky Way Collision](https://www.isub.dev/reports/andromeda-milky-way)
- [Parallel Smith-Waterman with OpenMP](https://www.isub.dev/reports/parallel-smith-waterman)
