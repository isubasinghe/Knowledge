# Coinduction

## Basic idea

Coinduction defines and proves properties of potentially infinite observations: streams, transition systems, reactive programs, and process equivalences. It is the dual viewpoint to induction over finite constructors.

## Key facts

- Inductive types are least fixed points; coinductive types are greatest fixed points.
- To prove equality coinductively, exhibit a bisimulation containing the pair of states.
- A relation $R$ is a bisimulation when related states make matching observations and transition to states related by $R$.
- Productivity replaces termination as the well-formedness condition: each finite observation must be obtainable in finite time.
- Guarded corecursion ensures recursive calls occur beneath a constructor or observable delay.

## Resources

[https://en.wikipedia.org/wiki/Coinduction](https://en.wikipedia.org/wiki/Coinduction)
