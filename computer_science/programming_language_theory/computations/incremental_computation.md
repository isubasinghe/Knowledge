# Incremental computation

## Basic idea

Incremental computation updates the output of a program after small input changes in time proportional to the affected work rather than recomputing from scratch. One lineage builds dynamic dependence graphs and propagates changes through memoized computations (from Pugh–Teitelbaum and Acar's Self-Adjusting Computation to Adapton's demand-driven graphs); an algebraic lineage represents collections as $\mathbb{Z}$-multisets and lifts operators to act on deltas over partially ordered time (Differential Dataflow, DBSP).

## Key formulas

- Bounded incremental computation (Ramalingam–Reps) measures update cost as a function of $\|\delta\|$, the size of the changed input/output region rather than total input size $n$.
- Self-Adjusting Computation (Acar) records an execution trace in a dynamic dependence graph (DDG) and runs eager *change propagation* over affected reads, reusing unchanged subcomputations via memoization.
- Adapton (Hammer et al.) replaces eager propagation with a *demand-driven* (lazy) demanded computation graph (DCG): input mutations mark transitive dependents *dirty*, and outputs *clean* only the subgraph actually demanded.
- Nominal Adapton names allocations structurally so memoized subcomputations survive insertions and deletions without cascading misses.
- Differential Dataflow models a time-varying collection as a map to an abelian group ($\mathbb{Z}$-set) indexed by partially ordered timestamps $t$, reconstructing state by $A_t=\sum_{s\le t}\delta A_s$ and inverting via Möbius inversion.
- For any linear operator $L$, incrementalization is exact: $\Delta(L(A))=L(\Delta A)$; bilinear joins satisfy $\Delta(A\bowtie B)=(\Delta A\bowtie B)+(A\bowtie\Delta B)+(\Delta A\bowtie\Delta B)$.

## Resources

- [Pugh & Teitelbaum, “Incremental Computation via Function Caching” (POPL 1989)](https://doi.org/10.1145/75277.75305)
- [Ramalingam & Reps, “A Categorized Bibliography on Incremental Computation” (POPL 1993)](https://doi.org/10.1145/158511.158710)
- [Acar, Blelloch & Harper, “Adaptive Functional Programming” (POPL 2002 / TOPLAS 2006)](https://doi.org/10.1145/1186632.1186634)
- [Hammer et al., “Adapton: Composable, Demand-Driven Incremental Computation” (PLDI 2014)](https://doi.org/10.1145/2594291.2594324)
- [Hammer et al., “Incremental Computation with Names” (OOPSLA 2015)](https://doi.org/10.1145/2814270.2814305)
- [McSherry et al., “Differential Dataflow” (CIDR 2013)](https://www.cidrdb.org/cidr2013/Papers/CIDR13_Paper111.pdf)
- [Budiu et al., “DBSP: Automatic Incremental View Maintenance for Rich Query Languages” (VLDB 2023)](https://doi.org/10.14778/3587136.3587137)
