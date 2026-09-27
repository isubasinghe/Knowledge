# State-space search

## Basic idea

State-space search explores configurations connected by actions until it reaches a goal. Algorithms differ in frontier order, duplicate detection, heuristic guidance, memory use, completeness, and optimality.

## Key formulas

- A search problem is $(S,A,T,s_0,G)$: states, actions, transition function, initial state, and goal predicate.
- BFS is complete and optimal for unit costs, using $O(b^d)$ time and memory.
- Uniform-cost search expands minimum path cost $g(n)$ and is optimal for positive costs.
- A* expands minimum $f(n)=g(n)+h(n)$.
- Admissibility: $h(n)\leq h^*(n)$; consistency: $h(n)\leq c(n,n')+h(n')$.
- Iterative deepening combines DFS-like memory with BFS-like completeness for unit costs.

## Resources

[https://en.wikipedia.org/wiki/Search\_algorithm](https://en.wikipedia.org/wiki/Search_algorithm)
