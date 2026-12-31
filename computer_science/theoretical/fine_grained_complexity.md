# Fine-grained complexity (ETH and SETH)

## Basic idea

Classical $\mathrm{NP}$-completeness only distinguishes polynomial from super-polynomial time, leaving polynomial exponents unexplained. Fine-grained complexity uses tighter reductions from plausible hypotheses on $k$-SAT, 3SUM, and APSP to prove conditional lower bounds such as $\Omega(n^{2-\varepsilon})$ for fundamental problems in $\mathrm{P}$.

## Key formulas

- **Exponential Time Hypothesis (ETH)** (Impagliazzo–Paturi): 3-SAT cannot be solved in $2^{o(n)}$ time (there exists $s_3 > 0$ such that 3-SAT requires $\Omega(2^{s_3 n})$ time).
- **Sparsification Lemma**: any $k$-CNF formula can be expressed as a subexponential disjunction of sparse $k$-CNFs with $O(n)$ clauses, so ETH implies $2^{\Omega(m)}$ lower bounds in clause count $m$ as well as variable count $n$.
- **Strong ETH (SETH)**: $\lim_{k\to\infty} s_k = 1$, i.e., for every $\varepsilon > 0$ there exists $k$ such that $k$-SAT cannot be solved in $O(2^{(1-\varepsilon)n})$ time.
- **Orthogonal Vectors (OV) hypothesis** (implied by SETH): deciding whether two sets of $n$ binary vectors in $\{0,1\}^d$ ($d=\omega(\log n)$) contain an orthogonal pair requires $n^{2-o(1)}$ time.
- SETH / OV reductions rule out $O(n^{2-\varepsilon})$ algorithms for Edit Distance, Longest Common Subsequence (LCS), Fréchet distance, and graph Diameter (Backurs–Indyk, Roditty–Vassilevska Williams).
- Two other core fine-grained hypotheses govern polynomial problems: **3SUM** (no $O(n^{2-\varepsilon})$ algorithm for $a+b+c=0$) and **APSP** (no $O(n^{3-\varepsilon})$ all-pairs shortest paths).

## Resources

- [Impagliazzo & Paturi, “On the Complexity of k-SAT” (JCSS 2001)](https://doi.org/10.1006/jcss.2000.1727)
- [Backurs & Indyk, “Edit Distance Cannot Be Computed in Strongly Subquadratic Time (unless SETH is false)” (STOC 2015)](https://doi.org/10.1145/2746539.2746612)
- [Vassilevska Williams, “On Some Fine-Grained Questions in Algorithms and Complexity” (ICM 2018)](https://people.csail.mit.edu/virgi/eccentri.pdf)
