# Linear-programming duality and primal–dual algorithms

## Basic idea

Linear-programming duality pairs an optimization problem with a system of lower or upper bounds on its optimum. Primal–dual algorithms construct feasible or approximately feasible solutions on both sides and use complementary slackness to guide progress.

## Key formulas

- For primal $\min c^Tx$ subject to $Ax\ge b$, $x\ge0$, the dual is $\max b^Ty$ subject to $A^Ty\le c$, $y\ge0$.
- Weak duality: $b^Ty\le c^Tx$ for every primal-feasible $x$ and dual-feasible $y$.
- Strong duality: when finite optima exist under standard LP conditions, $b^Ty^*=c^Tx^*$.
- Complementary slackness: $x_j(c_j-(A^Ty)_j)=0$ and $y_i((Ax)_i-b_i)=0$ at optimality.
- A primal–dual approximation algorithm may relax feasibility or slackness while bounding the ratio between primal cost and dual certificate.
- Many matching, flow, covering, and network-design algorithms have a primal–dual interpretation.

## Resources

[https://en.wikipedia.org/wiki/Dual_linear_program](https://en.wikipedia.org/wiki/Dual_linear_program)
