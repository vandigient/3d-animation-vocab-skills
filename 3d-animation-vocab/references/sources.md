# Sources and scope

## Scope and boundary

This pack provides shared 3D animation vocabulary for steering AI coding agents that author, diagnose, retarget, blend, or review character, object and camera animation, whether hand-keyed, motion-captured, procedural, or AI-generated. It covers 123 terms across 11 modules:

1. [Rigging, skeletons and skinning](rigging-skeletons-and-skinning.md) (15 terms)
2. [Biomechanics and locomotion](biomechanics-and-locomotion.md) (13 terms)
3. [IK, FK and ground contact](ik-fk-and-ground-contact.md) (12 terms)
4. [Keyframing, curves and principles](keyframing-curves-and-principles.md) (12 terms)
5. [Runtime blending, state machines and root motion](runtime-blending-state-machines-and-root-motion.md) (12 terms)
6. [Secondary motion, dynamics and facial animation](secondary-motion-dynamics-and-facial.md) (10 terms)
7. [Mocap, retargeting and clip pipelines](mocap-retargeting-and-clip-pipelines.md) (10 terms)
8. [QA, artifacts and automated clip checks](qa-artifacts-and-automated-clip-checks.md) (13 terms)
9. [Acting, posing and weight](acting-and-weight.md) (8 terms)
10. [Shot layout and camera motion](shots-and-camera.md) (8 terms)
11. [Motion design and delivery](motion-and-delivery.md) (10 terms)

For gameplay-facing animation feel, such as hitstop, animation cancelling, squash and stretch as player feedback, and responsiveness, see the sibling pack [game-vocab-skills](https://github.com/vandigient/game-vocab-skills). This pack goes deeper into the animation craft itself and does not repeat that gameplay framing.

The entries are original summaries written for agent steering. Reference gait numbers, joint-limit tables, and checker thresholds are intentionally not reproduced here; consult the cited sources for measured values.

## Primary inspiration and attribution

- **Max (@maxt3chno)**: post on avoiding common mistakes in AI 3D animation, with seven setup tips covering locomotion biomechanics research, gait parameters (cadence, stride length, torso lean), anatomical joint limits, IK foot planting with hip-driven FK leg recovery, pelvis-torso counter-rotation and head stabilization, timing offsets between shoulders, elbows, and wrists, and automated checks for foot sliding, joint snapping, and loop continuity: [https://x.com/maxt3chno/status/2137178032917930148](https://x.com/maxt3chno/status/2137178032917930148)
- **Robert Parker (robertparkergames, @robertparkerai)**: [robertparkergames/game-animation](https://github.com/robertparkergames/game-animation), an MIT-licensed game animation skill for coding agents with biomechanics data, an IK/FK workflow, and an automated clip checker. Robert Parker introduced the skill in a reply under Max's post: [https://x.com/robertparkerai/status/2137295968454545600](https://x.com/robertparkerai/status/2137295968454545600)
- **Leo Lee (@leolee_log)**, ["3D Optimization Notes"](https://x.com/leolee_log/status/2138876623994716462): inspired [Bone Budget](rigging-skeletons-and-skinning.md#bone-budget) and [Baking Physics Bones](rigging-skeletons-and-skinning.md#baking-physics-bones). Both entries are original wording. His images are linked through the original post and are not included in this repository. Not affiliated with or endorsed by the author. Example bone counts are rules of thumb; set budgets from the target hardware.

This repository is not affiliated with or endorsed by either author.

## Animation references

The vocabulary draws on established animation, rigging, and biomechanics concepts:

- **Twelve basic principles of animation** (anticipation, follow-through and overlapping action, arcs, timing, staging, secondary action): Frank Thomas and Ollie Johnston, *The Illusion of Life: Disney Animation* (1981)
- **Animator's Survival Kit** (walks, runs, timing, spacing): Richard Williams, *The Animator's Survival Kit* (Faber & Faber, 2001)
- **Biomechanics of running**: Tom F. Novacheck, *The biomechanics of running*, Gait & Posture 7 (1998)
- **Facial Action Coding System**: Paul Ekman and Wallace V. Friesen, *Facial Action Coding System* (1978)
- **Dynamic similarity and the Froude number**: R. McNeill Alexander, work on gait and body size, summarized in *Principles of Animal Locomotion* (Princeton University Press, 2003)

## Further reading and credit boundaries

The three sections on acting and weight, camera work and delivery are original extensions. The prompts and review checks are editorial examples. The two posts above are credited for the initial locomotion workflow. No checker, source code or data tables are bundled. The [MIT license](https://github.com/robertparkergames/game-animation/blob/main/LICENSE) credits Robert Parker Games (2026) and applies to that upstream project. Read its [documented limits](https://github.com/robertparkergames/game-animation#limits) before interpreting results.

- For pose construction, timing, squash and stretch, exaggeration and appeal, see Thomas and Johnston and Williams above.
- For continuity, see [Learn About Film on the 180-degree rule](https://learnaboutfilm.com/film-language/sequence/180-degree-rule/) and Steven D. Katz, *Film Directing Shot by Shot* (1991).
- For speech gestures, see William Hardcastle and Nigel Hewlett, eds., *Coarticulation: Theory, Data and Techniques* (1999).
- For interchange, see the Khronos Group [glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) on coordinate systems, units, animation samplers and interpolation. Check the target format before assuming those conventions.
- For runtime blending and rig transfer, see Epic Games’ [Animation Blueprints](https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-blueprints-in-unreal-engine) and [IK Rig retargeting](https://dev.epicgames.com/documentation/en-us/unreal-engine/ik-rig-animation-retargeting-in-unreal-engine).

## Sibling skill packs

- [game-vocab-skills](https://github.com/vandigient/game-vocab-skills)
- [design-vocab-skills](https://github.com/vandigient/design-vocab-skills)
- [problem-solving-vocab-skills](https://github.com/vandigient/problem-solving-vocab-skills)
