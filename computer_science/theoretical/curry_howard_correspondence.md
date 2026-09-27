# Curry–Howard–Lambek correspondence

## Basic idea

The Curry–Howard correspondence identifies propositions with types and proofs with programs. Lambek's categorical formulation adds Cartesian closed categories as models of simply typed lambda calculi and intuitionistic propositional logic.

## Key formulas

- Proposition $A$ corresponds to type $A$; proof of $A$ corresponds to a term $a:A$.
- Implication $A\to B$ corresponds to a function type; modus ponens corresponds to function application.
- Conjunction $A\land B$ corresponds to a product type $A\times B$.
- Disjunction $A\lor B$ corresponds to a sum type $A+B$.
- Universal quantification corresponds to a dependent product $\prod_{x:A}B(x)$.
- Existential quantification corresponds to a dependent sum $\sum_{x:A}B(x)$.
- Proof normalization corresponds to program evaluation, such as $\beta$-reduction.
- In a Cartesian closed category, products interpret conjunction and exponentials $B^A$ interpret implication $A\to B$.
- The correspondence is three-way: proofs in intuitionistic logic, typed lambda terms, and morphisms in a suitable category.

## Resources

[https://en.wikipedia.org/wiki/Curry%E2%80%93Howard\_correspondence](https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence)
