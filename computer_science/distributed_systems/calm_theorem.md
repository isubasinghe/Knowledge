# CALM theorem

## Basic idea

The CALM theorem (*Consistency As Logical Monotonicity*) characterizes exactly which distributed programs can run without coordination. A program has a consistent, coordination-free distributed implementation if and only if it is logically monotonic: adding more inputs only adds to the output and never retracts prior conclusions.

## Key formulas

- Monotonicity: $S_1 \subseteq S_2 \implies f(S_1) \subseteq f(S_2)$ — new facts never invalidate earlier deductions.
- Non-monotonic operations (negation, universal quantification, aggregation over a closed set, overwriting deletes) require knowing that *no more relevant inputs can arrive*, forcing synchronization or consensus.
- Coordination-free consistency means replicas converge to the same final state regardless of message delay, reordering, or duplication, without blocking for agreement.
- In Datalog, positive (negation-free) programs are monotonic; stratified negation marks the exact points where coordination barriers are needed.
- CALM connects CAP, CRDTs, and incremental dataflow: join-semilattice CRDTs achieve strong eventual consistency precisely because state merges are monotonic.

## Resources

- [Hellerstein, “The Declarative Imperative: Experiences and Conjectures in Distributed Logic” (SIGMOD Record 2010)](https://doi.org/10.1145/1860702.1860704)
- [Ameloot, Neven & Van den Bussche, “Relational Transducers for Declarative Networking” (PODS 2011 / JACM 2013)](https://doi.org/10.1145/2450142.2450151)
- [Hellerstein & Alvaro, “Keeping CALM: When Distributed Consistency Is Easy” (CACM 2020)](https://doi.org/10.1145/3369736)
