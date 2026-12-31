# Online algorithms and competitive analysis

## Basic idea

An online algorithm must make irrevocable decisions as input arrives piece by piece, without knowing the future. Competitive analysis evaluates an online algorithm by comparing its worst-case cost against an omniscient offline optimal algorithm ($\mathrm{OPT}$), while regret minimization compares against the best fixed action in hindsight.

## Key formulas

- An online algorithm $\mathrm{ALG}$ is $c$-competitive if for every request sequence $\sigma$, $\mathrm{ALG}(\sigma) \le c\cdot\mathrm{OPT}(\sigma) + \alpha$ (or in expectation against an oblivious adversary when randomized).
- Ski-rental problem (buy cost $B$, rent cost $1$/day): deterministic break-even buying at day $B$ is $2$-competitive (optimal); randomizing the buy day improves the ratio to $\frac{e}{e-1} \approx 1.582$.
- Paging / caching (Sleator–Tarjan): no deterministic online policy for a cache of size $k$ beats $k$-competitiveness; LRU and FIFO are both $k$-competitive.
- Resource augmentation: comparing LRU with cache size $k$ against $\mathrm{OPT}$ with cache size $h \le k$ gives competitive ratio $\frac{k}{k-h+1}$ (so $2\times$ cache makes LRU $2$-competitive).
- Randomized paging (Fiat et al. marking algorithm): achieves $O(\ln k)$ competitiveness against an oblivious adversary, matching the $\Omega(H_k)$ lower bound.
- Multiplicative Weights Update (MWU): maintaining weights $w_i^{(t+1)} = w_i^{(t)}(1-\eta\ell_i^{(t)})$ over $n$ experts gives average regret $O\!\left(\sqrt{\frac{\ln n}{T}}\right)$, unifying zero-sum minimax play, boosting, and online LP solving.

## Resources

- [Sleator & Tarjan, “Amortized Efficiency of List Update and Paging Rules” (CACM 1985)](https://doi.org/10.1145/2786.2793)
- [Arora, Hazan & Kale, “The Multiplicative Weights Update Method: a Meta-Algorithm and Applications” (Theory of Computing 2012)](https://doi.org/10.4086/toc.2012.v008a006)
- [Competitive analysis](https://en.wikipedia.org/wiki/Competitive_analysis_(online_algorithm))
