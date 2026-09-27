# Failure detectors

## Basic idea

In an asynchronous system, delay is indistinguishable from failure. An unreliable failure detector exposes suspicions with explicit completeness and accuracy guarantees, making the synchrony assumptions behind consensus algorithms precise.

## Key facts

- Completeness asks whether crashed processes are eventually suspected.
- Accuracy asks whether correct processes escape suspicion, always or eventually.
- The Chandra–Toueg hierarchy combines strong or weak completeness with strong, weak, eventual-strong, or eventual-weak accuracy.
- $\Omega$, the eventual leader detector, eventually makes every correct process trust the same correct process.
- $\Omega$ is the weakest failure detector sufficient for consensus in the standard crash-failure model.

## Resources

[https://en.wikipedia.org/wiki/Failure_detector](https://en.wikipedia.org/wiki/Failure_detector)
