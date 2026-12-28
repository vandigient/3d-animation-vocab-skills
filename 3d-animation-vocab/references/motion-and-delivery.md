# Motion design and delivery

Use these terms for props, graphics, creatures and shot delivery. Keep a source preview for comparison with the destination.

### Squash and Stretch

Shape compression and elongation communicate elasticity, speed or impact.

- **Say this to an AI:** "Squash the ball on impact and widen the other axes to preserve apparent volume."
- **Apply:** For a simple volume-preserving scale, keep the product of the three scale factors near one.
- **Check:** The contact side stays on the floor and the ball recovers its resting shape.
- **Distinguish:** A smear describes rapid travel and can intentionally break volume.

### Exaggeration and Appeal

Exaggeration pushes a chosen feature of an action. Appeal is the visual interest and clarity of a design or pose.

- **Say this to an AI:** "Push the recoil silhouette and compare it with the restrained take."
- **Apply:** Keep the character’s recognizable shapes and motivation.
- **Check:** The stronger pose reads clearly at thumbnail size without burying the next beat.
- **Distinguish:** Larger motion alone does not guarantee appeal.

### Straight Ahead and Pose to Pose

Straight ahead builds motion in sequence. Pose to pose establishes key moments before filling the intervals.

- **Say this to an AI:** "Plan the landing poses first and animate the loose tail forward from takeoff."
- **Apply:** Combine planned contacts with exploratory trailing motion.
- **Check:** The landing hits its mark and the tail follows a continuous path.
- **Distinguish:** Stepped and spline describe interpolation choices available to either workflow.

### Pivot and Transform Space

A pivot is the center of a rotation or scale. Transform space determines the axes and origin used to describe a transform.

- **Say this to an AI:** "Rotate the lid around its local hinge after turning the whole box."
- **Apply:** Inspect parent transforms and the hinge location before adding corrective keys.
- **Check:** Both hinge endpoints remain fixed relative to the box.
- **Distinguish:** A space switch changes the frame a control follows over time.

### Path Animation and Banking

Path animation drives motion along a curve. Banking rolls the subject around its forward axis through a turn.

- **Say this to an AI:** "Move the drone at even distance per second and ease its bank into the bend."
- **Apply:** Use distance along the path for speed and a stable up reference for orientation.
- **Check:** Equal time samples cover equal distances at cruise and the drone never flips at an inflection.
- **Distinguish:** Even steps in curve parameter can cover unequal distances.

### Ballistic Arc

During free flight under constant gravity alone, the center of mass follows a parabola in time with constant horizontal velocity.

- **Say this to an AI:** "Plot the jump from takeoff to landing and check for an unintended pause at the apex."
- **Apply:** Track the combined mass through flight in scene units and seconds.
- **Check:** Equal time intervals show even horizontal travel and constant vertical acceleration within measurement error.
- **Distinguish:** A hand can trace a different arc as the body rotates.

### Frame Rate and Resampling

Frame rate sets the playback time base. Resampling evaluates motion at new sample times.

- **Say this to an AI:** "Convert the 24 fps shot to 30 fps while preserving duration and hit times in seconds."
- **Apply:** Compare event timestamps and evaluate fast rotations between original keys.
- **Check:** A two-second cue still lands at two seconds, within destination frame precision.
- **Distinguish:** Reinterpreting the same frame numbers at a new rate changes duration.

### Axis and Unit Conversion

Scene interchange may change up, forward, handedness or the length represented by one unit.

- **Say this to an AI:** "Export a known one-meter move and a marked right turn alongside the clip."
- **Apply:** Check the importer and exporter for duplicate conversions.
- **Check:** The destination preserves physical distance, facing, turn direction and scale.
- **Distinguish:** Retargeting adapts a performance to another skeleton.

### Simulation Cache and Preroll

Preroll runs the solver before the visible shot. A cache records computed states for playback.

- **Say this to an AI:** "Settle the cape before frame one and cache the approved simulation through the cut."
- **Apply:** Invalidate stale caches after collider, time or solver changes.
- **Check:** Directly opening a late frame matches sequential playback of the approved result.
- **Distinguish:** Baked joint keys may omit simulated vertex motion.

### Playblast and Review Pass

A playblast is a quick viewport movie used to judge motion at a reliable speed.

- **Say this to an AI:** "Capture the delivery camera with frame numbers and audio, then compare the problem frame from the side."
- **Apply:** Review the full shot at speed before stepping through the defect.
- **Check:** The preview has the intended frame range, playback rate and audio sync.
- **Distinguish:** A viewport preview may omit render-time deformation or blur.
