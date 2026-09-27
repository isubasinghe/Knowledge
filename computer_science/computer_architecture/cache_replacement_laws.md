# Cache-replacement laws

## Basic idea

Cache-replacement behavior depends on whether allocations for a larger cache contain those of every smaller cache. Stack algorithms have this inclusion property and therefore cannot exhibit Belady's anomaly.

## Key facts

- The stack property requires $C_k(t)\subseteq C_{k+1}(t)$ for cache contents after the same reference prefix.
- LRU is a stack algorithm: increasing capacity cannot increase its miss count for a fixed reference string.
- FIFO lacks the inclusion property and may exhibit Belady's anomaly, where a larger cache faults more often.
- Reuse or stack distance is the number of distinct blocks referenced since the previous reference to the same block.
- For fully associative LRU, an access hits in a cache of size $k$ exactly when its reuse distance is less than $k$.
- Mattson's stack algorithm derives miss-ratio curves for all LRU capacities from one reference trace.

## Resources

[https://en.wikipedia.org/wiki/Stack_algorithm](https://en.wikipedia.org/wiki/Stack_algorithm)
