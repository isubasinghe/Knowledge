# distributed\_systems

## Basic idea

Multiple networked nodes that coordinate to appear as one system. The interesting problems all come from partial failure, asynchrony, and the absence of a global clock.

## Key formulas

- CAP: under partition, choose either consistency or availability
- CALM: coordination-free eventual consistency is achievable iff the program is logically monotonic.
- FLP: no deterministic consensus in async with even one crash failure; partial synchrony (DLS) keeps safety always and achieves liveness after $\mathrm{GST}$.
- Quorum: $R + W > N$ ⇒ read sees most recent write
- $f$-Byzantine consensus needs $N \ge 3f+1$ nodes
- Causality: $a\rightarrow b$ is a partial order; vector clocks capture it exactly.
- Failure detectors classify which crash suspicions eventually become complete and accurate; gossip protocols disseminate state and membership in $O(\log n)$ rounds.
- Chandy–Lamport records a consistent distributed cut; state-machine replication agrees on a deterministic command order.
- TCP flow control protects receivers; congestion control adapts in-flight data to network capacity.
- Consensus and atomic broadcast implement one another under standard assumptions; Herlihy's consensus hierarchy ranks shared-memory primitives from registers ($1$) to universal objects ($\infty$ such as CAS).
