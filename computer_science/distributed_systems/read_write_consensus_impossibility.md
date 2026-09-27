# Wait-free read/write consensus impossibility

## Basic idea

Atomic read/write registers cannot solve deterministic wait-free consensus for two or more asynchronous processes. Some execution always leaves a process unable to distinguish schedules that require different decisions.

## Key facts

- Wait freedom requires every correct process to finish in finitely many of its own steps regardless of delays or failures of others.
- A bivalent configuration admits executions deciding either value; a univalent configuration permits only one decision value.
- Any correct protocol must cross from bivalent to univalent at a critical step.
- Commutativity or indistinguishability of the two candidate read/write steps contradicts the claim that either step alone fixes opposite decisions.
- Atomic read/write registers therefore have consensus number one.
- Stronger primitives such as compare-and-swap can distinguish races that registers cannot.

## Resources

[https://en.wikipedia.org/wiki/Consensus_number](https://en.wikipedia.org/wiki/Consensus_number)
