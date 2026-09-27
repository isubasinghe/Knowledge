# First-order logic and Skolemization

## Basic idea

Skolemization removes existential quantifiers by replacing their witnesses with fresh constants or functions of the universally quantified variables in scope. It preserves satisfiability rather than logical equivalence and is a standard preprocessing step for resolution.

## Key facts

- After moving to prenex form, $\forall x.\exists y.\,P(x,y)$ becomes $\forall x.\,P(x,f(x))$ for a fresh Skolem function $f$.
- An existential with no surrounding universal variables becomes a fresh Skolem constant.
- The Skolemized formula is equisatisfiable with the original, but generally not equivalent in the original signature.
- Universal quantifiers may then be treated implicitly before conversion to clause form.
- Resolution refutation combines unification with complementary clauses and is complete for first-order unsatisfiability.
- Herbrand's theorem connects first-order validity to finite propositional instances over the Herbrand universe.

## Resources

[https://en.wikipedia.org/wiki/Skolem_normal_form](https://en.wikipedia.org/wiki/Skolem_normal_form)
