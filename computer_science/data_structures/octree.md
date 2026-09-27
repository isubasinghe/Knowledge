# Octree

## Basic idea

An octree recursively partitions three-dimensional space into eight octants. Points or objects are stored in leaves, while internal nodes summarize a spatial region. Octrees support spatial search, collision detection, ray tracing, adaptive meshes, and hierarchical N-body algorithms such as Barnes–Hut.

## Key formulas

- Each internal node has at most $2^3=8$ children; the two-dimensional analogue is a quadtree.
- Child index around centre $(c_x,c_y,c_z)$: $[x\geq c_x]+2[y\geq c_y]+4[z\geq c_z]$.
- A balanced tree has height $O(\log n)$; an unbalanced tree can have height $O(n)$.
- For weighted points, store total mass $M=\sum_i m_i$ and centre of mass $\mathbf{c}=M^{-1}\sum_i m_i\mathbf{x}_i$ at each node.
- Fixed maximum depth bounds memory and traversal cost but controls spatial resolution.

## Resources

[https://en.wikipedia.org/wiki/Octree](https://en.wikipedia.org/wiki/Octree)
