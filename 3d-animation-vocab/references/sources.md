# Sources and scope

## Scope and boundary

This pack provides shared 3D animation vocabulary for steering AI coding agents that author, diagnose, retarget, blend, or review character animation, whether hand-keyed, motion-captured, procedural, or AI-generated. It covers 95 terms across 8 modules:

1. [Rigging, skeletons and skinning](rigging-skeletons-and-skinning.md) (13 terms)
2. [Biomechanics and locomotion](biomechanics-and-locomotion.md) (13 terms)
3. [IK, FK and ground contact](ik-fk-and-ground-contact.md) (12 terms)
4. [Keyframing, curves and principles](keyframing-curves-and-principles.md) (12 terms)
5. [Runtime blending, state machines and root motion](runtime-blending-state-machines-and-root-motion.md) (12 terms)
6. [Secondary motion, dynamics and facial animation](secondary-motion-dynamics-and-facial.md) (10 terms)
7. [Mocap, retargeting and clip pipelines](mocap-retargeting-and-clip-pipelines.md) (10 terms)
8. [QA, artifacts and automated clip checks](qa-artifacts-and-automated-clip-checks.md) (13 terms)

For gameplay-facing animation feel, such as hitstop, animation cancelling, squash and stretch as player feedback, and responsiveness, see the sibling pack [game-vocab-skills](https://github.com/vandigient/game-vocab-skills). This pack goes deeper into the animation craft itself and does not repeat that gameplay framing.

The entries are original summaries written for agent steering. Reference gait numbers, joint-limit tables, and checker thresholds are intentionally not reproduced here; consult the cited sources for measured values.

## Primary inspiration and attribution

- **Max (@maxt3chno)**: post on avoiding common mistakes in AI 3D animation, with seven setup tips covering locomotion biomechanics research, gait parameters (cadence, stride length, torso lean), anatomical joint limits, IK foot planting with hip-driven FK leg recovery, pelvis-torso counter-rotation and head stabilization, timing offsets between shoulders, elbows, and wrists, and automated checks for foot sliding, joint snapping, and loop continuity: [https://x.com/maxt3chno/status/2137178032917930148](https://x.com/maxt3chno/status/2137178032917930148)
- **Robert Parker (robertparkergames, @robertparkerai)**: [robertparkergames/game-animation](https://github.com/robertparkergames/game-animation), an MIT-licensed game animation skill for coding agents with biomechanics data, an IK/FK workflow, and an automated clip checker. Robert Parker introduced the skill in a reply under Max's post: [https://x.com/robertparkerai/status/2137295968454545600](https://x.com/robertparkerai/status/2137295968454545600)

This repository is not affiliated with or endorsed by either author.

## Animation references

The vocabulary draws on established animation, rigging, and biomechanics concepts:

- **Twelve basic principles of animation** (anticipation, follow-through and overlapping action, arcs, timing, staging, secondary action): Frank Thomas and Ollie Johnston, *The Illusion of Life: Disney Animation* (1981)
- **Animator's Survival Kit** (walks, runs, timing, spacing): Richard Williams, *The Animator's Survival Kit* (Faber & Faber, 2001)
- **Biomechanics of running**: Tom F. Novacheck, *The biomechanics of running*, Gait & Posture 7 (1998)
- **Facial Action Coding System**: Paul Ekman and Wallace V. Friesen, *Facial Action Coding System* (1978)
- **Dynamic similarity and the Froude number**: R. McNeill Alexander, work on gait and body size, summarized in *Principles of Animal Locomotion* (Princeton University Press, 2003)

## Sibling skill packs

- [game-vocab-skills](https://github.com/vandigient/game-vocab-skills)
- [design-vocab-skills](https://github.com/vandigient/design-vocab-skills)
- [problem-solving-vocab-skills](https://github.com/vandigient/problem-solving-vocab-skills)
