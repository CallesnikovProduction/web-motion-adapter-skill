# Review the change, not every possible state

Pick the smallest unit that could explain the difficulty: the control, its surrounding screen, or the flow across screens. Name the task, the visible starting state and the result the viewer needs to recognize. In a spec, describe the trigger, what stays visible, the end or cancel path, and how to check it. In a review, inspect what exists. In a requested repair, change only the cause you can support; a review alone does not authorize edits.

**Ask only about states the artifact can have.** In a live control that might mean focus, selection, disabled behavior and return focus. In an asynchronous flow it might mean pending, success, empty or failure, and what retry or cancellation preserves. Consider a narrower viewport, longer localized label, offline use, permission or restored session only if it could affect this task. Preserve the project's design system, wording and platform conventions.

In a product shot, inspect the states shown in the story, not the imagined application behind it. A cut from queued to saved may omit an uneventful wait; it must not imply success while the upload is still pending. A static GitHub banner has no keyboard focus, hover or recovery path to audit. If its label clips on mobile, check the actual label at the requested width, not hypothetical interactions.

**Write findings that can be retested.** For each material issue, name the evidence (control/state, timestamp or frame), the consequence, the smallest correction and one observable acceptance check. Give priority to losing an action or misreading a result rather than differences of taste.

| Verdict | Use it when |
| --- | --- |
| Pass | The stated check was observed under the relevant conditions. |
| Partial | Some of those conditions were checked successfully; identify what remains. |
| Missing | The evidence shows a required behavior is absent. |
| N/A | The behavior doesn't apply to this artifact. |
| Unknown | The necessary access or evidence is missing. |

For example: *After Esc the popup vanishes, but focus goes to the document body. Put focus back on the trigger; the next Tab should reach the following control.* A screenshot can't establish that keyboard result. Likewise, a passing time-function test does not verify that text is readable during the transition; leave visual acceptance pending without an authorized preview.

**Optional research.** If project evidence leaves a design decision open, [Checklist Design](https://www.checklist.design/) can help locate one relevant rationale: try its mobile, web-app or website section for a screen, design-system for a control, flows for a sequence, or browse if a route moved. Follow related pages only for real dependencies. Record the exact page actually read, access date and a short paraphrase; check platform requirements against primary documentation. If the site is unavailable, review local evidence, flag any unresolved question and carry on. Its catalog is neither required input nor permission to reproduce examples.
