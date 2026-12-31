# Gossip and epidemic dissemination

## Basic idea

Epidemic (gossip) protocols disseminate updates or membership state by having each node periodically exchange information with uniformly chosen random peers. Like biological epidemics, they trade deterministic guarantees for logarithmic convergence time, bounded per-node load, and strong resilience to node crashes and message loss.

## Key formulas

- Push gossip: infected nodes send updates to random peers; spreads exponentially at first, but requires $\Theta(\log n)$ extra rounds to infect the final few nodes.
- Pull gossip: uninfected nodes query random peers; once a constant fraction is infected, the uninfected fraction $u_t$ shrinks quadratically ($u_{t+1} \approx u_t^2$), finishing in $O(\log\log n)$ rounds.
- Push–pull combines both phases to infect all $n$ nodes in $O(\log n)$ rounds using $O(n\log\log n)$ total messages (Karp et al.).
- Anti-entropy periodically reconciles full state (e.g., via Merkle trees) for eventual consistency; rumor mongering propagates fresh updates until peers already know them, after which a rumor stops spreading.
- SWIM separates failure detection from membership dissemination: constant per-node probing via direct plus $k$-indirect pings, a suspicion mechanism to curb false positives, and piggybacked membership updates converging in $O(\log n)$ protocol periods.

## Resources

- [Demers et al., “Epidemic Algorithms for Replicated Database Maintenance” (PODC 1987)](https://doi.org/10.1145/41840.41841)
- [Birman et al., “Bimodal Multicast” (ACM TOCS 1999)](https://doi.org/10.1145/312203.312207)
- [Karp, Schindelhauer, Shenker & Vöcking, “Randomized Rumor Spreading” (FOCS 2000)](https://doi.org/10.1109/SFCS.2000.892324)
- [Das, Gupta & Motivala, “SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol” (DSN 2002)](https://doi.org/10.1109/DSN.2002.1028914)
- [Eugster, Guerraoui, Kermarrec & Massoulié, “Epidemic Information Dissemination in Distributed Systems” (IEEE Computer 2004)](https://doi.org/10.1109/MC.2004.1297243)
