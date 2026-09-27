# MVCC and optimistic concurrency control

## Basic idea

Multiversion concurrency control lets readers select a consistent visible version instead of blocking writers. Optimistic concurrency control executes without holding long-lived locks and validates that the transaction's assumptions remain valid before commit.

## Key facts

- MVCC versions carry creation and deletion transaction identifiers or timestamps; visibility rules choose the version belonging to a transaction's snapshot.
- Old versions cannot be reclaimed until no active snapshot may observe them.
- Snapshot isolation commonly aborts concurrent write-write conflicts but permits write skew across disjoint writes.
- OCC separates read, validation, and write phases; validation checks that conflicting committed transactions do not invalidate the candidate serialization order.
- Timestamp ordering and certification schemes are related approaches with different choices about when conflicts are detected.
- Serializable snapshot isolation detects structures that could form serialization cycles while retaining much of MVCC's non-blocking read behavior.

## Resources

- [Multiversion concurrency control](https://en.wikipedia.org/wiki/Multiversion_concurrency_control)
- [Optimistic concurrency control](https://en.wikipedia.org/wiki/Optimistic_concurrency_control)
