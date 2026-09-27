# Chandy–Lamport snapshot

## Basic idea

The Chandy–Lamport algorithm records a consistent global state without stopping a distributed computation. Marker messages divide pre-snapshot from post-snapshot traffic on FIFO channels so processes can record both local state and messages in transit.

## Key facts

- The model assumes reliable FIFO channels, no shared memory, and processes that do not fail during the snapshot.
- The initiator records its local state and sends a marker on every outgoing channel before sending later application messages.
- On its first marker, a process records local state, treats that incoming channel as empty, and forwards markers.
- For another incoming channel, messages received after recording local state and before its marker form that channel's recorded state.
- The result is a consistent cut: if it contains a receive event, it also contains the corresponding send event.
- The snapshot need not correspond to a global state that existed simultaneously in physical time.

## Resources

[https://en.wikipedia.org/wiki/Chandy%E2%80%93Lamport_algorithm](https://en.wikipedia.org/wiki/Chandy%E2%80%93Lamport_algorithm)
