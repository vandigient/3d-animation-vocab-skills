# Rigging, Skeletons and Skinning

The skeleton, controls, and deformation setup that every clip depends on. Many "bad animation" reports are rig problems: a guessed flexion axis, a joint that flips near 90 degrees, or skin that collapses at a bend.

### Joint Hierarchy

The parent-child tree of bones in which each bone's transform is relative to its parent, so rotating a parent carries every descendant with it.

- **Say this to an AI:** "List the joint hierarchy from the root down, with each bone's parent, and tell me which bones are deform bones versus helper or control bones."
- **Apply:** Use before writing any keyframe, retarget map, or export script, because a channel keyed on the wrong bone or in the wrong space moves parts of the body you did not intend.
- **Check:** Rotating each parent moves exactly its expected descendants, and the root sits where the engine expects it (at the origin or at the pelvis, depending on the rig convention).
- **Distinguish:** The Joint Hierarchy is the skeleton structure; the animator-facing control rig is the layer of IK handles, foot controls, and pole targets that drives those joints.

### Bind Pose

The pose in which the mesh was attached to the skeleton, stored as each joint's inverse bind matrix, so deformation is computed relative to it.

- **Say this to an AI:** "Confirm the bind pose matches the skeleton's rest pose before skinning; if the mesh was bound in a different pose, rebind it rather than compensating with animation."
- **Apply:** Use when a freshly imported character looks fine at rest but twists, stretches, or offsets as soon as animation plays.
- **Check:** With every joint at its bind transform, the skinned mesh is identical to the unskinned source mesh.
- **Distinguish:** The Bind Pose is the skinning reference; the rest pose is the skeleton's default joint transforms, which should normally match it.

### T-Pose and A-Pose

Standard neutral poses with arms straight out (T) or angled down about 45 degrees (A), used for modeling, skinning, and mapping skeletons between tools.

