# QA, Artifacts and Automated Clip Checks

The visible defects that make animation look wrong, and the automated checks that catch them. Automated checks for foot sliding, joint snapping, and loop continuity are the last setup step, and they work best on the final evaluated pose as players see it.

### Foot Sliding

A planted foot moving along the ground during contact, also called skating, often caused by a mismatch between clip stride and movement speed or by missing foot locks.

- **Say this to an AI:** "Check for foot sliding by measuring planted foot markers during their contact windows, and fix the cause rather than hiding it."
- **Apply:** Use whenever locomotion looks like it glides or skates.
- **Check:** Reconstruct intended travel for in-place clips. Measure tangential drift in support coordinates for each loaded marker against a project tolerance, excluding intentional slides and released heels.
- **Distinguish:** Foot Sliding is tangential drift during contact; [Floating Contact](qa-artifacts-and-automated-clip-checks.md#floating-contact) is a foot hovering above the ground.

### Floating Contact

A foot that should be planted hovering above the ground, making the character look weightless.

- **Say this to an AI:** "Check whether the stance foot floats above the floor, and lower the foot target or pelvis so contact sits on the ground."
- **Apply:** Use when characters appear to walk above the floor.
- **Check:** Contact markers stay within a small height tolerance of the ground during stance.
- **Distinguish:** Floating Contact is above the ground; [Ground Penetration](qa-artifacts-and-automated-clip-checks.md#ground-penetration) is below it.

### Ground Penetration

A foot, body part, or prop passing through the floor, such as toes digging in at push-off.

- **Say this to an AI:** "Check for ground penetration on the toes at push-off, and bend the toes or adjust the foot roll so they stay above the floor."
- **Apply:** Use on slopes, stairs, and push-off moments.
- **Check:** No tracked point goes below the ground beyond a small tolerance.
- **Distinguish:** Ground Penetration goes below the floor; [Mesh Interpenetration](qa-artifacts-and-automated-clip-checks.md#mesh-interpenetration) is body parts passing through each other.

### Joint Snapping

A sudden jump in a joint's angle or position between frames, seen as a pop or jerk.

- **Say this to an AI:** "Scan for joint snapping by looking for sudden changes in joint speed, and fix the key or constraint that causes each pop."
- **Apply:** Use after editing keys, switching IK and FK, or retargeting.
- **Check:** Joint speeds change smoothly except at intended impacts, which are declared explicitly.
- **Distinguish:** Joint Snapping is a sudden change in motion; [Joint Hyperextension](qa-artifacts-and-automated-clip-checks.md#joint-hyperextension) is bending past a natural limit.

### Joint Hyperextension

A joint bending beyond its natural range or in the wrong direction, such as a knee locking straight or bending backward.

- **Say this to an AI:** "Check knees and elbows for hyperextension with signed joint angles, so a backward bend is not hidden by an unsigned angle."
- **Apply:** Use when limbs look broken or snap straight at full reach.
- **Check:** Signed joint angles stay within anatomical limits throughout the clip.
- **Distinguish:** Joint Hyperextension exceeds a limit or bends the wrong way; [Anatomical Joint Limits](rigging-skeletons-and-skinning.md#anatomical-joint-limits) defines the hard stops and the narrower working range.

### Gimbal Flip

A sudden rotation jump caused by Euler angle discontinuities or interpolation taking an unexpected path.

- **Say this to an AI:** "Look for gimbal flips where a bone suddenly spins between frames, and fix the rotation curves or interpolation."
- **Apply:** Use when a bone jerks or spins unexpectedly near certain orientations.
- **Check:** Rotations change continuously between adjacent frames with no sudden flips.
- **Distinguish:** A Gimbal Flip is a visible artifact; [Euler Rotation and Gimbal Lock](rigging-skeletons-and-skinning.md#euler-rotation-and-gimbal-lock) is the underlying representation issue.

### Loop Seam

A visible pop, pause, or speed change where a looping clip repeats, often from mismatched start and end poses or a duplicated end frame.

- **Say this to an AI:** "Check loop continuity by comparing the last pose and velocity with the first, and fix the seam rather than trimming blindly."
- **Apply:** Use for any looping animation.
- **Check:** Pose and speed are continuous across the loop point over several repeats.
- **Distinguish:** A Loop Seam is a defect at the repeat point; [Cyclic Looping and Pose Matching](mocap-retargeting-and-clip-pipelines.md#cyclic-looping-and-pose-matching) is the process of preventing it.

### Root Drift

Unintended movement of the root or character position, such as an in-place clip slowly moving away or a loop that does not return to its start.

- **Say this to an AI:** "Check the root track for drift in the in-place idle, and remove unintended translation while keeping intended root motion."
- **Apply:** Use when characters creep, slide, or jump at loop points.
- **Check:** The root stays in place for in-place clips and moves as intended for root motion clips.
- **Distinguish:** Root Drift is unintended root movement; [Root Motion vs In-Place Animation](runtime-blending-state-machines-and-root-motion.md#root-motion-vs-in-place-animation) is the intended movement mode.

### Mesh Interpenetration

Body parts, clothing, or props passing through each other, such as an arm going through the torso.

- **Say this to an AI:** "Review the clip from the front at quarter speed for mesh interpenetration, since side views can hide arms passing through the body."
- **Apply:** Use when reviewing generated or retargeted animation.
- **Check:** No body part passes through another in front, side, and three-quarter views.
- **Distinguish:** Mesh Interpenetration is between body parts; [Ground Penetration](qa-artifacts-and-automated-clip-checks.md#ground-penetration) is through the floor.

### Candy-Wrapper Twist

A skinning artifact where a twisting joint pinches and collapses like a twisted candy wrapper.

- **Say this to an AI:** "Check the forearm for candy-wrapper collapse when the wrist twists, and fix it with twist bones or skinning changes."
- **Apply:** Use on wrists, forearms, and necks.
- **Check:** Twisting joints keep their volume through the full twist range.
- **Distinguish:** Candy-Wrapper Twist is a deformation artifact; [Joint Snapping](qa-artifacts-and-automated-clip-checks.md#joint-snapping) is a motion artifact.

### Contact Phase Drift

Foot contacts falling out of alignment with the intended gait phase, or out of sync between blended clips, causing sliding or crossed legs.

- **Say this to an AI:** "Check that contact windows match the declared stance share and that blended clips keep foot contacts in phase."
- **Apply:** Use when blends between walks and runs look wrong even though each clip is fine.
- **Check:** Contacts occur at the intended phases and line up across blended clips.
- **Distinguish:** Contact Phase Drift is a timing mismatch of contacts; [Foot Sliding](qa-artifacts-and-automated-clip-checks.md#foot-sliding) is movement of a planted foot.

### Robotic Uniformity

Motion that looks mechanical because parts move at constant speed, in perfect symmetry, or without offsets and secondary motion.

- **Say this to an AI:** "Break up robotic uniformity by adding easing, timing offsets down the arms, and slight left-right asymmetry."
- **Apply:** Use when animation looks stiff or puppet-like.
- **Check:** Motion has natural speed variation, offsets, and small asymmetries appropriate to the style.
- **Distinguish:** Robotic Uniformity is a quality issue of lifeless motion; [Joint Snapping](qa-artifacts-and-automated-clip-checks.md#joint-snapping) is a discrete defect.

### Automated Clip Checker

A script or tool that samples the final evaluated animation and measures artifacts such as foot sliding, floating, ground penetration, joint snapping, loop continuity, joint limits, and gait consistency.

- **Say this to an AI:** "Sample the final pose after IK, constraints, retargeting, and compression, run the automated clip checker, and fix each failure at its cause before rerunning."
- **Apply:** Use as a required gate before accepting a clip.
- **Check:** The checker passes, incomplete results are resolved by supplying missing data, and review flags are addressed or explained.
- **Distinguish:** An Automated Clip Checker measures defects; a visual review in the game, at real and slow speed from several angles, judges appeal and catches issues numbers cannot see, such as small pops or self-intersection.

