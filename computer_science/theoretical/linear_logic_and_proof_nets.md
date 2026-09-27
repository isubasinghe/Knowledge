# Linear logic and proof nets

## Basic idea

Linear logic treats assumptions as resources that must be used according to explicit structural rules. Proof nets replace much of the bureaucratic rule ordering of sequent proofs with a graph representing their essential dependency structure.

## Key facts

- Multiplicatives include tensor $A\otimes B$ and par $A\mathbin{\bindnasrepma}B$; additives include with $A\mathbin{\&}B$ and plus $A\oplus B$.
- Linear implication is $A\multimap B\equiv A^\perp\mathbin{\bindnasrepma}B$.
- Exponentials $!A$ and $?A$ control where contraction and weakening become available.
- Linear negation is involutive: $(A^\perp)^\perp=A$.
- A proof structure must satisfy a correctness criterion, such as the Danos–Regnier switching condition, to be a proof net.
- Cut elimination becomes local graph rewriting and exposes independent reductions directly.

## Resources

- [Linear logic](https://en.wikipedia.org/wiki/Linear_logic)
- [Proof net](https://en.wikipedia.org/wiki/Proof_net)
