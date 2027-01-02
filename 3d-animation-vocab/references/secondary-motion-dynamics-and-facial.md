# Secondary Motion, Dynamics and Facial Animation

Motion that follows or supports the main action, physics-driven movement, and facial performance. These layers add life, but they also introduce artifacts such as jitter, clipping, and dead eyes when they are missing or mistuned.

### Secondary Motion

Motion of parts that react to the main body movement, such as hair, cloth, pouches, tails, and fat, rather than driving the action themselves.

- **Say this to an AI:** "Add secondary motion to the hair, scarf, and belt so they lag and settle after the body moves, with offsets further down each chain."
- **Apply:** Use after the main body motion is approved, to add life and weight.
- **Check:** Secondary parts lag and settle naturally, stay attached, and do not clip through the body.
- **Distinguish:** Secondary Motion is the reacting movement; [Overlapping Action and Drag](keyframing-curves-and-principles.md#overlapping-action-and-drag) is the principle behind it.

### Bone Chain Dynamics

Animating chains of bones, such as hair, tails, capes, or straps, with spring-like rules or physics so they follow the body with delay and damping.

- **Say this to an AI:** "Drive the tail with a bone chain using spring dynamics, with stiffness and damping tuned so it follows turns without wobbling forever."
- **Apply:** Use when secondary parts should react automatically to movement.
- **Check:** The chain follows with a natural delay, settles without endless oscillation, and respects angle limits.
- **Distinguish:** Bone Chain Dynamics move bones; [Cloth and Hair Simulation](secondary-motion-dynamics-and-facial.md#cloth-and-hair-simulation) can deform a mesh directly.
- **Reference:** To replace live simulation with recorded motion, see [Baking Physics Bones](rigging-skeletons-and-skinning.md#baking-physics-bones).

### Cloth and Hair Simulation

Physics simulation that deforms cloth or hair meshes based on movement, gravity, wind, and collisions.

- **Say this to an AI:** "Simulate the cape with cloth, add collision bodies for the legs, and reset the simulation cleanly on teleport or respawn."
- **Apply:** Use for flowing garments and hair that need realistic response.
- **Check:** Cloth and hair collide correctly, do not explode or stretch, and reset without a visible jump after teleports.
- **Distinguish:** Cloth and Hair Simulation computes physics on meshes or particles; [Bone Chain Dynamics](secondary-motion-dynamics-and-facial.md#bone-chain-dynamics) approximates secondary motion with bones.

### Spring and Jiggle Dynamics

Secondary motion on soft parts such as bellies, cheeks, ears, or equipment, driven by damped springs that respond to acceleration.

- **Say this to an AI:** "Add subtle jiggle to the backpack straps with damped springs, and clamp the range so it never looks rubbery."
- **Apply:** Use to add softness and weight to characters and props.
- **Check:** The jiggle responds to acceleration, damps out quickly, and stays within a believable range.
- **Distinguish:** Spring and Jiggle Dynamics add soft oscillation; [Secondary Motion](secondary-motion-dynamics-and-facial.md#secondary-motion) is the general category.

### Ragdoll

A physics representation of a character made of rigid bodies connected by constrained joints, used when the character loses control, such as on death or impact.

- **Say this to an AI:** "Switch to ragdoll on death, carrying over the current pose and velocity, and keep joint limits so limbs do not bend backward."
- **Apply:** Use for deaths, knockbacks, and falls.
- **Check:** The ragdoll starts from the animated pose without a jump, respects joint limits, and settles without jitter.
- **Distinguish:** A Ragdoll is fully physics-driven; an [Active Ragdoll](secondary-motion-dynamics-and-facial.md#active-ragdoll) adds forces that try to follow an animation.

### Active Ragdoll

A ragdoll whose joints are driven by motors or springs toward an animated pose, blending physics reactions with authored motion.

- **Say this to an AI:** "Use an active ragdoll for hit reactions so the body reacts to impacts while still trying to keep its balance pose."
- **Apply:** Use for physical reactions, stumbling, and getting up.
- **Check:** The character follows the animation when undisturbed, reacts physically to impacts, and recovers without snapping.
- **Distinguish:** An Active Ragdoll blends physics with animation; a [Ragdoll](secondary-motion-dynamics-and-facial.md#ragdoll) is passive.

### Blendshapes and Morph Targets

Stored vertex offsets that deform a mesh toward a target shape by a weight, used for facial expressions, lip shapes, and corrective shapes.

- **Say this to an AI:** "List the facial blendshapes available on this mesh, and drive expressions by blending their weights instead of moving bones."
- **Apply:** Use for facial animation and shape corrections.
- **Check:** Blendshape names and weights survive export, and combined shapes do not produce broken geometry.
- **Distinguish:** Blendshapes move vertices toward shapes; skeletal animation moves vertices through bones and [Skinning Weights](rigging-skeletons-and-skinning.md#skinning-weights).

### FACS and Action Units

The Facial Action Coding System describes facial movement as action units, each tied to specific muscle actions, which gives a shared vocabulary for expressions.

- **Say this to an AI:** "Describe this expression with FACS action units, such as brow lowering and lip corner pulling, and map each to the matching blendshape."
- **Apply:** Use to specify expressions precisely and to organize facial blendshape sets.
- **Check:** Each named action unit maps to a shape or control, and combinations produce the intended expression.
- **Distinguish:** FACS and Action Units describe facial actions; [Blendshapes and Morph Targets](secondary-motion-dynamics-and-facial.md#blendshapes-and-morph-targets) are one way to realize them.

### Lip-Sync and Visemes

Matching mouth shapes to speech sounds; visemes are the visible mouth shapes that correspond to groups of sounds.

- **Say this to an AI:** "Generate lip-sync from the dialogue audio using visemes, and check that mouth closures for p, b, and m land on the right sounds."
- **Apply:** Use for dialogue scenes and talking characters.
- **Check:** Lip closures and open vowels line up with the audio, and the mouth returns to rest between lines.
- **Distinguish:** Lip-Sync and Visemes match the mouth to speech; facial expressions convey emotion beyond speech.

### Eye Saccades and Blink Timing

Saccades are quick eye movements between gaze points; blinks occur at intervals and often accompany gaze shifts, and both keep eyes from looking lifeless.

- **Say this to an AI:** "Add small saccades between gaze points and natural blinks every few seconds, with occasional blinks on large gaze shifts."
- **Apply:** Use for close-ups, dialogue, and idle characters.
- **Check:** Eyes move in quick jumps rather than drifting smoothly, and blinks are present without being constant or mechanical.
- **Distinguish:** Eye Saccades and Blink Timing concern eye behavior; [Head Stabilization](biomechanics-and-locomotion.md#head-stabilization) concerns keeping the gaze steady during body motion.
