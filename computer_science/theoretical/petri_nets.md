# Petri nets

## Basic idea

Petri nets model concurrent systems using places, transitions, and tokens. Unlike an interleaving-only state machine, they expose causality, conflict, and independent actions directly in the structure.

## Key facts

- A marking assigns a token count to every place.
- A transition is enabled when its input places contain the required tokens; firing consumes input tokens and produces output tokens.
- Reachability asks whether one marking can be obtained from another by firing transitions.
- Boundedness limits the number of tokens in each place; safety is 1-boundedness.
- Liveness asks whether transitions remain potentially fireable; deadlock freedom is weaker.
- Place and transition invariants derive conserved linear quantities from the incidence matrix.

## Resources

[https://en.wikipedia.org/wiki/Petri_net](https://en.wikipedia.org/wiki/Petri_net)
