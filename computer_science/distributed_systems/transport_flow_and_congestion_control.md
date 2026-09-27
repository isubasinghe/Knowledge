# Transport flow and congestion control

## Basic idea

Flow control protects a receiver from an overly fast sender; congestion control protects the network from excessive offered load. TCP limits outstanding data by the smaller of the receiver window and congestion window.

## Key formulas

- Effective send window: $W=\min(rwnd,cwnd)$.
- Bandwidth-delay product estimates data needed in flight to fill a path: $BDP=bandwidth\times RTT$.
- Slow start grows the congestion window approximately exponentially per RTT; congestion avoidance uses additive increase.
- Multiplicative decrease responds to inferred congestion, giving the AIMD control law.
- Loss-based algorithms infer congestion from drops; delay- and model-based algorithms use latency or estimated bottleneck bandwidth.
- ACK clocking, retransmission timeout estimation, fast retransmit, and selective acknowledgements shape recovery behavior.

## Resources

[https://en.wikipedia.org/wiki/TCP_congestion_control](https://en.wikipedia.org/wiki/TCP_congestion_control)
