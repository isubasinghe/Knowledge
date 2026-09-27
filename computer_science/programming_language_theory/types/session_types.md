# Session types

## Basic idea

Session types describe communication protocols as types. They track the sequence and direction of messages on a channel so that well-typed participants agree on what to send, receive, choose, and repeat.

## Key formulas

- Core constructors include send $!A.S$, receive $?A.S$, internal choice $\oplus\{l_i:S_i\}$, external choice $\&\{l_i:S_i\}$, and termination $end$.
- Duality swaps send with receive and internal with external choice: $dual(!A.S)=?A.dual(S)$.
- Linear channel usage prevents aliasing a protocol endpoint in ways that violate its state transition.
- Recursive session types describe repeated protocols, such as $\mu t.!A.?B.t$.
- Binary session fidelity ensures dual endpoints follow compatible actions; multiparty global types project a protocol to local roles.
- Progress and deadlock-freedom require stronger conditions than local communication safety alone.

## Resources

[https://en.wikipedia.org/wiki/Session_type](https://en.wikipedia.org/wiki/Session_type)