- **Say this to an AI:** "Retarget from the source skeleton's A-pose to our T-pose rest pose by aligning bone directions in the rest pose, not by copying raw rotations."
- **Apply:** Use when importing characters or mocap, since a mismatch between the source and target rest poses shows up as arms held too high or too low.
- **Check:** After retargeting, the character's arms hang at the intended angle in idle, and shoulder deformation shows no pinching from the rest pose.
- **Distinguish:** T-Pose and A-Pose describe arm position in the neutral pose; the [Bind Pose](rigging-skeletons-and-skinning.md#bind-pose) is whichever pose the mesh was actually skinned in.

### Skinning Weights

The per-vertex influence values that decide how much each bone moves that vertex, normally normalized so they sum to one.

- **Say this to an AI:** "Inspect the skinning weights around the elbow and shoulder, and smooth or repaint them so the bend deforms evenly without pulling neighboring vertices."
- **Apply:** Use when a joint bends correctly but the mesh pinches, bulges, or drags vertices from another body part.
- **Check:** Weights are normalized, no vertex is influenced by an unintended bone, and extreme poses deform without tearing or collapse.
- **Distinguish:** Skinning Weights decide which bones move a vertex; [Linear Blend Skinning](rigging-skeletons-and-skinning.md#linear-blend-skinning) and [Dual Quaternion Skinning](rigging-skeletons-and-skinning.md#dual-quaternion-skinning) decide how those influences are combined.
- **Reference:** For simplifying skeletons and reducing skinning cost, see [Bone Budget](rigging-skeletons-and-skinning.md#bone-budget).

### Linear Blend Skinning

The common skinning method that blends each vertex's transformed positions as a weighted average of matrices, which is fast but loses volume when bones rotate strongly.

- **Say this to an AI:** "Check whether the wrist collapse comes from linear blend skinning; if so, add a twist bone or switch to dual quaternion skinning for that region."
- **Apply:** Use as the baseline deformation method, and suspect it when joints shrink or twist into a pinched shape.
- **Check:** Bend a joint through its full range and watch for volume loss, especially at wrists, shoulders, and hips.
- **Distinguish:** Linear Blend Skinning averages matrices; [Dual Quaternion Skinning](rigging-skeletons-and-skinning.md#dual-quaternion-skinning) blends rotations and translations in a way that better preserves volume.

### Dual Quaternion Skinning

A skinning method that blends bone transforms as dual quaternions, preserving volume better under rotation but able to bulge at joints.

- **Say this to an AI:** "Try dual quaternion skinning on the arms to fix the candy-wrapper twist, and check the elbows for bulging afterward."
- **Apply:** Use for characters with strong twisting joints, such as forearms and necks, where linear blending collapses the mesh.
- **Check:** Twisting joints keep their volume, and bending joints do not develop new bulges compared with linear blending.
- **Distinguish:** Dual Quaternion Skinning changes how transforms combine; [Twist Bones](rigging-skeletons-and-skinning.md#twist-bones) spread a twist along a limb regardless of the skinning method.

### Corrective Blendshape

An authored mesh shape driven by joint angles, often called a pose-space deformation, that fixes deformation the skin weights alone cannot produce, such as a bulging bicep or a creased elbow.

- **Say this to an AI:** "Add a corrective blendshape driven by elbow flexion so the elbow keeps its volume at full bend, and make sure it fades in smoothly."
- **Apply:** Use for hero characters and close camera shots where extreme bends expose skinning limits.
- **Check:** The corrective activates only in the intended pose range, blends without popping, and does not fight other correctives when poses combine.
- **Distinguish:** A Corrective Blendshape repairs a deformation; [Blendshapes and Morph Targets](secondary-motion-dynamics-and-facial.md#blendshapes-and-morph-targets) is the general mechanism, also used for facial animation.

### Twist Bones

Helper bones along a limb, such as the forearm or upper arm, that distribute a twist rotation gradually instead of concentrating it at one joint.

- **Say this to an AI:** "Add two forearm twist bones that each take a share of the wrist twist so the forearm rolls smoothly from elbow to wrist."
- **Apply:** Use when rotating the wrist or shoulder makes the limb pinch or shear near the joint.
- **Check:** Twisting the wrist produces a gradual roll along the forearm, with no sudden seam at the wrist or elbow.
- **Distinguish:** Twist Bones spread rotation along a limb; [Dual Quaternion Skinning](rigging-skeletons-and-skinning.md#dual-quaternion-skinning) changes the blending math for the same symptom.

### Constraints

Rig rules that drive one object's transform from others, such as parent, point, orient, aim, and look-at constraints, each with a weight that can be animated.

- **Say this to an AI:** "Constrain the sword to the right hand with a parent constraint, and key its weight off when the character drops it."
- **Apply:** Use to attach props, make eyes track a target, or keep controls aligned, and remember constraints must be evaluated or baked before export.
- **Check:** The constrained object follows its target through the whole clip, weight changes do not pop, and the exported bake matches the constrained result.
- **Distinguish:** Constraints relate objects to each other; [Space Switching](rigging-skeletons-and-skinning.md#space-switching) changes which parent space a control follows over time.

### Space Switching

Changing the reference space a control follows, such as switching a hand from world space to hip space or a weapon space, without changing the visible pose at the switch.

- **Say this to an AI:** "Switch the hand from world space to weapon space at the grab, and match the pose on the switch frame so the hand does not jump."
- **Apply:** Use when a limb must stay fixed in the world for part of a shot and follow the body for the rest, such as a hand on a ledge or a prop.
- **Check:** The pose is continuous across each switch, and the limb follows the intended space on both sides.
- **Distinguish:** Space Switching changes a control's parent space; [IK/FK Switching and Snapping](ik-fk-and-ground-contact.md#ikfk-switching-and-snapping) changes how a limb chain is solved.

### Euler Rotation and Gimbal Lock

Euler rotation stores orientation as three ordered angles, which is easy to edit but can lose a degree of freedom when two axes align, a condition called gimbal lock.

- **Say this to an AI:** "Do not clamp raw Euler channels for joint limits; measure the joint in anatomical terms such as flexion, deviation, and twist, and store rotations as quaternions where possible."
- **Apply:** Use when diagnosing sudden flips, unexpected spins between keys, or limits that behave differently depending on the pose.
- **Check:** Rotate the joint near the risky orientations (often near 90 degrees on the middle axis) and confirm curves stay continuous and limits still hold.
- **Distinguish:** Gimbal Lock is a property of Euler parameterization; a [Gimbal Flip](qa-artifacts-and-automated-clip-checks.md#gimbal-flip) is the visible jump it or an equivalent discontinuity can cause in a clip.

### Quaternion Rotation

Representing orientation as a four-component rotation that avoids gimbal lock and interpolates smoothly along the shortest arc, using the fact that a quaternion and its negation describe the same orientation.

- **Say this to an AI:** "Interpolate bone rotations with quaternion slerp, and flip signs so consecutive keys take the shortest path instead of spinning the long way."
- **Apply:** Use for runtime blending, retargeting, and exported bone tracks, where smooth, stable interpolation matters more than readable per-axis curves.
- **Check:** No bone spins more than 180 degrees between adjacent samples, and blended poses do not flip when inputs are nearly opposite.
- **Distinguish:** Quaternion Rotation is a rotation representation; [Euler Rotation and Gimbal Lock](rigging-skeletons-and-skinning.md#euler-rotation-and-gimbal-lock) is the axis-angle alternative animators often edit directly.

### Anatomical Joint Limits

The hard stops on how far each joint can rotate in anatomical terms such as flexion, deviation, and twist, which are wider than the working range a joint normally uses during locomotion.

- **Say this to an AI:** "Set anatomical limits for joint rotation, wrist deviation, and elbow flexion in the rig or solver so impossible poses cannot be generated, find each bone's flexion axis from the rig itself, and flag angles outside the narrower locomotion working range for review."
- **Apply:** Use before posing or generating motion, especially for AI-generated animation where wrists, elbows, and knees often bend past human ranges or backward.
- **Check:** Signed joint angles, measured around each joint's own hinge axis rather than from raw Euler channels, stay inside anatomical limits, and knees and elbows bend only the natural way.
- **Distinguish:** Anatomical Joint Limits are hard stops; the working range is a softer expectation for an activity, and [Joint Hyperextension](qa-artifacts-and-automated-clip-checks.md#joint-hyperextension) is the artifact when a limit is broken.

### Bone Budget

A limit on the number of bones in a character's exported skeleton, set separately for character classes such as heroes, regular NPCs, and background crowds. More bones increase animation and bone-matrix updates; GPU skinning cost also depends on vertex count, the number of bone influences per vertex, and the number of visible characters.

- **Say this to an AI:** "Count the exported and deforming bones for each character class, move the finger weights of background extras onto their hands, and measure animation and GPU skinning cost with the expected crowd size."
- **Apply:** Use when crowds slow the game down or when every character uses the hero's full rig. As an example starting point, a hero might use about 75 bones and a regular NPC about 40. These are rules of thumb; derive actual budgets from the target hardware, character count, and camera distance. Move the weights of removed bones to retained parents and remove their animation tracks.
- **Check:** Compare bone counts, influences per vertex, and animation and skinning time before and after. Check that the simplified hands still read correctly at normal camera distance and that attachments, retargeting, and shared clips still work.
- **Distinguish:** The Bone Budget limits a character's skeleton; [Skinning Weights](rigging-skeletons-and-skinning.md#skinning-weights) decide how existing bones deform each vertex. See [Skinning / blend shapes](https://github.com/vandigient/game-vocab-skills/blob/main/game-vocab/references/geometry-detail.md#skinning--blend-shapes) in game-vocab-skills.

### Baking Physics Bones

Recording the motion of simulated bones, such as hair, tails, coats, or straps, as keyframes in an animation clip, so the clip can play back without running that simulation.

- **Say this to an AI:** "Bake the tail and coat bone simulation into this looping walk clip for background characters, disable those runtime solvers for that distance, and compare the loop and the animation cost."
- **Apply:** Use for repeated clips, crowds, or distant characters when simulated bones cannot react to every situation. Keep live simulation for heroes or gameplay moments that need the bones to respond to new collisions or movement.
- **Check:** The baked clip matches the source simulation, loops without a jump, and blends into neighboring clips without popping. Measure the saved simulation time against the increase in clip size.
- **Distinguish:** Baking Physics Bones replaces runtime [Bone Chain Dynamics](secondary-motion-dynamics-and-facial.md#bone-chain-dynamics) with recorded bone motion; [Baking Constraints and Keyframes](mocap-retargeting-and-clip-pipelines.md#baking-constraints-and-keyframes) is the general conversion, and [Simulation Cache and Preroll](motion-and-delivery.md#simulation-cache-and-preroll) can also store mesh or particle simulations. The baked bones still deform the mesh through [Skinning / blend shapes](https://github.com/vandigient/game-vocab-skills/blob/main/game-vocab/references/geometry-detail.md#skinning--blend-shapes) in game-vocab-skills.
