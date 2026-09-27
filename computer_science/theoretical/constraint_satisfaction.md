# Constraint satisfaction

## Basic idea

A constraint-satisfaction problem describes variables, their domains, and relations that valid assignments must satisfy. Solvers combine search with propagation: constraints remove impossible values early, while branching explores the remaining alternatives.

## Key formulas

- CSP: $(X,D,C)$ with variables $X$, domains $D_x$, and constraints $C$.
- A solution assigns every $x\in X$ a value in $D_x$ satisfying every constraint.
- Arc consistency for binary constraint $C_{xy}$ requires every $a\in D_x$ to have supporting $b\in D_y$.
- Backtracking search chooses a variable, assigns a value, propagates, and backtracks on contradiction.
- Useful heuristics include minimum remaining values, degree, and least-constraining value.
- SAT, SMT, integer programming, and finite-domain CP provide different constraint languages and propagation engines.

## Resources

[https://en.wikipedia.org/wiki/Constraint\_satisfaction\_problem](https://en.wikipedia.org/wiki/Constraint_satisfaction_problem)
