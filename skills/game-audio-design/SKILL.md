---
name: game-audio-design
description: Design and validate game sound effects, spatial audio, voice prioritization, bus mixing and device routing under mobile performance constraints.
---

# Audio as a gameplay system

- Read audio requirements and identify semantic sound events, buses, priorities, spatial range/attenuation, voice limits, mix hierarchy and accessibility alternatives. Separate musical/ambient layers and effect instances.
- Prefer original or licensed sources with provenance; never ship unlicensed recordings or copy game sound designs/assets. Account for formats, sample rates, looping seams, resident versus streamed assets and decoder cost.
- Budget audibility before adding voices; consolidate noncritical ambience, avoid duplicate events, use controlled prewarm/pooling only where measured. Test clipping, masking, latency and spatial cues.
- Preserve important information on quality reduction and provide UI feedback if audio is absent where required. Handle pause, audio focus loss, device disconnect/reconnect and Bluetooth routing without extra gameplay progression.
- Measure real renderer/device audio where applicable with controlled volume and physical headphones; headless cannot prove sound or routing. Record voice count, underruns if observable, and untested cases.
