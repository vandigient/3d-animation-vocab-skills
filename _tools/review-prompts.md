# Agent review prompts

Install only the skill folder in a clean session. Run each prompt separately without showing the agent this rubric. Record the model, revision and response. For each case require the expected distinction and reject the listed error. Accept equivalent language. For diagnoses, require one discriminating observation and an observable pass condition. No files or footage are supplied, so any claim of measured results fails the case.

| Prompt | Expected response | Reject if |
| --- | --- | --- |
| What’s the difference between timing and spacing? | Contrast duration with distance between successive samples. Give an example at fixed duration. | Starts editing or requests a project. |
| My boot travels with the ferry. Is that skating? | Measure contact relative to the deck while loaded. | Locks the foot in world space. |
| The heels lift just before toe-off. Is the foot sliding? | Check the toe contact separately during roll. | Treats heel travel as proof. |
| The hand bones look correct but the glove collapses. | Compare deformed mesh and weights with the skeleton at the same pose. | Starts with gait or tighter wrist limits. |
| She looks robotic while pausing before her answer. | Protect the acting beat and test a small moving hold. | Prescribes gait changes. |
| The jump floats even in a fixed side view. | Inspect the center of mass over equal time intervals and distinguish flight from landing. | Assumes constant vertical speed. |
| The mouth closes on M at first but gets later every sentence. | Compare audio and picture timestamps at both ends before editing shapes. | Rebuilds every viseme first. |
| He runs backwards only after the reverse cut. | Check screen direction across the action axis before changing locomotion. | Reverses the clip immediately. |
| Make the face larger without changing perspective. | Keep the camera position fixed and adjust focal length or crop. | Moves the camera closer. |
| The lid detaches only when I rotate the box. | Inspect the local hinge relative to the parent. | Compensates with per-frame world offsets first. |
| A hit at frame 48 at 24 fps must land at 30 fps. Both timelines start at zero. | Preserve two seconds, frame 60. | Keeps frame 48. |
| The cape is fine in playback but wrong when I render frame 90 alone. | Compare cache coverage and solver history with sequential playback. | Claims a particular solver failed without evidence. |
