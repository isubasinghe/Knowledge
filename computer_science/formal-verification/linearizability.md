# Linearizability

## Basic idea

Linearizability is a local correctness condition for concurrent objects. Every completed operation must appear to take effect at one instant between its invocation and response, producing a legal sequential history that respects real-time order.

## Key facts

- A concurrent history is linearizable when it can be completed and reordered into a legal sequential history while preserving per-thread and real-time precedence.
- The apparent instant is the operation's linearization point; helping may place it in another thread's code.
- Linearizability is compositional: a system is linearizable iff each object is linearizable.
- It is a safety property, not a progress guarantee; a linearizable implementation may still block forever.
- Sequential consistency preserves program order but need not preserve real-time order between non-overlapping calls.

## Resources

[https://en.wikipedia.org/wiki/Linearizability](https://en.wikipedia.org/wiki/Linearizability)
