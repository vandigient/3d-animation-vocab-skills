# Biomechanics and Locomotion

How bodies actually move when they walk, run, and stand. Researching real locomotion before generating keyframes, and writing down gait parameters for each movement, are the first two setup steps that separate a believable cycle from a puppet-like one.

### Locomotion Biomechanics

The study of how bodies move under muscle, gravity, and ground contact, used as reference data for speeds, timing, and joint angles before animation begins.

- **Say this to an AI:** "Research locomotion biomechanics for this movement before generating keyframes, cite where each number comes from, and label any value you chose for style as an artistic choice."
- **Apply:** Use at the start of any walk, run, sprint, creature, or stylized locomotion task, and for variants such as limping, crouching, or carrying a load.
- **Check:** Each key timing and angle traces back to a reference value or a named style choice, and the result is compared against reference footage.
- **Distinguish:** Locomotion Biomechanics supplies the reference data; a [Gait Sheet](biomechanics-and-locomotion.md#gait-sheet) records the chosen values for one clip.

### Gait Cycle

One complete locomotion cycle from a foot's contact to the next contact of the same foot, used as the timeline on which all gait events are placed.

- **Say this to an AI:** "Lay out the gait cycle as percentages, with contact at 0 percent, and place toe-off, mid-swing, and the next contact at the right points for this speed."
- **Apply:** Use to plan a cycle before keying, so contacts, passing poses, and extremes land at consistent phases on both sides.
- **Check:** Left and right events are offset by about half a cycle in a symmetric gait, and the cycle closes cleanly at 100 percent.
- **Distinguish:** The Gait Cycle is the full stride; [Stance Phase and Swing Phase](biomechanics-and-locomotion.md#stance-phase-and-swing-phase) divide it for each leg.

### Stance Phase and Swing Phase

Stance is the part of the gait cycle when a foot is on the ground and bearing load; swing is the part when that foot is off the ground and moving forward.

- **Say this to an AI:** "During stance, keep the foot locked to the ground; during swing, drive the leg from the hip and make sure the foot clears the ground."
- **Apply:** Use to decide which leg technique applies at each moment and to set contact windows for checks.
- **Check:** Each foot's stance and swing add up to the full cycle, and the foot is still relative to the ground only during its stance.
- **Distinguish:** Stance and swing describe one leg; double support (both feet down, twice per walk stride) and [Flight Phase](biomechanics-and-locomotion.md#flight-phase) (both feet off the ground, twice per run stride) describe what both legs are doing together.

### Flight Phase

The part of a run or sprint when neither foot touches the ground, occurring twice per stride and growing as speed increases.

- **Say this to an AI:** "This is a run, so include a flight phase with both feet off the ground, and do not keep one foot planted the whole cycle like a walk."
- **Apply:** Use when animating runs and sprints, which are not simply faster walks.
- **Check:** There are moments with no foot in contact, the body follows a ballistic arc through them, and stance stays below half the cycle.
- **Distinguish:** A Flight Phase is airborne between steps; a jump has a longer airborne arc driven by a deliberate take-off.

### Stride Length

The distance covered in one stride, measured from a foot's contact to the next contact of the same foot.

- **Say this to an AI:** "Set stride length to match the game's movement speed and cadence, so the feet cover the ground the character actually travels."
- **Apply:** Use when a clip's stride does not match how far the game moves the character, which causes sliding even with good keys.
- **Check:** Stride length times strides per second equals travel speed, within a small tolerance.
- **Distinguish:** Stride Length is distance per cycle; [Cadence](biomechanics-and-locomotion.md#cadence) is how often steps occur.

### Cadence

The stepping rate, usually counted in steps per minute, which together with stride length determines locomotion speed.

- **Say this to an AI:** "Pick a cadence that fits the speed and body size, and make the cycle duration equal 120 divided by the cadence in steps per minute."
- **Apply:** Use to set cycle duration and to scale timing for smaller or larger characters.
- **Check:** Cycle duration, cadence, and stride length agree with the travel speed.
- **Distinguish:** Cadence is step frequency; playback speed changes how fast a clip plays without changing the cadence it was authored for.

### Duty Factor

The share of the gait cycle that a foot spends in stance, which is above about 50 percent for walking and below it for running.

- **Say this to an AI:** "Set the stance share of the cycle for this gait, around 60 percent for a relaxed walk and under 40 percent for a run, and match the contact windows to it."
- **Apply:** Use to classify a gait and to declare contact windows that automated checks can verify.
- **Check:** Measured contact time divided by cycle time matches the declared stance share for each foot.
- **Distinguish:** Duty Factor is a proportion of time; [Stance Phase and Swing Phase](biomechanics-and-locomotion.md#stance-phase-and-swing-phase) are the phases themselves.

### Gait Sheet

A short record kept with each locomotion clip listing speed, cadence, stride length, stance share, torso lean, and other chosen parameters, with the source or style choice for each.

- **Say this to an AI:** "Write a gait sheet for each movement before keying, with speed, cadence, stride length, stance share, and torso lean, and keep it with the clip."
- **Apply:** Use to make animation parameters explicit and checkable, and to give each movement its own numbers instead of reusing one walk for every speed.
- **Check:** The sheet's values agree with each other and with the finished clip's measured speed, timing, and lean.
- **Distinguish:** A Gait Sheet records targets for one clip; [Locomotion Biomechanics](biomechanics-and-locomotion.md#locomotion-biomechanics) is the reference data those targets come from.

### Pelvis Bob, Sway and List

The pelvis rises and falls twice per stride (bob), shifts side to side once per stride (sway), and drops slightly on the swing side (list) as weight moves between legs.

- **Say this to an AI:** "Add two vertical pelvis bobs per stride, one side-to-side sway, and a small drop on the swing-leg side, with the walk highest at mid-stance and the run lowest there."
- **Apply:** Use to give locomotion weight and rhythm, since a level pelvis reads as floating or gliding.
- **Check:** The bob count is two per stride, the sway follows the stance leg, and the motion stays within a believable range for the body size.
- **Distinguish:** Pelvis Bob, Sway and List are translations and sideways tilt; pelvic tilt is the pelvis rotating forward or backward, which also changes how hip flexion angles relate to the thigh's angle from vertical.

### Pelvis-Torso Counter-Rotation

The torso rotating about the vertical axis against the pelvis, which balances the swinging legs and arms and grows more opposed as walking speed increases.

- **Say this to an AI:** "Rotate the torso against the pelvis in yaw and spread the twist along the spine; in a run, let the torso lead and offset it rather than mirroring the pelvis exactly."
- **Apply:** Use to avoid stiff, block-like upper bodies, while remembering a slow stroll can legitimately turn torso and pelvis together.
- **Check:** In a brisk walk the torso and pelvis yaw oppose each other, and in a run their timing is offset rather than perfectly mirrored.
- **Distinguish:** Pelvis-Torso Counter-Rotation is about yaw between segments; arm swing balances the legs through the shoulders, each arm moving opposite its own-side leg.

### Head Stabilization

The neck and head countering much of the body's inherited yaw, roll, and bob so the gaze stays steady on a point ahead, without freezing the head completely.

- **Say this to an AI:** "Stabilize the head by countering most of the yaw and roll it inherits from the spine, and leave a little pitch that opposes the vertical bob."
- **Apply:** Use after the pelvis and torso are set, since the head inherits their motion.
- **Check:** The head's orientation stays mostly steady across the cycle but still moves slightly; a perfectly fixed head looks mounted on a gimbal.
- **Distinguish:** Head Stabilization keeps the gaze steady; look-at controls deliberately turn the head toward a target.

### Heel Strike, Foot Flat and Toe-Off

The events within stance: the heel contacts first in a walk, the foot rolls flat, and the toes push off at the end, while faster running lands nearer the midfoot or forefoot.

- **Say this to an AI:** "For the walk, land heel first, roll through the flat foot to the ball, and push off from the toes; for the sprint, land on the forefoot."
- **Apply:** Use to time foot roll and to set separate contact windows for heel, ball, and toe.
- **Check:** Contact order matches the gait, the heel rises while the ball stays planted, and toes bend at push-off instead of digging into the ground.
- **Distinguish:** These are stance events; [Foot Roll](ik-fk-and-ground-contact.md#foot-roll) is the rig mechanism that animates them.

### Dynamic Similarity and Body Scaling

Bodies of different sizes move alike at the same Froude number, speed squared divided by gravity times leg length, which gives a way to scale speed, stride, and cadence for small or large characters.

- **Say this to an AI:** "Scale this walk for a character with legs k times the reference length: multiply speed by the square root of k, stride by k, and divide cadence by the square root of k."
- **Apply:** Use for children, giants, small creatures, and stylized proportions, where reusing adult timing makes size unconvincing.
- **Check:** A smaller character steps more often and a giant steps slowly, while joint angles stay roughly similar.
- **Distinguish:** Dynamic Similarity scales timing and distance; [Proportion Scaling and IK Retargeting](mocap-retargeting-and-clip-pipelines.md#proportion-scaling-and-ik-retargeting) adapts an existing clip to another skeleton.
