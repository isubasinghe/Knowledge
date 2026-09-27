# Automated planning

## Basic idea

Automated planning searches for a sequence or policy of actions that transforms an initial state into one satisfying a goal. Symbolic action descriptions expose structure that planners exploit through heuristics, regression, partial orders, SAT encodings, or width-based exploration.

## Key formulas

- Classical planning problem: $\Pi=(F,A,I,G)$ with facts, actions, initial state, and goal.
- STRIPS action: preconditions $pre(a)$, add effects $add(a)$, and delete effects $del(a)$.
- Applicability: $pre(a)\subseteq s$.
- Transition: $\gamma(s,a)=(s\setminus del(a))\cup add(a)$.
- Delete relaxation removes negative effects and yields heuristics such as $h_{max}$, $h_{add}$, and relaxed-plan estimates.
- Width-based search prioritizes novelty—the size of the smallest previously unseen tuple of facts made true by a state.

## Resources

[https://en.wikipedia.org/wiki/Automated\_planning\_and\_scheduling](https://en.wikipedia.org/wiki/Automated_planning_and_scheduling)
