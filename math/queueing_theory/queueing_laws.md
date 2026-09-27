# Queueing laws and Burke's theorem

## Basic idea

Operational queueing laws follow from conservation over long observation intervals. Burke's theorem is a stronger distributional result: a stable stationary $M/M/1$ queue emits the same kind of Poisson process that enters it.

## Key formulas

- Utilization law: $U=XS$, since busy time equals completed jobs times average service time.
- Forced-flow law: $X_i=V_iX$, where $V_i$ is the average visits to resource $i$ per system completion.
- Service demand: $D_i=V_iS_i$, so $U_i=XD_i$.
- Burke's theorem: for an $M/M/1$ queue with Poisson rate $\lambda<\mu$, the stationary departure process is Poisson with rate $\lambda$.
- In that setting, the queue length at time $t$ is independent of departures before $t$.
- The stationary number in system is geometric: $P(N=n)=(1-\rho)\rho^n$ with $\rho=\lambda/\mu$.

## Resources

[https://en.wikipedia.org/wiki/Burke%27s_theorem](https://en.wikipedia.org/wiki/Burke%27s_theorem)
