# Barnes–Hut algorithm

## Basic idea

Barnes–Hut accelerates all-pairs N-body interactions by grouping sufficiently distant bodies. It builds a quadtree in two dimensions or an octree in three, stores aggregate mass and centre of mass in each region, and approximates a distant region as one body. This reduces a typical simulation step from $O(n^2)$ to $O(n\log n)$.

## Key formulas

- Exact force accumulation performs $\binom{n}{2}=O(n^2)$ pair interactions.
- Opening criterion: approximate a node when $s/d<\theta$, where $s$ is its width and $d$ its distance from the target.
- Smaller $\theta$ opens more nodes and improves accuracy; larger $\theta$ performs more approximation and is faster.
- Aggregate mass: $M=\sum_i m_i$.
- Centre of mass: $\mathbf{c}=M^{-1}\sum_i m_i\mathbf{x}_i$.
- Typical cost per step: tree construction plus traversal, $O(n\log n)$ for well-behaved distributions.

## Resources

- [Barnes and Hut, “A hierarchical O(N log N) force-calculation algorithm”](https://doi.org/10.1038/324446a0)
- [A Distributed-Memory Simulation of the Andromeda-Milky Way Collision](https://www.isub.dev/reports/andromeda-milky-way)
