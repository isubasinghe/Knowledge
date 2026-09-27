# Kripke semantics

## Basic idea

Kripke semantics interprets truth relative to worlds ordered by accessibility or information growth. It gives relational semantics to modal and intuitionistic logics and makes their differing notions of necessity, possibility, and constructive truth explicit.

## Key formulas

- A Kripke frame is $(W,R)$; a model adds a valuation of propositions at worlds.
- Modal necessity: $w\Vdash\Box A$ iff every $v$ with $wRv$ satisfies $A$.
- Modal possibility: $w\Vdash\Diamond A$ iff some accessible $v$ satisfies $A$.
- For intuitionistic logic, worlds are ordered by information growth and forcing is persistent: $w\le v$ and $w\Vdash A$ imply $v\Vdash A$.
- Intuitionistic implication: $w\Vdash A\to B$ iff every $v\ge w$ that forces $A$ also forces $B$.
- Frame conditions such as reflexivity, transitivity, and symmetry correspond to characteristic modal axioms.

## Resources

[https://en.wikipedia.org/wiki/Kripke_semantics](https://en.wikipedia.org/wiki/Kripke_semantics)
