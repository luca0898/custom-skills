---
name: godot-character-vehicle-physics
description: Implement or review third-person movement, camera collision and vehicle/motorcycle control in a Godot 4 game; focus on stability, feel and verification.
---

# Separate controls, simulation and presentation

- Read target behavior and current body/physics setup. Define action inputs, movement states, acceleration/braking, grounding, slope/step behavior, collision layers, camera constraints and mount/dismount transitions. Choose CharacterBody/RigidBody/vehicle approach based on measured proof and version support, not assumed realism.
- Do physics interactions on fixed physics ticks. Apply delta consistently, avoid mixing direct transform writes with dynamic bodies, verify expected units and interpolation. Use visual-only lean/animation unless the collision contract requires it.
- Camera: independent yaw/pitch, target following, collision/occlusion and smoothing; avoid near-wall clipping, jitter, abrupt resets, and motion effects without accessibility control.
- Vehicle transitions must leave exactly one controlled entity, safe spawn/exit space, collision ownership and recoverable failure. Check steep surfaces, obstacles, suspension, variable FPS and pause/resume.
- Tune with a reproducible route and fixed input sequence; check control feel manually with physical controller. Do not claim simulation fidelity or frame-rate independence without evidence.
- Keep prototype geometry and simple collisions until core movement passes.
