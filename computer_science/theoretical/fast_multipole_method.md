# Fast multipole method

## Basic idea

The fast multipole method (FMM) accelerates pairwise interactions governed by kernels such as gravitational or electrostatic potentials. It organizes points hierarchically, evaluates nearby interactions directly, and represents distant groups with truncated multipole and local expansions. For fixed accuracy, suitable FMM variants can achieve $O(n)$ work.

## Key formulas

- Direct all-pairs evaluation: $\phi_i=\sum_{j\ne i}K(x_i,x_j)q_j$, costing $O(n^2)$.
- Far-field interactions use an expansion truncated to order $p$ rather than visiting each source.
- The required order commonly grows with requested accuracy: $p=O(\log(1/\varepsilon))$.
- For fixed $\varepsilon$, hierarchical passes can take $O(n)$ time and $O(n)$ space.
- Unlike Barnes–Hut, FMM groups both sources and targets and translates information between tree levels.

## Resources

- [Greengard and Rokhlin, “A fast algorithm for particle simulations”](https://doi.org/10.1016/0021-9991(87)90140-9)
- [A Distributed-Memory Simulation of the Andromeda-Milky Way Collision](https://www.isub.dev/reports/andromeda-milky-way)
