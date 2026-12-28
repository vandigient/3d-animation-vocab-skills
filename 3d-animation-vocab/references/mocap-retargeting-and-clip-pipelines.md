# Mocap, Retargeting and Clip Pipelines

How motion is captured, cleaned, transferred between skeletons, and prepared for the engine. Captured and AI-generated motion still needs cleanup, retargeting, and the same checks as hand-keyed animation.

### Optical Motion Capture

Capturing motion with cameras that track markers or features on a performer, producing accurate 3D trajectories that are solved onto a skeleton.

- **Say this to an AI:** "Clean the optical mocap take by filling marker gaps and removing swaps before solving it onto the skeleton."
- **Apply:** Use when working with studio-captured performances.
- **Check:** Marker trajectories have no gaps or swaps, and the solved skeleton matches the performance.
- **Distinguish:** Optical Motion Capture uses cameras; [Inertial Motion Capture](mocap-retargeting-and-clip-pipelines.md#inertial-motion-capture) uses body-worn sensors.

### Inertial Motion Capture

Capturing motion with inertial sensors worn on the body, which estimate orientation and movement without cameras and can drift over time.

- **Say this to an AI:** "Check the inertial mocap for positional drift and foot sliding, and correct the root path before retargeting."
- **Apply:** Use with suit-based capture outside a studio.
- **Check:** The root path and foot contacts are stable over the take, with no accumulating drift.
- **Distinguish:** Inertial Motion Capture uses sensors on the body; [Markerless Motion Capture](mocap-retargeting-and-clip-pipelines.md#markerless-motion-capture) estimates pose from video.

### Markerless Motion Capture

Estimating body pose from ordinary video without markers or suits, often with machine learning, which is accessible but noisier and less accurate in depth.

- **Say this to an AI:** "Treat the markerless capture as a rough base, then smooth jitter and fix foot contacts before using it in game."
- **Apply:** Use for quick reference or low-cost capture from video.
- **Check:** Joints do not jitter or pop, depth is plausible, and feet stay planted during contacts.
- **Distinguish:** Markerless Motion Capture estimates pose from video; [AI-Generated Motion](mocap-retargeting-and-clip-pipelines.md#ai-generated-motion) creates motion from prompts or other inputs without a recorded performance.

### AI-Generated Motion

Motion produced by generative models from text, video, or other inputs, which still needs review for biomechanics, contacts, limits, and loops.

- **Say this to an AI:** "Before generating the motion, research the locomotion and write a gait sheet; afterward, run the same contact, limit, and loop checks used for hand-keyed clips."
- **Apply:** Use when generating animation with AI tools, where weak setup often produces broken hands, sliding feet, or stiff motion.
- **Check:** The generated clip passes contact, joint limit, snapping, and loop checks, and looks right in motion.
- **Distinguish:** AI-Generated Motion creates new motion; [Markerless Motion Capture](mocap-retargeting-and-clip-pipelines.md#markerless-motion-capture) reconstructs a recorded performance.

### Motion Cleanup and Filtering

Removing noise, jitter, and spikes from captured or generated motion, often with smoothing filters such as a Butterworth low-pass filter, while preserving real detail.

- **Say this to an AI:** "Smooth the mocap jitter with a low-pass filter, choosing a cutoff that removes noise without softening the impacts."
- **Apply:** Use after capture or generation and before retargeting or export.
- **Check:** Jitter is reduced, impacts and fast actions keep their sharpness, and contacts are not smeared.
- **Distinguish:** Motion Cleanup and Filtering removes noise; [Clip Compression and Curve Decimation](mocap-retargeting-and-clip-pipelines.md#clip-compression-and-curve-decimation) reduces data size.

### Skeletal Retargeting

Transferring animation from one skeleton to another by mapping bones and converting rotations between their rest poses and proportions.

- **Say this to an AI:** "Retarget this clip to our skeleton with an explicit bone map, align rest poses first, and check the hands and feet afterward."
- **Apply:** Use when reusing mocap, library animations, or animations from another character.
- **Check:** The target performs the same motion, limbs do not twist, and contacts stay in place.
- **Distinguish:** Skeletal Retargeting maps motion between skeletons; [Proportion Scaling and IK Retargeting](mocap-retargeting-and-clip-pipelines.md#proportion-scaling-and-ik-retargeting) adjusts for different body sizes and limb lengths.

### Proportion Scaling and IK Retargeting

Adapting retargeted motion for characters with different proportions by scaling root and limb motion and using IK to keep feet and hands on their intended contacts.

- **Say this to an AI:** "Scale the root motion by leg length for the shorter character, and use IK retargeting to keep the feet planted on the ground."
- **Apply:** Use when one animation must work on characters of different heights or limb lengths.
- **Check:** Feet stay planted, hands meet props, and the stride matches the character's size.
- **Distinguish:** Proportion Scaling and IK Retargeting fix contact and scale after mapping; [Dynamic Similarity and Body Scaling](biomechanics-and-locomotion.md#dynamic-similarity-and-body-scaling) scales authored timing for body size.

### Baking Constraints and Keyframes

Converting the evaluated result of constraints, IK, rig controls, or procedural motion into plain keyframes on the deform bones.

- **Say this to an AI:** "Bake the rig's constraints and IK to the deform bones at the export frame rate, then compare the baked result with the rig playback."
- **Apply:** Use before export to engines that do not evaluate the authoring rig.
- **Check:** The baked animation matches the evaluated rig pose on every frame, including at contacts.
- **Distinguish:** Baking Constraints and Keyframes fixes evaluated motion into keys; [Clip Compression and Curve Decimation](mocap-retargeting-and-clip-pipelines.md#clip-compression-and-curve-decimation) reduces the baked data.

### Clip Compression and Curve Decimation

Reducing animation data size by removing redundant keys and storing values with lower precision, within an error tolerance.

- **Say this to an AI:** "Compress the clips with a tolerance that keeps foot contacts stable, and recheck planted feet after compression."
- **Apply:** Use to reduce memory and download size.
- **Check:** Compressed clips show no visible pops, and planted feet do not start sliding because of lost precision.
- **Distinguish:** Clip Compression and Curve Decimation reduces stored data; [Motion Cleanup and Filtering](mocap-retargeting-and-clip-pipelines.md#motion-cleanup-and-filtering) removes unwanted noise.

### Cyclic Looping and Pose Matching

Preparing a clip to repeat seamlessly by matching the start and end poses and their velocities, and choosing loop points where the motion continues naturally.

- **Say this to an AI:** "Make the walk loop by matching the end pose and velocity to the start, and do not duplicate the first frame as the last frame if that adds a hitch."
- **Apply:** Use for walks, runs, idles, and other repeating animations.
- **Check:** The loop plays several times without a pop, pause, or speed change at the seam.
- **Distinguish:** Cyclic Looping and Pose Matching prepares the loop; a [Loop Seam](qa-artifacts-and-automated-clip-checks.md#loop-seam) is the artifact when it fails.

