# Consensus and atomic broadcast

## Basic idea

Consensus chooses one value consistently, while atomic broadcast delivers a common totally ordered message stream. Under standard crash-failure assumptions, each abstraction can implement the other.

## Key facts

- Consensus requires agreement, validity, and termination.
- Atomic broadcast requires reliable delivery plus total order: correct processes deliver the same messages in the same order.
- Consensus from atomic broadcast: broadcast proposals and decide the first delivered proposal.
- Atomic broadcast from consensus: repeatedly use consensus instances to choose the next batch of undelivered messages.
- The equivalence transfers impossibility assumptions and failure-detector requirements between replicated logs and consensus.
- Practical reductions must also handle instance numbering, duplicate suppression, gaps, and reconfiguration.

## Resources

[https://en.wikipedia.org/wiki/Atomic_broadcast](https://en.wikipedia.org/wiki/Atomic_broadcast)
