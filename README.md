# 3D Animation Vocabulary Skills

A portable vocabulary skill for AI coding agents working on 3D character, object and camera animation. It turns vague feedback such as "the feet slide", "it looks robotic", "the hands are broken", or "the loop hitches" into shared animation terms, focused agent instructions, and observable checks, whether the motion is hand-keyed, motion-captured, procedural, or AI-generated.

The skill uses the Agent Skills `SKILL.md` format and relative Markdown references. Its single entry point routes to only the domain guidance a task needs. The references cover 123 terms across 11 animation domains, from rigging and skinning through locomotion biomechanics, IK and FK, keyframing, runtime blending, secondary and facial motion, mocap and retargeting, automated clip checks, acting and weight, shot layout and camera moves, and motion design and delivery.

## Use

Load `3d-animation-vocab` when an animation task would benefit from shared vocabulary or sharper steering. Start with the [routing table](3d-animation-vocab/SKILL.md#find-the-relevant-terms), then open the matching reference. Each entry includes a plain-language definition, a copy-ready **Say this to an AI** phrase, **Apply** guidance, an observable **Check**, and a **Distinguish** note for close terms.

- **Understand a distinction:** "What is the difference between foot sliding, a floating contact, and ground penetration?"
- **Steer AI-generated animation:** "Before generating the run cycle, research locomotion biomechanics, write a gait sheet, and set anatomical joint limits for the wrists, elbows, and knees."
- **Diagnose a clip:** "The walk looks fine alone but the legs cross when it blends into the run. Tell me what to check and how to verify the fix."
- **Direct a performance:** "She looks frozen after hearing the news. Keep the pause and show the moment she decides to leave."
- **Review a shot:** "The chase seems to reverse after the cut. Check screen direction before changing the run."
- **Debug delivery:** "Our 24 fps shot runs fast at 30 fps. Compare the time of the impact in both files."

This pack focuses on how 3D animation is rigged, authored, retargeted, blended, and checked. For how animation supports responsiveness and impact as a player experiences them, such as hitstop, animation cancelling, and game feel, use [game-vocab-skills](https://github.com/vandigient/game-vocab-skills).

## Install

Extract a release ZIP or clone this repository. Copy the `3d-animation-vocab` folder into a skills directory recognized by your agent harness. Keep `SKILL.md` and the `references/` folder together. Your harness needs to support the Agent Skills format and allow the entry point to read its linked local references.

Discovery, refresh, and invocation vary by harness. Use that harness's documented method to install and invoke `3d-animation-vocab`.

### Codex example

Copy the folder to `~/.codex/skills/3d-animation-vocab`. On Windows, use `%USERPROFILE%\.codex\skills\3d-animation-vocab`. In Codex, invoke the skill as `$3d-animation-vocab`.

## Attribution

This pack was inspired by [Max (@maxt3chno)'s post](https://x.com/maxt3chno/status/2137178032917930148) comparing AI 3D animation from a weak prompt with a proper setup, and its seven tips: research locomotion biomechanics before generating keyframes, define gait parameters such as cadence, stride length, and torso lean, set anatomical limits for joint rotation, wrist deviation, and elbow flexion, use IK for foot planting and hip-driven FK for leg recovery, add pelvis-torso counter-rotation and head stabilization, offset timing between shoulders, elbows, and wrists for follow-through, and require automated checks for foot sliding, joint snapping, and loop continuity.

It was also inspired by Robert Parker ([robertparkergames](https://github.com/robertparkergames), [@robertparkerai](https://x.com/robertparkerai)) and his [robertparkergames/game-animation](https://github.com/robertparkergames/game-animation) skill ([MIT license](https://github.com/robertparkergames/game-animation/blob/main/LICENSE), © 2026 Robert Parker Games), which provides a workflow with biomechanics reference data, a gait sheet, an IK/FK leg workflow, and an automated clip checker for contacts, joint snapping, loop continuity, joint limits, and gait consistency. This repository is not affiliated with or endorsed by either author, and it does not include or redistribute their files.

Leo Lee (@leolee_log), ["3D Optimization Notes"](https://x.com/leolee_log/status/2138876623994716462), inspired the entries on bone budgets and baking physics bones. These entries were written independently. His images are linked through the original post and are not included in this repository. Not affiliated with or endorsed by the author.

It follows the structure of sibling packs [game-vocab-skills](https://github.com/vandigient/game-vocab-skills), [design-vocab-skills](https://github.com/vandigient/design-vocab-skills), and [problem-solving-vocab-skills](https://github.com/vandigient/problem-solving-vocab-skills). Additional animation references are listed in [sources and scope](3d-animation-vocab/references/sources.md).

## Licensing

This repository does not include an open source license. Public visibility does not grant permission to reuse or redistribute these files. The cited posts and references remain the work of their respective authors.
