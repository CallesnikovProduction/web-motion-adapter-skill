# Pick motion for one change

Start with what the viewer should understand: *the same card got bigger*, or *a different panel opened*? Those call for different movement. If the reference specifies the motion, match it instead of shopping for a replacement. If a cut reads better, leave it a cut.

| Moment | What should stay put? What should move? |
| --- | --- |
| A card changes size | Pin its title or leading corner; move the bounds between measured layouts. Don't stretch the lettering. |
| A number changes | Reserve the width of the settled value. Move changed digits or cut to the new count; never roll through fictitious measurements. |
| A badge appears | Keep its owner still. Reveal the badge at the relevant event without making the row reflow. |
| A label is replaced | Align both strings to one baseline. Use a short masked swap if the replacement would otherwise jump. |
| A dropdown opens | Keep the trigger fixed and reveal from its edge. On close, the same trigger explains where the list went. |
| A modal opens | Introduce one foreground plane; keep the invoking context identifiable underneath. Settled text must be legible. |
| A side panel enters | Identify whether it overlays or displaces the content. Interpolate only the parts that actually move. |
| Navigation goes forward or back | Keep one spatial convention. A return retraces the relation between screens, not necessarily every frame. |
| An icon changes | Keep its box and optical center; morph compatible paths, otherwise replace the glyph without resizing the control. |
| An action succeeds | Confirm once at completion, not on press. Hold the result long enough to distinguish it from the pending state. |
| A hovered stack expands | Pin the leading avatar or chip. Open space between the others; for a shot, author entry and release cues. |
| Input fails validation | Keep the value in place and make the correction legible. A shake cannot identify the error. |

**Ideas or implementation?** For options, give a short set of distinct treatments (for example, hold-and-cut versus an anchored reveal) and say what each communicates. No patch for an ideas request. For implementation, specify the trigger, endpoints, moving properties, easing, duration and hold. Match existing motion tokens; “premium” doesn't imply blur, bounce or overshoot.

**Respect the medium.** In a live UI use real control state; target named properties rather than `transition: all`. Often opacity or transform suffices. Roughly 120–400 ms is a starting range for a small live interaction, not a deadline for reading a shot. Honor the host's reduced-motion setting (on the web, `prefers-reduced-motion: reduce`): remove unnecessary travel, not the control's function or feedback.

For an explicitly animated GitHub profile SVG, work within the embedding host's supported SVG features, without JavaScript or a live UI runtime. Keep the artwork readable if animation is disabled; do not animate a requested still.

In video, choose a fixed motion variant, not the preview machine's preference. Use the [native clock](../SKILL.md#rebuild-the-clock): e.g. keep the trigger shut until 1.0 s; from 1.0 to 1.2 s reveal the list; then hold open. At 1.1 s the input to easing is one half, whether approached from frame zero or from the end. Entering or leaving the sequence must not depend on firing a browser event. No extra dependency is needed for that reveal.
