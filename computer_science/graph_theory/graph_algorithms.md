# Graph algorithms

## Basic idea

Graph algorithms exploit structure such as reachability, weights, cuts, and acyclicity. The representation matters: adjacency lists give $O(|V|+|E|)$ traversal for sparse graphs, while adjacency matrices provide constant-time edge lookup at quadratic space cost.

## Key formulas

- BFS and DFS: $O(|V|+|E|)$ with adjacency lists.
- Dijkstra with a binary heap: $O((|V|+|E|)\log|V|)$ for non-negative weights.
- Bellman–Ford: $O(|V||E|)$ and detects reachable negative cycles.
- Kruskal: sort edges and join components with disjoint sets, $O(|E|\log|E|)$.
- Max-flow/min-cut: maximum $s$–$t$ flow equals minimum $s$–$t$ cut capacity.
- Hall's marriage theorem: a bipartite graph has a matching covering $X$ iff $|N(S)|\ge|S|$ for every $S\subseteq X$.
- Topological ordering exists exactly when a directed graph is acyclic.

## Resources

[https://en.wikipedia.org/wiki/Graph\_algorithm](https://en.wikipedia.org/wiki/Graph_algorithm)
