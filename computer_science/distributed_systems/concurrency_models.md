# Concurrency models

## Basic idea

Concurrency models choose what computations may share and how they communicate. Kahn networks use deterministic blocking streams, CSP uses synchronous events between named processes, and actors exchange asynchronous messages between isolated agents.

## Key facts

- Kahn process networks consist of deterministic sequential processes connected by unbounded FIFO channels; reads block and writes do not.
- Their denotational semantics uses continuous functions over prefix-ordered streams, giving deterministic least fixed points.
- CSP describes processes algebraically using events, sequencing, choice, parallel composition, and refinement.
- Actors have private state, receive one message at a time, and may send messages, create actors, or change their next behavior.
- The models make different choices about channel identity, buffering, nondeterminism, and backpressure.

## Resources

- [Kahn process networks](https://en.wikipedia.org/wiki/Kahn_process_networks)
- [Communicating sequential processes](https://en.wikipedia.org/wiki/Communicating_sequential_processes)
- [Actor model](https://en.wikipedia.org/wiki/Actor_model)
