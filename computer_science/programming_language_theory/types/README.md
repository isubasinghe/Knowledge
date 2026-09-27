# types

## Basic idea

Static disciplines that classify program values and rule out classes of errors before execution. Type systems range from simple (Hindley-Milner) to dependent (Coq, Lean) — more expressive types catch more errors but cost more to check.

## Key formulas

- Typing judgement: $\Gamma \vdash e : \tau$
- Bidirectional judgements: $\Gamma \vdash e \Rightarrow \tau$ (synthesise) and $\Gamma \vdash e \Leftarrow \tau$ (check)
- Function type: $\tau_1 \to \tau_2$
- Universal type: $\forall \alpha.\ \tau$
- Dependent function: $\Pi(x:A).\,B(x)$
- Higher-rank types allow $\forall$ inside function arguments.
- System F makes impredicative universal introduction and elimination explicit.
- GADT pattern matching refines local types using constructor-specific equalities.
- Session types make communication protocols and endpoint duality part of the type discipline.
- Type-system implementation combines kinds, unification, elaboration, subtyping, rows, recursive types, and normalization.
- Curry-Howard: types ≅ propositions; programs ≅ proofs.
