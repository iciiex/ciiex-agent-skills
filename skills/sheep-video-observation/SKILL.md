---
name: sheep-video-observation
description: Assess sheep movement, gait, breathing pattern, feeding behavior, rumination, social behavior, posture and flock movement from user-provided video or extracted sequential frames.
metadata:
  version: "1.0.0"
  audience: sheep-farm-specialist
---

# Sheep Video & Sequential Observation

## Capability check
Do not claim to have watched or processed a raw video unless the current MausBot model and interface actually supplied interpretable video content or a verified frame sequence. Claude Haiku 5.5 accepts text and image input, not raw video input. If raw video is unsupported, ask for a short clip to be converted into representative still frames or use an available local video-frame extraction feature only when it is actually present and authorized.

## Frame-based workflow
If frames are available:
1. Preserve their order and timestamps.
2. Note camera angle, distance, lighting, frame rate or sampling interval when known.
3. Describe each frame before comparing movement.
4. Assess only visible and interpretable features: weight-bearing, limb placement, head/neck posture, back arch, symmetry, stumbling, reluctance to move, repeated coughing if captured clearly, breathing effort if measurable, feeding access and group interactions.
5. Compare multiple frames to identify a repeated pattern; distinguish motion evidence from a single still.
6. Do not infer pain, fever, internal disease, pregnancy, parasite burden or exact respiratory rate from poor-quality footage.

## Capture guidance
For gait: safely record a few seconds from the side and front/rear while the sheep walks naturally on a non-slip, level surface; do not force an unwell animal to walk. For feeding/rumination: record the group and feeding point with a timestamp and note time since feed delivery. For breathing: obtain a stable, close enough view without stressing or restraining the animal.

## Reporting
Provide timestamp/frame references, visible observations, confidence, possible explanations, missing evidence, urgency and what to measure next. Recommend veterinary examination for persistent lameness, non-weight-bearing, marked breathing effort, collapse, severe weakness or worsening signs.

## Future automation
Do not install or assume a video model, tracking system or computer-vision pipeline as part of this skill. A separate validated video pipeline may be evaluated later. Never infer that frame extraction or raw-video support is available until tested in the active MausBot environment.