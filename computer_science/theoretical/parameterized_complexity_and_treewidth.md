# Parameterized complexity, treewidth, and Courcelle's theorem

## Basic idea

Parameterized complexity analyzes runtime not only in input size $n$ but also in a structural parameter $k$ (such as solution size or treewidth). A problem is *fixed-parameter tractable* (FPT) when the combinatorial explosion is confined strictly to $k$, leaving polynomial dependence on $n$.

## Key formulas

- Fixed-parameter tractable ($\mathrm{FPT}$): solvable in time $f(k)\cdot n^{O(1)}$ for some computable function $f$ independent of $n$ (contrast with $\mathrm{XP}$: $O(n^{f(k)})$).
- Kernelization: a polynomial-time preprocessing reduction mapping $(x,k)$ to an equivalent instance $(x',k')$ with $|x'|, k' \le g(k)$; a decidable problem is in $\mathrm{FPT}$ iff it admits a kernel.
- $W$-hierarchy: $\mathrm{FPT} \subseteq W[1] \subseteq W[2] \subseteq \cdots \subseteq \mathrm{XP}$; $k$-Clique is $W[1]$-complete and $k$-Dominating Set is $W[2]$-complete, giving strong evidence they are not FPT.
- Treewidth $\operatorname{tw}(G)$ measures how close a graph $G$ is to a tree via a *tree decomposition* (bags of vertices covering every edge and forming connected subtrees per vertex); width is $\max|B_i|-1$ (trees have $\operatorname{tw}=1$).
- Dynamic programming over a nice tree decomposition solves many $\mathrm{NP}$-hard graph problems (Independent Set, Vertex Cover, $3$-Coloring) in $2^{O(\operatorname{tw})}\cdot n$ time.
- Courcelle's theorem (1990): every graph property definable in monadic second-order logic ($\mathrm{MSO}_2$, allowing quantification over vertex and edge sets) is decidable in $f(\operatorname{tw}(G), |\varphi|)\cdot n$ linear time on graphs of bounded treewidth.

## Resources

- [Courcelle, “The Monadic Second-Order Logic of Graphs I” (Information and Computation 1990)](https://doi.org/10.1016/0890-5401(90)90043-H)
- [Cygan et al., *Parameterized Algorithms* (2015)](https://doi.org/10.1007/978-3-319-21275-3)
- [Parameterized complexity](https://en.wikipedia.org/wiki/Parameterized_complexity)
