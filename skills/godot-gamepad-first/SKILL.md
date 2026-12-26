---
name: godot-gamepad-first
description: Design and test controller-first Godot 4 input, focus navigation, analog dead zones, device connection changes and pause/resume behavior.
---

# Controller is an explicit contract

- Map semantic actions in InputMap; avoid device-specific buttons in gameplay code. Keep device assignment, UI navigation and gameplay states separate. Confirm version-supported joypad APIs and actual device mapping.
- Handle dead zones (radial for movement where appropriate), analog ranges and frame-independent movement; don't normalize away meaningful partial magnitude. Test both sticks, triggers, repeated press/hold/release, disconnected controller and reconnect with changed device ID.
- Every reachable menu, modal, error and pause state needs focus, visible selection, confirm/back and deterministic restoration; no touch/keyboard-only critical path when gamepad is mandatory.
- Clear transient inputs after focus loss, pause, device replacement and control mode change. Suppress accidental action on resume; don't advance gameplay before required input is restored.
- Verify actual physical Android controllers, simultaneous Bluetooth headphones where relevant, hotplug, background/foreground, controller contention and device-specific glyphs. Desktop virtual input is useful but not equivalent.
- Report tested mapping/platform and missing cases; do not add permissions or force system settings without approval.
