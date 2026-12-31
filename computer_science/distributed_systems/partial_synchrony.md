# Partial synchrony

## Basic idea

The FLP theorem rules out deterministic consensus in pure asynchrony, while strict synchrony assumes unrealistically tight message bounds. Partial synchrony (Dwork, Lynch, and Stockmeyer) bridges the two: the network may behave asynchronously for an arbitrary prefix, but eventually stabilizes so messages arrive within a bound $\Delta$, allowing protocols to keep *safety* always and achieve *liveness* once the network stabilizes.

## Key formulas

- Two equivalent formulations (DLS): (1) a known bound $\Delta$ holds after an unknown Global Stabilization Time ($\mathrm{GST}$), or (2) a bound $\Delta$ always holds but its value is unknown to processes.
- Safety (agreement and validity) holds unconditionally—even before $\mathrm{GST}$ under arbitrary delays and partitions.
- Liveness (termination) is guaranteed after $\mathrm{GST}$ once a correct leader can communicate with a quorum within $\Delta$.
- Crash-fault consensus under partial synchrony requires $n \ge 2f+1$ processes; Byzantine consensus requires $n \ge 3f+1$.
- Practical consensus protocols (Paxos, Raft, Viewstamped Replication, PBFT, HotStuff) are built directly on the partial-synchrony model using views/terms and leader timeouts.

## Resources

- [Dwork, Lynch & Stockmeyer, “Consensus in the Presence of Partial Synchrony” (JACM 1988)](https://doi.org/10.1145/42282.42283)
- [Partial synchrony — Decentralized Thoughts](https://decentralizedthoughts.github.io/2019-06-01-2019-5-31-models/)
