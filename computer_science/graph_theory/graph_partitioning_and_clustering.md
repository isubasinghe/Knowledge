# Graph partitioning and clustering

## Basic idea

Graph partitioning divides vertices while minimizing communication or cut cost, often under balance constraints. Community detection instead looks for groups with unusually dense internal connectivity. These objectives are related but encode different notions of a good grouping.

## Key formulas

- Edge cut: $\operatorname{cut}(S,\bar S)=|\{(u,v)\in E:u\in S,v\notin S\}|$.
- Conductance: $\phi(S)=\dfrac{\operatorname{cut}(S,\bar S)}{\min(\operatorname{vol}(S),\operatorname{vol}(\bar S))}$.
- Modularity: $Q=\dfrac{1}{2m}\sum_{ij}\left(A_{ij}-\dfrac{k_i k_j}{2m}\right)\delta(c_i,c_j)$.
- Louvain greedily moves vertices to improve modularity, contracts communities, and repeats hierarchically.
- Modularity has a resolution limit: small genuine communities may disappear inside a larger optimum.
- Incremental clustering updates affected regions rather than recomputing the full partition after every graph change.

## Resources

- [Incremental, Data-Parallel Graph Clustering](https://www.isub.dev/reports/incremental-data-parallel-graph-clustering)
- [https://en.wikipedia.org/wiki/Graph\_partition](https://en.wikipedia.org/wiki/Graph_partition)
