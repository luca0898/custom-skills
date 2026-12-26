---
name: game-save-system
description: Design and review offline game persistence, save schemas, checkpoints, idempotent effects and recovery from interrupted or corrupt writes.
---

# Save explicit domain state

- Inventory stable semantic IDs, state owner, version, defaults and migrations; serialize values not live nodes, callbacks, transient IDs or caches. Separate immutable content from mutable state. Validate types, bounds, references and version before adapting a save.
- Use a staged write to the platform-supported user data location, validate, then replace with a recoverable last-known-good strategy. Confirm actual filesystem rename/flush guarantees; do not promise crash atomicity without testing. Avoid secrets and excessive write cadence.
- Define transactional boundary for mission completion/rewards/reputation/checkpoint so retries never duplicate or lose effects. Use durable event IDs or explicit applied state and monotonic versioning when needed.
- Define behavior for unsupported version, truncated file, missing resource, write failure/storage full, interruption and backup recovery. Do not silently wipe data. No gameplay progression while suspended/closed unless explicitly designed and spec'd.
- Test new game, checkpoint roundtrip, repeated load/retry, killed process during stages, damaged save, migration and recovery on target OS. Use disposable fixtures; never overwrite real user saves in tests.
- Report evidence and remaining limitations.
