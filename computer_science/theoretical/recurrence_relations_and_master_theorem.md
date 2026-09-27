# Recurrence relations and the master theorem

## Basic idea

Divide-and-conquer algorithms often have runtimes of the form $T(n)=aT(n/b)+f(n)$. The master theorem compares the work outside recursive calls with the critical growth rate $n^{\log_b a}$.

## Key formulas

- If $f(n)=O(n^{\log_b a-\epsilon})$, then $T(n)=\Theta(n^{\log_b a})$.
- If $f(n)=\Theta(n^{\log_b a}\log^k n)$, then $T(n)=\Theta(n^{\log_b a}\log^{k+1}n)$.
- If $f(n)=\Omega(n^{\log_b a+\epsilon})$ and the regularity condition holds, then $T(n)=\Theta(f(n))$.
- A recursion tree or Akra–Bazzi handles recurrences outside the theorem's hypotheses.

## Resources

[https://en.wikipedia.org/wiki/Master_theorem_(analysis_of_algorithms)](https://en.wikipedia.org/wiki/Master_theorem_(analysis_of_algorithms))
