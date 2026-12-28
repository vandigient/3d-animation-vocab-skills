# IK, FK and Ground Contact

How limb chains are posed and how feet and hands stay in contact with the world. One locomotion workflow is to plant the foot with IK while it is on the ground, then recover the leg from the hip with FK while it swings.

### Forward Kinematics

Posing a chain by rotating each joint from the root outward, so the end of the chain follows from the rotations of its parents.

- **Say this to an AI:** "Animate the swing leg with forward kinematics from the hip, letting the thigh lead and the knee and ankle follow."
- **Apply:** Use for free, arcing motions such as swinging limbs, arm gestures, and airborne poses.
- **Check:** Joint rotations produce natural arcs at the chain's end, and no end effector is pinned to a target.
- **Distinguish:** Forward Kinematics rotates joints to place the end; [Inverse Kinematics](ik-fk-and-ground-contact.md#inverse-kinematics) solves joint rotations from a desired end position.

### Inverse Kinematics

Solving the joint rotations of a chain so its end reaches a target position or orientation.

- **Say this to an AI:** "Use inverse kinematics to place the foot on the step, and keep the target slightly inside full leg reach so the knee does not lock."
- **Apply:** Use when an end effector must meet something in the world, such as a foot on the ground or a hand on a ledge.
- **Check:** The end effector reaches its target without stretching, and the chain bends in the intended direction.
- **Distinguish:** Inverse Kinematics solves toward a target; [Forward Kinematics](ik-fk-and-ground-contact.md#forward-kinematics) poses from the root outward.

### Two-Bone IK

A closed-form IK solver for a three-joint chain such as hip, knee, and ankle, which finds the middle joint's position from the target and a bend direction.

- **Say this to an AI:** "Solve each leg with two-bone IK during stance, using a pole target to set the knee direction."
- **Apply:** Use for arms and legs, where the chain has a clear bend plane.
- **Check:** The limb reaches the target, the middle joint bends only the natural way, and the solution stays stable as the target moves.
- **Distinguish:** Two-Bone IK handles short limb chains exactly; [FABRIK](ik-fk-and-ground-contact.md#fabrik-and-ccd) iterates over longer chains such as tails and spines.

### FABRIK and CCD

Two iterative IK solvers for longer chains: FABRIK (Forward And Backward Reaching Inverse Kinematics) moves joints along lines toward the target and back toward the root until the end converges, while CCD (Cyclic Coordinate Descent) rotates one joint at a time from the end of the chain toward the root.

- **Say this to an AI:** "Use FABRIK for the tail chain so it reaches the target smoothly, with joint limits applied on each iteration, and cap CCD iterations and per-step angle change if you use CCD instead."
- **Apply:** Use for long chains such as tails, tentacles, spines, and ropes.
- **Check:** The chain converges within its iteration budget, respects limits, and does not jitter between frames.
- **Distinguish:** FABRIK repositions joints along lines and CCD rotates joints one by one; [Two-Bone IK](ik-fk-and-ground-contact.md#two-bone-ik) solves a limb chain directly without iteration.

### Full-Body IK

An IK setup that solves several end effectors together while adjusting the pelvis and spine, so reaching with a hand or foot affects the whole body.

- **Say this to an AI:** "Use full-body IK so the hand reaches the handle while the pelvis and spine shift naturally, within joint limits."
- **Apply:** Use for interactions that involve the whole body, such as climbing, pushing, or picking something up from the ground.
- **Check:** All targets are reached or approached plausibly, balance looks right, and no joint exceeds its limits.
- **Distinguish:** Full-Body IK coordinates many chains and the body; [Two-Bone IK](ik-fk-and-ground-contact.md#two-bone-ik) solves one limb.

### Pole Vector

A target or vector that sets the bend direction of the middle joint in an IK chain, such as which way a knee or elbow points.

- **Say this to an AI:** "Place the knee pole target in front of the character in the direction the knee should point, and keep it stable so the knee does not flip."
- **Apply:** Use whenever IK legs or arms bend sideways, backward, or flip between frames.
- **Check:** Knees and elbows point in the intended direction through the whole clip, with no sudden flips when the limb straightens.
- **Distinguish:** A Pole Vector controls bend direction; the IK target controls where the end effector goes.

### IK/FK Switching and Snapping

Changing a limb between IK and FK control, and matching one mode's pose to the other (snapping) so the switch does not pop.

- **Say this to an AI:** "Blend from IK to FK over a few frames around toe-off and back before contact, matching the pose on both sides of each blend."
- **Apply:** Use at the handover between a planted foot and a swinging leg, or when a hand grabs and releases an object.
- **Check:** The limb's position and rotation are continuous through each switch, with no jump or change in speed.
- **Distinguish:** IK/FK Switching changes the solving mode; [Space Switching](rigging-skeletons-and-skinning.md#space-switching) changes the reference space of a control.

### Foot Locking and Foot Planting

Keeping the loaded contact point fixed relative to its support, usually with IK, so it does not slide as the body moves over it.

- **Say this to an AI:** "Track the active heel or toe in the support’s space and move the pivot as the foot rolls."
- **Apply:** Use to prevent sliding feet in locomotion, including in-place clips where the ground effectively moves under the character.
- **Check:** Apply intended travel to in-place clips first. Measure each marker only during its own planted interval and exclude deliberate slides.
- **Distinguish:** Foot Locking stabilizes contact; [Foot Sliding](qa-artifacts-and-automated-clip-checks.md#foot-sliding) is the artifact that appears when it fails.

### Foot Roll

The progression of contact through the foot during stance, from heel to ball to toe, with the lock point moving along the sole as the foot rolls.

- **Say this to an AI:** "Roll the planted foot from heel to ball to toe, moving the lock point with the contact, and bend the toes at push-off."
- **Apply:** Use for walks and runs so the foot does not stay flat or pivot around the ankle unnaturally.
- **Check:** The heel lifts while the ball stays planted, and the toe leaves the ground last without penetrating it.
- **Distinguish:** Foot Roll describes contact moving along the foot; [Heel Strike, Foot Flat and Toe-Off](biomechanics-and-locomotion.md#heel-strike-foot-flat-and-toe-off) names the gait events it animates.

### Hip-Driven FK Recovery

Swinging the leg forward during recovery by rotating from the hip in FK, with the thigh leading, the knee folding and then extending before contact, and the foot clearing the ground.

- **Say this to an AI:** "Recover the swing leg from the hip with FK: lead with the thigh, let the knee fold and extend before contact, and make sure heel, ball, and toe all clear the ground."
- **Apply:** Use during swing instead of dragging an IK foot along an arc, which tends to look like a puppet.
- **Check:** Peak knee fold comes before peak hip flexion, the foot clears the ground, and at contact the foot already moves backward relative to the body near ground speed.
- **Distinguish:** Hip-Driven FK Recovery is the swing technique; [Foot Locking and Foot Planting](ik-fk-and-ground-contact.md#foot-locking-and-foot-planting) is the stance technique.

### Terrain Adaptation

Adjusting foot placement, foot orientation, and pelvis height to match slopes, steps, and uneven ground, usually by tracing the ground under each foot.

- **Say this to an AI:** "Trace the ground under each foot, move the foot target to the surface and align it to the slope, then lower the pelvis to suit the lower foot."
- **Apply:** Use when characters walk on stairs, slopes, or rough terrain.
- **Check:** Feet sit on the surface without floating or sinking, ankles align with the slope within limits, and legs do not overextend.
- **Distinguish:** Terrain Adaptation fits contacts to the ground; [Stride Warping](runtime-blending-state-machines-and-root-motion.md#stride-warping) changes stride length to match movement speed.

### Hand-Contact IK

Using IK to place hands on objects or surfaces, such as holding a weapon, gripping a ladder, or touching a wall.

- **Say this to an AI:** "Use hand-contact IK to keep both hands on the rifle grips, with targets parented to the weapon and elbows guided by pole targets."
- **Apply:** Use for props, two-handed weapons, climbing, and interactions where hands must meet a surface.
- **Check:** Hands stay on their targets without sliding, wrists stay within limits, and releasing the contact blends out smoothly.
- **Distinguish:** Hand-Contact IK places hands on targets; [Constraints](rigging-skeletons-and-skinning.md#constraints) can attach a prop to a hand instead.
