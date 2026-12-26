---
name: game-asset-license-audit
description: Audit provenance and licenses of game assets, dependencies, fonts, audio, shaders and generated content before integration or distribution.
---

# Inventory and verify rights

- Record each resource path, author/source URL, exact version/hash, license text and attribution/redistribution/modification obligations. Confirm license at source; a download button, attribution label or public repository alone is not permission.
- Separate asset licenses from engine/addon/code licenses. Check texture/mesh/animation/audio/font rights individually, including dependencies/examples and any tool/service terms. Preserve required license notices.
- Check original project rules and external service/data policy. Do not distribute protected or unknown-provenance content; quarantine unresolved resources and use original placeholder or licensed alternative.
- Review shipped package for unnecessary example content, editor addons, secrets, private source files and missing attribution. Record exclusions and open issues; release blocked for unresolved required rights.
- Refer uncertain legal decisions to maintainer/qualified review rather than declaring legal clearance.
