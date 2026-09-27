# Logical time and causality

## Basic idea

Distributed systems lack a single trustworthy global clock. Lamport's happened-before relation captures potential causality, while logical clocks attach timestamps that preserve some or all of that partial order.

## Key formulas

- $a\rightarrow b$ when both occur in process order, a message send precedes its receive, or by transitivity.
- Events are concurrent when neither $a\rightarrow b$ nor $b\rightarrow a$.
- A Lamport clock satisfies $a\rightarrow b\implies L(a)<L(b)$; the converse need not hold.
- Vector clocks satisfy $a\rightarrow b\iff V(a)<V(b)$ componentwise.
- On send, increment the local component; on receive, take the componentwise maximum and then increment locally.

## Resources

[https://en.wikipedia.org/wiki/Happened-before](https://en.wikipedia.org/wiki/Happened-before)
