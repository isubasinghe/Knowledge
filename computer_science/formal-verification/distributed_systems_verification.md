# Distributed systems verification

## Basic idea

Distributed-systems verification models nodes, messages, failures, and nondeterministic scheduling as a state machine. Safety invariants exclude bad states; liveness properties require desired events eventually to occur under explicit fairness and failure assumptions.

## Key formulas

- A behavior is a state sequence $s_0,s_1,\ldots$ satisfying an initial predicate and next-state relation.
- Safety: $\Box P$—invariant $P$ holds in every reachable state.
- Liveness: $\Box(P\Rightarrow\Diamond Q)$—whenever $P$ holds, $Q$ eventually follows.
- Refinement maps implementation states and steps to an abstract protocol.
- Inductive invariant: $Init\Rightarrow I$ and $I\land Next\Rightarrow I'$.
- Model checking explores a finite abstraction; theorem proving handles parameterized or unbounded systems.

## Resources

- [The TLA+ Home Page](https://lamport.azurewebsites.net/tla/tla.html)
- [Specifying Systems](https://lamport.azurewebsites.net/tla/book.html)
