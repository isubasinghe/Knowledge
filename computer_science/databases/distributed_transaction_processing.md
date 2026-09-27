# Distributed transaction processing

## Basic idea

Distributed transactions coordinate concurrency and durability across multiple failure domains. Atomic-commit protocols decide whether every participant commits, while concurrency-control protocols determine a globally valid execution order.

## Key facts

- Two-phase commit first collects prepared votes, then broadcasts commit or abort; prepared participants may block if the coordinator becomes unavailable.
- Three-phase commit adds a pre-commit phase to avoid blocking under stronger timing and failure assumptions, but it is not safe under arbitrary partitions.
- Write-ahead logs make prepared and decided states recoverable after crashes.
- Distributed deadlock detection may construct a global wait-for graph or propagate probes; victim selection breaks cycles.
- Timestamp ordering rejects operations that violate a transaction's serialization timestamp.
- Deterministic systems establish a global transaction order before execution, reducing runtime coordination at the cost of ordering and workload constraints.
- Atomic commit and consensus solve different problems: commit validity depends on participant votes, while consensus chooses among proposals.

## Resources

[https://en.wikipedia.org/wiki/Two-phase_commit_protocol](https://en.wikipedia.org/wiki/Two-phase_commit_protocol)
