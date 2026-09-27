# Transactions

## Basic idea

A transaction groups reads and writes into one logical operation. Concurrency control determines which interleavings are allowed; recovery ensures committed work survives crashes and incomplete work does not become visible as committed state.

## Key facts

- ACID: atomicity, consistency, isolation, and durability.
- Conflict serializability holds exactly when the precedence graph is acyclic.
- Two-phase locking has a growing phase that acquires locks and a shrinking phase that releases them; it guarantees conflict serializability.
- Strict 2PL holds write locks until commit or abort, preventing dirty reads and cascading aborts; rigorous 2PL holds all locks.
- Optimistic concurrency control executes speculatively and validates before commit.
- MVCC retains multiple versions so readers and writers need not always block one another.
- Snapshot isolation prevents many anomalies but permits write skew; it is weaker than serializability.
- Under snapshot isolation, each transaction reads from a consistent snapshot and concurrent write-write conflicts usually force one writer to abort.
- Write skew occurs when transactions read overlapping state but update disjoint rows, jointly violating a predicate without a direct write-write conflict.
- WAL recovery commonly uses analysis, redo, and undo phases.

## Resources

[https://en.wikipedia.org/wiki/Database\_transaction](https://en.wikipedia.org/wiki/Database_transaction)
