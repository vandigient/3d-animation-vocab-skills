---
name: 3d-animation-vocab
description: Use to explain 3D animation terms or turn vague animation feedback ("the feet slide", "it looks robotic", "the hands are broken", "the loop hitches") into precise diagnoses, authoring instructions, and acceptance checks. Covers rigging and skinning, locomotion biomechanics, IK/FK and ground contact, keyframing and animation principles, runtime blending and root motion, secondary motion and facial animation, mocap and retargeting, automated clip checks, character acting, props, camera moves, shot continuity and export timing.
---

# 3D Animation Vocabulary

Use the user's symptom, authoring request, or review note to pick the right terms. For a **definition or comparison**, open the matching reference, find the term heading, and explain the practical difference in plain language. Stop once the question is answered.

For **vague feedback or AI-generated animation**, translate the prompt into one to three concrete terms before editing or regenerating anything. For a human walk or run, research the movement, write a gait sheet, set joint limits, plant and recover the legs, set pelvis, torso, and head, offset the arms, then run the checks.

| Vague prompt or symptom | First move |
| --- | --- |
| "The jump feels floaty" | Trace the [Ballistic Arc](references/motion-and-delivery.md#ballistic-arc) in a fixed side view. If flight is convincing, inspect [Weight Transfer](references/acting-and-weight.md#weight-transfer) on landing. |
| "The dialogue looks dubbed" | Compare audio and [Lip-Sync and Visemes](references/secondary-motion-dynamics-and-facial.md#lip-sync-and-visemes) at two closures. Check [Coarticulation](references/acting-and-weight.md#coarticulation) when timing matches but shapes feel mechanical. |
| "She looks through him after the cut" | Check [Eyeline Match](references/shots-and-camera.md#eyeline-match) and [Screen Direction](references/shots-and-camera.md#screen-direction-and-the-180-degree-rule) before moving eye controls. |
| "Push in without changing perspective" | Compare [Dolly and Zoom](references/shots-and-camera.md#dolly-and-zoom) at matched framing. Keep the viewpoint fixed for a zoom. |
| "The lid swings away from the box" | Inspect [Pivot and Transform Space](references/motion-and-delivery.md#pivot-and-transform-space) with the parent rotated. |
| "It plays faster after export" | Compare cue times in seconds using [Frame Rate and Resampling](references/motion-and-delivery.md#frame-rate-and-resampling). If only travel distance changes, inspect [Axis and Unit Conversion](references/motion-and-delivery.md#axis-and-unit-conversion). |
| "The cape explodes on frame one" | Inspect collider overlap and [Simulation Cache and Preroll](references/motion-and-delivery.md#simulation-cache-and-preroll). |
| "The feet slide" or "it looks like it's skating" | Check [Foot Sliding](references/qa-artifacts-and-automated-clip-checks.md#foot-sliding), confirm [Foot Locking and Foot Planting](references/ik-fk-and-ground-contact.md#foot-locking-and-foot-planting), and compare the clip with [Root Motion vs In-Place Animation](references/runtime-blending-state-machines-and-root-motion.md#root-motion-vs-in-place-animation) and the game's movement speed. |
| "It looks robotic" | Locate the stiff passage. For a frozen reaction inspect [Moving Hold](references/acting-and-weight.md#moving-hold). For synchronized limbs inspect [Timing Offset](references/keyframing-curves-and-principles.md#timing-offset). For uniform speed inspect [Timing and Spacing](references/keyframing-curves-and-principles.md#timing-and-spacing). |
| "The hands are broken" | Compare bones and mesh at the first bad frame. For distorted skin check [Skinning Weights](references/rigging-skeletons-and-skinning.md#skinning-weights), for impossible bends check [Anatomical Joint Limits](references/rigging-skeletons-and-skinning.md#anatomical-joint-limits), and for a slipping grip check [Hand-Contact IK](references/ik-fk-and-ground-contact.md#hand-contact-ik). |
| "The loop hitches" | Inspect the [Loop Seam](references/qa-artifacts-and-automated-clip-checks.md#loop-seam), fix it with [Cyclic Looping and Pose Matching](references/mocap-retargeting-and-clip-pipelines.md#cyclic-looping-and-pose-matching), and check for [Root Drift](references/qa-artifacts-and-automated-clip-checks.md#root-drift). |
| "The joints pop" or "the knee snaps straight" | Look for [Joint Snapping](references/qa-artifacts-and-automated-clip-checks.md#joint-snapping), [Joint Hyperextension](references/qa-artifacts-and-automated-clip-checks.md#joint-hyperextension), and [IK/FK Switching and Snapping](references/ik-fk-and-ground-contact.md#ikfk-switching-and-snapping) handovers. |
| "The upper body is stiff" | Add [Pelvis-Torso Counter-Rotation](references/biomechanics-and-locomotion.md#pelvis-torso-counter-rotation), [Head Stabilization](references/biomechanics-and-locomotion.md#head-stabilization), and [Pelvis Bob, Sway and List](references/biomechanics-and-locomotion.md#pelvis-bob-sway-and-list). |
| "Make a walk / run cycle" | Research [Locomotion Biomechanics](references/biomechanics-and-locomotion.md#locomotion-biomechanics), write a [Gait Sheet](references/biomechanics-and-locomotion.md#gait-sheet) with [Cadence](references/biomechanics-and-locomotion.md#cadence), [Stride Length](references/biomechanics-and-locomotion.md#stride-length), and [Duty Factor](references/biomechanics-and-locomotion.md#duty-factor), then key the [Gait Cycle](references/biomechanics-and-locomotion.md#gait-cycle). |
| "The walk turns into a run badly" | Check [Sync Groups and Foot-Phase Sync](references/runtime-blending-state-machines-and-root-motion.md#sync-groups-and-foot-phase-sync), [Blend Trees and Blend Spaces](references/runtime-blending-state-machines-and-root-motion.md#blend-trees-and-blend-spaces), and [Contact Phase Drift](references/qa-artifacts-and-automated-clip-checks.md#contact-phase-drift). |
| "The mocap looks wrong on our character" | Review [Skeletal Retargeting](references/mocap-retargeting-and-clip-pipelines.md#skeletal-retargeting), [Proportion Scaling and IK Retargeting](references/mocap-retargeting-and-clip-pipelines.md#proportion-scaling-and-ik-retargeting), and [Motion Cleanup and Filtering](references/mocap-retargeting-and-clip-pipelines.md#motion-cleanup-and-filtering). |
| "The wrist pinches when it twists" | Inspect [Skinning Weights](references/rigging-skeletons-and-skinning.md#skinning-weights), [Candy-Wrapper Twist](references/qa-artifacts-and-automated-clip-checks.md#candy-wrapper-twist), and [Twist Bones](references/rigging-skeletons-and-skinning.md#twist-bones). |

| "The crowd slows the game down" | Check [Bone Budget](references/rigging-skeletons-and-skinning.md#bone-budget) and [Baking Physics Bones](references/rigging-skeletons-and-skinning.md#baking-physics-bones) after profiling the scene. |

## Find the relevant terms

| Stage or question | Read |
| --- | --- |
| Joint hierarchy, bind pose, T-pose and A-pose, skinning weights, linear blend and dual quaternion skinning, corrective blendshapes, twist bones, constraints, space switching, Euler angles, gimbal lock, quaternions, anatomical joint limits, bone budgets, baked physics bones | [Rigging, skeletons and skinning](references/rigging-skeletons-and-skinning.md) |
| Locomotion biomechanics, gait cycle, stance and swing, flight phase, stride length, cadence, duty factor, gait sheet, pelvis bob and sway, counter-rotation, head stabilization, heel strike and toe-off, body scaling | [Biomechanics and locomotion](references/biomechanics-and-locomotion.md) |
| FK, IK, two-bone IK, FABRIK, CCD, full-body IK, pole vectors, IK/FK switching, foot locking, foot roll, hip-driven FK recovery, terrain adaptation, hand-contact IK | [IK, FK and ground contact](references/ik-fk-and-ground-contact.md) |
| Blocking, stepped keys, breakdowns, passing pose, anticipation, overshoot, easing, tangents, arcs, timing and spacing, staging, overlapping action, follow-through, timing offsets, smears | [Keyframing, curves and principles](references/keyframing-curves-and-principles.md) |
| State machines, blend trees, blend spaces, cross-fades, inertialization, additive and masked layers, root motion vs in-place, motion matching, stride and orientation warping, sync groups, transitions | [Runtime blending, state machines and root motion](references/runtime-blending-state-machines-and-root-motion.md) |
| Secondary motion, bone chain dynamics, cloth and hair simulation, springs and jiggle, ragdoll, active ragdoll, blendshapes, FACS, lip-sync, visemes, saccades, blinks | [Secondary motion, dynamics and facial animation](references/secondary-motion-dynamics-and-facial.md) |
| Optical, inertial, and markerless mocap, AI-generated motion, cleanup and filtering, retargeting, proportion scaling, baking, compression, looping | [Mocap, retargeting and clip pipelines](references/mocap-retargeting-and-clip-pipelines.md) |
| Foot sliding, floating, ground penetration, joint snapping, hyperextension, gimbal flips, loop seams, root drift, interpenetration, candy-wrapper twist, contact phase drift, robotic uniformity, automated clip checkers | [QA, artifacts and automated clip checks](references/qa-artifacts-and-automated-clip-checks.md) |
| Acting Beat, Line of Action, Contrapposto, Center of Mass and Base of Support, Weight Transfer, Moving Hold, Secondary Action, Coarticulation | [Acting, posing and weight](references/acting-and-weight.md) |
| Previsualization and Layout, Eyeline Match, Screen Direction and the 180-Degree Rule, Dolly and Zoom, Pan, Tilt and Tracking, Parallax, Match on Action, Shutter Angle and Motion Blur | [Shot layout and camera motion](references/shots-and-camera.md) |
| Squash and Stretch, Exaggeration and Appeal, Straight Ahead and Pose to Pose, Pivot and Transform Space, Path Animation and Banking, Ballistic Arc, Frame Rate and Resampling, Axis and Unit Conversion, Simulation Cache and Preroll, Playblast and Review Pass | [Motion design and delivery](references/motion-and-delivery.md) |

## Use the entry

For feedback, start with the visible symptom in the user’s words. Name the likely cause as a hypothesis, give one test that separates it from another cause, then propose the smallest change and a pass condition. If evidence is missing, ask only for what changes the decision.

> “The boot moves with the ferry. That can be correct. Track the heel relative to the deck during heel contact. If it drifts there, inspect the IK target’s parent. The heel should stay on the same deck mark until it lifts.”

- **Explain:** Give the definition and the nearest useful distinction. A request to define a term does not authorize editing rigs, clips, or animation graphs.
- **Diagnose:** Adapt **Say this to an AI** to inspect the concrete clip, rig, or blend. Use **Check** to confirm evidence on the final evaluated pose; report what could not be verified.
- **Author or fix:** Pick one to three terms that fit the problem. Follow the project's engine, rig, units, and axes, and keep stylized choices explicit rather than forcing reference numbers.

## Distinguish similar terms

- **Foot sliding vs floating contact vs ground penetration:** [Foot Sliding](references/qa-artifacts-and-automated-clip-checks.md#foot-sliding) is a planted foot drifting along the ground. [Floating Contact](references/qa-artifacts-and-automated-clip-checks.md#floating-contact) is a foot that should be planted hovering above it. [Ground Penetration](references/qa-artifacts-and-automated-clip-checks.md#ground-penetration) is a foot or body part passing below it.
- **Joint snapping vs hyperextension vs gimbal flip:** [Joint Snapping](references/qa-artifacts-and-automated-clip-checks.md#joint-snapping) is a sudden jump in motion between frames. [Joint Hyperextension](references/qa-artifacts-and-automated-clip-checks.md#joint-hyperextension) is a joint bending past its limit or the wrong way. A [Gimbal Flip](references/qa-artifacts-and-automated-clip-checks.md#gimbal-flip) is a rotation jump from Euler discontinuities or interpolation.
- **Timing offset vs follow-through vs overlapping action:** A [Timing Offset](references/keyframing-curves-and-principles.md#timing-offset) delays one joint's extremes behind the joint before it, such as wrist behind elbow. [Follow-Through](references/keyframing-curves-and-principles.md#follow-through) is motion continuing after the main action stops. [Overlapping Action and Drag](references/keyframing-curves-and-principles.md#overlapping-action-and-drag) is the broader principle of parts starting and stopping at different times.
- **Clip authoring vs gameplay feel:** Use this skill for how animation is rigged, authored, retargeted, blended, and checked. For how animation supports responsiveness and impact as a player experiences them, such as hitstop and animation cancelling, see [game-vocab-skills](https://github.com/vandigient/game-vocab-skills).

## Baseline checks

Choose checks that apply to the requested motion. Report which checks ran and what remains unverified.

1. **Contacts hold:** Active contact points stay fixed relative to the supporting surface through their contact windows, with no sliding, floating, or sinking, and the stride matches the speed the character actually moves.
2. **Joints and loops are clean:** No joint snaps, flips, or exceeds its anatomical limits, and looping clips repeat without a pop, pause, or speed change at the seam.
3. **Shots and delivery:** Review framing, performance beats, contact and cue times in the intended camera and destination at playback speed. Compare with the source after export.
4. **Checked and watched:** The final evaluated pose, after IK, constraints, retargeting, and compression, passes an [Automated Clip Checker](references/qa-artifacts-and-automated-clip-checks.md#automated-clip-checker) where one is available, and the clip has been watched in context at real and slow speed from more than one angle.

For attribution and references, see [sources and scope](references/sources.md).
