# Keyframing, Curves and Principles

How motion is authored over time and the classic animation principles that make it readable and alive. Timing offsets between shoulders, elbows, and wrists belong here as a practical form of overlapping action and follow-through.

### Blocking and Stepped Keys

Blocking lays out the main poses of a shot first; stepped keys hold each pose until the next key, so timing can be judged before any interpolation.

- **Say this to an AI:** "Block the attack with stepped keys at the anticipation, contact, and recovery poses, and get timing approved before splining."
- **Apply:** Use early in authoring to settle poses and timing cheaply.
- **Check:** The blocked poses tell the action clearly on their own, and the timing of holds matches the intent.
- **Distinguish:** Blocking sets the key poses and timing; the spline pass then converts stepped keys to smooth curves and refines arcs and spacing.

### Breakdown and Passing Pose

A breakdown is a key between two main poses that defines how the motion travels; in a walk, the passing pose is the breakdown where the swing leg passes the stance leg.

- **Say this to an AI:** "Add a passing pose where the swing leg passes the stance leg, with the pelvis near its highest point in the walk."
- **Apply:** Use to control arcs, favor one pose over another, and shape locomotion between contacts.
- **Check:** Breakdowns sit on the intended arc and bias the motion as planned, rather than landing halfway by default.
- **Distinguish:** A Breakdown shapes the path between keys; an extreme is a main pose at the end of a movement.

### Anticipation

A preparatory motion in the opposite direction or a wind-up before the main action, which signals what is about to happen.

- **Say this to an AI:** "Add a short anticipation before the jump, dipping the body down before it launches, without delaying the response to input."
- **Apply:** Use before jumps, strikes, throws, and turns so actions read clearly.
- **Check:** Viewers can predict the action from the anticipation, and gameplay responsiveness stays within its budget.
- **Distinguish:** Anticipation prepares before the action; [Follow-Through](keyframing-curves-and-principles.md#follow-through) continues after it.

### Overshoot and Settle

Moving past the final pose and coming back to rest, which adds weight and life to stops.

- **Say this to an AI:** "Let the landing overshoot slightly past the rest pose and settle over a few frames instead of stopping dead."
- **Apply:** Use at the end of stops, landings, and turns, scaled to the character's weight.
- **Check:** The overshoot is visible but controlled, and the settle reaches the final pose without oscillation that looks rubbery.
- **Distinguish:** Overshoot goes past the target; [Follow-Through](keyframing-curves-and-principles.md#follow-through) is the continued motion of attached parts after the main body stops.

### Ease-In, Ease-Out and Curve Tangents

Ease-in starts slowly and speeds up, ease-out slows down into a pose, and curve tangents control how the interpolation accelerates and decelerates around each key.

- **Say this to an AI:** "Ease the arm out of the wind-up and into the contact, and set tangents so the curve has no sudden change in speed at the keys."
- **Apply:** Use to avoid mechanical, constant-speed motion and to fix hitches at keys.
- **Check:** Speed changes smoothly through keys unless a sharp change is intended, such as an impact.
- **Distinguish:** Easing shapes speed around keys; [Timing and Spacing](keyframing-curves-and-principles.md#timing-and-spacing) describes the overall rhythm and distribution of motion.

### Arcs

The curved paths that natural motion follows, especially at the ends of limbs, as opposed to straight lines between poses.

- **Say this to an AI:** "Keep the hand and foot on smooth arcs through the swing, and fix any frame where the path kinks or reverses."
- **Apply:** Use when reviewing swings, walks, and gestures that look stiff or robotic.
- **Check:** Motion trails of hands, feet, and head form smooth curves without corners, except where an impact requires one.
- **Distinguish:** Arcs describe the path through space; [Ease-In, Ease-Out and Curve Tangents](keyframing-curves-and-principles.md#ease-in-ease-out-and-curve-tangents) describe speed along that path.

### Timing and Spacing

Timing is how long an action takes; spacing is how far the object moves between frames, which shows speed and weight.

- **Say this to an AI:** "Keep the timing of the swing, but change the spacing so it accelerates into contact and slows on the follow-through."
- **Apply:** Use to communicate weight, force, and intent.
- **Check:** Frame-by-frame spacing matches the intended speed changes, and the action's duration fits the gameplay timing.
- **Distinguish:** Timing is duration; spacing is the distance between successive positions.

### Staging and Silhouette Readability

Presenting an action so the audience clearly sees what matters, with poses whose silhouettes read at a glance from the gameplay camera.

- **Say this to an AI:** "Check each key pose as a silhouette from the gameplay camera, and adjust the arms so the action reads clearly."
- **Apply:** Use for attacks, tells, and emotes that players must recognize quickly.
- **Check:** Key poses are recognizable as flat silhouettes at the camera distance players use.
- **Distinguish:** Staging and Silhouette Readability concern clarity of presentation; [Arcs](keyframing-curves-and-principles.md#arcs) concern the path of motion.

### Overlapping Action and Drag

Parts of the body starting and stopping at different times, with looser parts such as hair, cloth, and hands lagging behind the main motion.

- **Say this to an AI:** "Let the coat tails and hair drag behind the turn and settle after the body stops, instead of moving everything on the same frame."
- **Apply:** Use to avoid stiff motion where every part moves in lockstep.
- **Check:** Loose parts lag the driving motion and settle later, without detaching or clipping.
- **Distinguish:** Overlapping Action and Drag is the lag during motion; [Follow-Through](keyframing-curves-and-principles.md#follow-through) is the continuation after the main action stops.

### Follow-Through

The continued motion of parts of the body or held objects after the main action has stopped or changed direction.

- **Say this to an AI:** "Add follow-through after the sword strike so the arms, torso, and blade continue past contact before recovering."
- **Apply:** Use after strikes, throws, and stops to show momentum.
- **Check:** Motion continues past the main action and resolves naturally into recovery.
- **Distinguish:** Follow-Through continues after the action; [Timing Offset](keyframing-curves-and-principles.md#timing-offset) staggers when linked joints reach their extremes.

### Timing Offset

A deliberate delay between linked joints in a chain, such as the elbow following the shoulder and the wrist following the elbow, so the motion ripples instead of moving as one rigid piece.

- **Say this to an AI:** "Offset the arm timing so the elbow follows the shoulder and the wrist follows the elbow, starting a few percent of the cycle behind each, and shift the curves cyclically so the loop still closes."
- **Apply:** Use for arm swing, tails, spines, and chains of secondary parts; fast runs usually need smaller offsets.
- **Check:** Each joint in the chain reaches its extreme slightly after the one before it, and looped clips still close without a seam.
- **Distinguish:** A Timing Offset is a phase delay between joints; [Overlapping Action and Drag](keyframing-curves-and-principles.md#overlapping-action-and-drag) is the broader principle it applies.

### Smear Frames

A frame or short stretch where a fast-moving part is stretched or drawn across its path to convey speed that would otherwise strobe between frames.

- **Say this to an AI:** "Add a one-frame smear on the fastest part of the swing, stretching the weapon along its arc, then return to the normal shape."
- **Apply:** Use for fast stylized actions in games with a cartoon or anime style.
- **Check:** The smear lasts only a frame or two, follows the arc, and does not break the silhouette for longer.
- **Distinguish:** Smear Frames distort a shape to show speed; motion blur is a rendering effect applied to fast movement.

