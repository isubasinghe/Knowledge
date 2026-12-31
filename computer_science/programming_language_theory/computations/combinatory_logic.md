# Combinatory logic (SKI calculus)

## Basic idea

Combinatory logic eliminates bound variables and substitution from the $\lambda$-calculus by expressing all functions as applications of a tiny fixed basis of combinators. Every closed $\lambda$-term compiles mechanically to combinators via bracket abstraction, yielding a variable-free, Turing-complete model of computation that also mirrors Hilbert-style proof systems under Curry–Howard.

## Key formulas

- Reduction rules: $I\,x \to x$, $K\,x\,y \to x$, and $S\,x\,y\,z \to x\,z\,(y\,z)$.
- Completeness of $\{S,K\}$: $I = S\,K\,K$, since $S\,K\,K\,x \to K\,x\,(K\,x) \to x$.
- Bracket abstraction $[x]\,e$ satisfies $([x]\,e)\,a \to^* e[a/x]$: $[x]\,x = I$, $[x]\,y = K\,y$ ($y\neq x$), and $[x]\,(e_1\,e_2) = S\,([x]\,e_1)\,([x]\,e_2)$.
- Combinatory completeness: every $\lambda$-term translates to an extensional equivalent in SKI; naive translation can blow up quadratically, motivating Turner's combinators ($B, C, S', B', C'$) and supercombinators.
- Church–Rosser theorem: weak reduction in SKI is confluent, so normal forms are unique when they exist.
- Curry–Howard correspondence: $K : A \to B \to A$ and $S : (A \to B \to C) \to (A \to B) \to A \to C$ are the axioms of Hilbert-style implicational intuitionistic logic, with application as modus ponens.
- Graph reduction evaluates combinator expressions as shared DAGs rather than trees, avoiding repeated evaluation of duplicated arguments.

## Resources

- [Combinatory logic](https://en.wikipedia.org/wiki/Combinatory_logic)
- [Turner, “A New Implementation Technique for Applicative Languages” (1979)](https://doi.org/10.1002/spe.4380090105)
- [Curry & Feys, *Combinatory Logic*](https://en.wikipedia.org/wiki/SKI_combinator_calculus)
