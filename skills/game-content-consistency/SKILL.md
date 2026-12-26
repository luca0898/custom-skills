---
name: game-content-consistency
description: Review or design original game missions, narrative progression, world states and player-facing rules against existing design and acceptance criteria.
---

# Preserve story and gameplay contracts

- Read the relevant GDD, lore/character, narrative and world contracts; distinguish decisions from proposals. Identify intended player objective, entry/exit state, prerequisites, optional approaches, success/failure, recovery and downstream effects.
- Model mission state transitions explicitly, with stable IDs and idempotent rewards/consequences. Check impossible paths, conflicting flags, sequence breaks, replay, abandonment and save/reload. Avoid forced grind or new mechanics outside scope.
- Keep dialogue and content data separate from runtime state. Verify names, continuity, unlock order, and world effects. Preserve original creative identity; never clone a protected game's characters, maps, dialogue, levels or assets.
- Check controller/accessibility cues, understandable objective feedback and alternative paths where specified. Record authoring cost, asset needs and scope.
- Validate with state-transition tests plus actual playtest. Do not invent player feedback, duration or balance metrics; label estimates.
