# Turing machines

## Basic idea

A Turing machine is an abstract computer with finite control, an unbounded tape, and a read/write head. It gives a precise model of algorithms and separates problems that can be computed from those that cannot.

## Key formulas

- A deterministic machine can be written $M=(Q,\Sigma,\Gamma,\delta,q_0,q_{\mathrm{accept}},q_{\mathrm{reject}})$.
- Transition function: $\delta:(Q\setminus\{q_{\mathrm{accept}},q_{\mathrm{reject}}\})\times\Gamma\to Q\times\Gamma\times\{L,R\}$.
- Recognised language: $L(M)=\{x\in\Sigma^*:M\text{ accepts }x\}$.
- A language is decidable when some machine halts on every input and accepts exactly its members.
- Church–Turing thesis: every effectively calculable function is Turing-computable.

## Resources

[https://en.wikipedia.org/wiki/Turing\_machine](https://en.wikipedia.org/wiki/Turing_machine)
