# Byzantine quorums

## Basic idea

Byzantine quorum systems preserve agreement even when faulty replicas lie or equivocate. Quorum intersection must contain enough correct replicas to carry evidence between decisions.

## Key formulas

- Classical Byzantine consensus requires $n\ge3f+1$ replicas to tolerate $f$ Byzantine faults under authenticated point-to-point communication.
- A quorum of $2f+1$ among $3f+1$ replicas intersects another such quorum in at least $f+1$ replicas.
- Since at most $f$ replicas are faulty, that intersection contains at least one correct replica.
- Digital signatures change which equivocation attacks are possible but do not remove the need to state timing and network assumptions.

## Resources

[https://en.wikipedia.org/wiki/Byzantine_fault](https://en.wikipedia.org/wiki/Byzantine_fault)
