# data\_structures

## Basic idea

Concrete representations of data that admit efficient operations. Choice of structure trades off time complexity, space complexity, and cache behaviour for each operation.

## Key formulas

- Big-O: $f(n) = O(g(n)) \iff \exists c, n_0.\ f(n) \le c g(n)$ for $n \ge n_0$
- Amortised cost: $\sum_i \hat c_i \ge \sum_i c_i$ (potential method)
- Hash-table load factor: $\lambda = n/m$
- Balanced BST height: $O(\log n)$
- Octree branching factor in 3D: $2^3=8$
- Non-blocking progress guarantees: wait-free $\subset$ lock-free $\subset$ obstruction-free.
- Persistent balanced trees use $O(\log n)$ path copying per update.
- Potential method: $\hat c_i=c_i+\Phi(D_i)-\Phi(D_{i-1})$ bounds amortized operation sequences.
