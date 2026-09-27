# State-machine replication

## Basic idea

State-machine replication makes replicas execute the same deterministic commands in the same agreed order. Consensus supplies the replicated log; deterministic execution turns agreement on order into agreement on state and outputs.

## Key facts

- Safety requires non-faulty replicas to agree on the ordered command prefix and apply commands deterministically.
- Linearizable services additionally place real-time constraints on when operations enter that order.
- Leader-based protocols batch client commands into log entries and replicate them to a quorum before commitment.
- At-most-once client semantics require request identifiers, duplicate suppression, and cached results across retries.
- Snapshots compact old log prefixes; installation must preserve the state and metadata needed to continue safely.
- Reconfiguration must ensure quorum or state continuity across configurations.

## Resources

[https://en.wikipedia.org/wiki/State_machine_replication](https://en.wikipedia.org/wiki/State_machine_replication)
