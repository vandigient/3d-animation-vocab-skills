# Runtime Blending, State Machines and Root Motion

How clips are selected, blended, and synchronized while the game runs. Many artifacts that look like bad animation, such as sliding feet or crossed legs in a blend, come from runtime setup rather than the clips themselves.

### Animation State Machine

A runtime graph of animation states and transitions that chooses which clips play based on gameplay conditions such as speed, input, or events.

- **Say this to an AI:** "Build a locomotion state machine with idle, walk, run, and jump states, and define the conditions and blend times for each transition."
- **Apply:** Use to organize character animation logic and diagnose wrong or stuck animations.
- **Check:** Each state is reachable and exitable as intended, and transitions fire on the right conditions without flicker.
- **Distinguish:** An Animation State Machine selects states; a [Blend Tree](runtime-blending-state-machines-and-root-motion.md#blend-trees-and-blend-spaces) blends clips inside a state.

### Blend Trees and Blend Spaces

A blend tree mixes clips by one or more parameters; a blend space places clips at positions in a 1D or 2D parameter space, such as speed or direction, and blends the neighbors.

- **Say this to an AI:** "Set up a 2D blend space for locomotion by speed and direction, and place the clips so the parameter values match each clip's authored speed."
- **Apply:** Use for smooth changes across speed and direction without separate states for every variation.
- **Check:** Blended poses look natural between samples, feet do not slide at intermediate speeds, and direction changes do not cross the legs.
- **Distinguish:** Blend Trees and Blend Spaces mix clips continuously; [Cross-Fade](runtime-blending-state-machines-and-root-motion.md#cross-fade) transitions between two animations over time.

### Cross-Fade

Blending from one animation to another over a set duration by interpolating their poses.

- **Say this to an AI:** "Cross-fade from walk to run over about a fifth of a second, starting the run at the matching foot phase."
- **Apply:** Use for simple transitions between states or clips.
- **Check:** The transition has no pop, and the blend duration fits the action's responsiveness.
- **Distinguish:** A Cross-Fade interpolates two poses over time; [Inertialization](runtime-blending-state-machines-and-root-motion.md#inertialization) decays the difference from the current pose without evaluating the source animation further.

### Inertialization

A transition method that records the difference between the source and target poses at the switch, then smoothly decays that offset while only the target animation continues to play.

- **Say this to an AI:** "Use inertialization for locomotion transitions so we do not keep evaluating the previous clip, and check fast direction changes for overshoot."
- **Apply:** Use to reduce blending cost and keep transitions responsive.
- **Check:** Transitions are smooth, offsets decay without visible pops, and large pose differences do not cause unnatural swings.
- **Distinguish:** Inertialization decays a recorded offset on the target; a [Cross-Fade](runtime-blending-state-machines-and-root-motion.md#cross-fade) evaluates both animations during the blend.

### Additive Animation

Animation stored as a difference from a reference pose, which can be layered on top of another animation to add variations such as leaning, aiming, or breathing.

- **Say this to an AI:** "Make the hit reaction an additive clip relative to the idle pose, and layer it over locomotion with a weight that fades out."
- **Apply:** Use to add variations without authoring every combination.
- **Check:** The additive layer changes only the intended parts, and the reference pose is correct so the result is not offset.
- **Distinguish:** Additive Animation adds a difference; [Layered and Masked Blending](runtime-blending-state-machines-and-root-motion.md#layered-and-masked-blending) overrides parts of the body with another animation.

### Layered and Masked Blending

Playing an animation on part of the body, such as the upper body, while another animation drives the rest, using a bone mask with per-bone weights.

- **Say this to an AI:** "Play the reload on the upper body with a bone mask while the legs keep running, and blend the spine weights so the seam is smooth."
- **Apply:** Use for actions that combine with locomotion, such as shooting, waving, or carrying.
- **Check:** The masked action plays fully on its bones, the rest of the body continues its motion, and the boundary blends without a kink.
- **Distinguish:** Layered and Masked Blending overrides selected bones; [Additive Animation](runtime-blending-state-machines-and-root-motion.md#additive-animation) adds an offset to existing motion.

### Root Motion vs In-Place Animation

Root motion animation moves the root or pelvis through space and the game applies that movement to the character; in-place animation keeps the character at the origin while the game controller moves it.

- **Say this to an AI:** "State whether each clip is root motion or in place, and if it is in place, match the controller speed to the clip's authored stride so the feet do not slide."
- **Apply:** Use when importing clips and setting up movement, since a mismatch between clip motion and controller motion causes sliding.
- **Check:** The character's travel matches the foot movement on the ground, and root motion stops correctly at obstacles.
- **Distinguish:** Root Motion vs In-Place Animation is about where movement comes from; [Root Drift](qa-artifacts-and-automated-clip-checks.md#root-drift) is an unintended root movement artifact.

### Motion Matching

Selecting the next animation frame from a database by comparing the current pose and trajectory with candidate frames, instead of following fixed state transitions.

- **Say this to an AI:** "Evaluate motion matching for starts, stops, and pivots, and report database coverage, feature weights, and memory cost."
- **Apply:** Use for responsive locomotion with many captured variations.
- **Check:** Transitions are smooth, chosen clips match the intended trajectory, and feet stay planted during contact.
- **Distinguish:** Motion Matching searches a database for frames; an [Animation State Machine](runtime-blending-state-machines-and-root-motion.md#animation-state-machine) follows authored transitions.

### Stride Warping

Adjusting the stride length of a locomotion animation at runtime so the feet match the character's actual movement speed.

- **Say this to an AI:** "Add stride warping so the walk adapts to speeds between the authored clips, and limit the warp so legs do not overextend."
- **Apply:** Use when characters move at speeds between or beyond authored clip speeds.
- **Check:** Feet stay planted through the warped stride, and the legs stay within reach and limits.
- **Distinguish:** Stride Warping changes stride length; [Orientation Warping](runtime-blending-state-machines-and-root-motion.md#orientation-warping) changes facing or movement direction.

### Orientation Warping

Rotating parts of the body, such as the lower body or spine, at runtime so the animation faces the direction of movement or aim without authoring every angle.

- **Say this to an AI:** "Use orientation warping to let the character strafe at small angles off the authored direction, distributing the rotation across the legs and spine."
- **Apply:** Use for strafing, aiming while moving, and smooth turning.
- **Check:** Feet point along the movement direction without sliding, and the twist stays within joint limits.
- **Distinguish:** Orientation Warping adjusts direction; [Stride Warping](runtime-blending-state-machines-and-root-motion.md#stride-warping) adjusts stride length.

### Sync Groups and Foot-Phase Sync

Grouping locomotion clips so they blend at matching points in the gait cycle, using sync markers such as foot contacts, so blended legs do not cross or stutter.

- **Say this to an AI:** "Put the walk and run in one sync group with markers at each foot contact, so blending keeps the feet in phase."
- **Apply:** Use whenever locomotion clips blend by speed or direction.
- **Check:** Foot contacts line up across blended clips, and the blend shows no sliding or crossed legs.
- **Distinguish:** Sync Groups and Foot-Phase Sync align clip timing; [Contact Phase Drift](qa-artifacts-and-automated-clip-checks.md#contact-phase-drift) is the artifact when contacts fall out of alignment.

### Transition Rules and Interruptibility

The conditions that allow a transition, and whether a playing animation or transition can be interrupted by a new request.

- **Say this to an AI:** "Define which transitions can interrupt the attack recovery, and make locomotion transitions interruptible so input never feels delayed."
- **Apply:** Use to balance responsiveness with animation quality.
- **Check:** Inputs during transitions respond within the intended window, and interruptions do not cause pops.
- **Distinguish:** Transition Rules and Interruptibility govern when animations change; [Cross-Fade](runtime-blending-state-machines-and-root-motion.md#cross-fade) governs how they blend.
