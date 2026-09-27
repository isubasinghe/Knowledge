# Query processing and cost-based optimization

## Basic idea

A query optimizer transforms a declarative expression into a physical plan. It enumerates equivalent join orders and implementations, estimates their cardinalities and costs, and chooses a plan under an approximate machine model.

## Key facts

- Join implementations include nested-loop, index nested-loop, sort-merge, and hash join.
- Join order is usually the dominant combinatorial choice; dynamic programming can optimize subsets but grows exponentially.
- Selectivity and cardinality estimates use statistics such as histograms, distinct counts, samples, and correlations.
- Cost models combine estimated I/O, CPU, memory, communication, and sometimes latency or parallelism.
- Interesting orders preserve sort properties that may benefit later operators.
- Pipelining avoids materialization; blocking operators such as sort and build-side hashing require complete or substantial input.
- Estimation errors compound across joins and can make a nominally optimal plan catastrophically poor.

## Resources

[https://en.wikipedia.org/wiki/Query_optimization](https://en.wikipedia.org/wiki/Query_optimization)
