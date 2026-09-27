# SAT solving

## Basic idea

Modern SAT solvers search assignments to a CNF formula while learning from conflicts. CDCL extends DPLL with implication graphs, learned clauses, non-chronological backtracking, restarts, and branching heuristics.

## Key facts

- DPLL recursively branches after unit propagation and pure-literal elimination.
- Watched literals make Boolean constraint propagation efficient without rescanning every clause.
- A conflict graph records which decisions and propagations implied a contradiction.
- Conflict analysis commonly derives a first-UIP clause and backjumps to its assertion level.
- Clause learning is closely connected to resolution proofs; learned clauses prevent repeating the same conflicting partial assignment.
- Restarts change the search trajectory while retaining useful learned clauses.

## Resources

[https://en.wikipedia.org/wiki/Conflict-driven_clause_learning](https://en.wikipedia.org/wiki/Conflict-driven_clause_learning)
