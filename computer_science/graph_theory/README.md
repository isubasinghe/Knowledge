# graph theory

## Basic idea

Graph theory studies pairwise relationships using vertices and edges. In computer science, graphs model networks, dependencies, control flow, state spaces, dataflow, programs, and distributed systems.

## Key formulas

- Graph: $G=(V,E)$; directed edges satisfy $E\subseteq V\times V$.
- Handshaking lemma: $\sum_{v\in V}\deg(v)=2|E|$ for an undirected graph.
- Adjacency matrix: $A_{ij}=1$ when edge $(i,j)$ exists.
- Path reachability is the transitive closure of the edge relation.
- A tree is a connected acyclic graph and has $|E|=|V|-1$.
- Euler characteristic for a connected planar graph: $|V|-|E|+|F|=2$.

