# Browser review

Check the running page and the tasks people use it for. A screenshot helps with composition. Interaction, focus, and loading behavior require working UI checks.

## Set up the review

1. Start the project through its normal entry point and open the affected route. Supply representative content, including long labels, missing media, dense data, and relevant locale or content variants where applicable.
2. Choose widths that bracket the layout. Around 360–390 CSS px and 1280–1440 CSS px are useful starting points. Add a mid-width around the actual layout breakpoint when columns, tables, navigation, or media change structure. Scope checks to the surface you changed.
3. For an existing site, reproduce the original issue first and note expected behavior nearby. For a new flow, name the main task and the expected end state before checking it.

## Visual pass

| Check | What to look for |
| --- | --- |
| First viewport | The offer, focal point, or primary work area reads quickly on both sizes. The main action is identifiable and usable. |
| Down-page or downstream states | Sections have visible progression. Empty, loading, failure, and success states belong to the same interface. |
| Type and spacing | Headings wrap naturally. Body text is comfortable to scan. Labels, rows, and controls have deliberate spacing and alignment. |
| Reflow | No unintended horizontal scroll, clipping, or overlapping text. Intentional scroll regions remain discoverable and usable. Verify larger text or zoom where it could expose overflow. |
| Imagery and data | Media crops preserve the subject. Long labels, missing images, unusual values, and realistic amounts of content remain legible. |
| Contrast and focus | Inspect text over media, small text, controls, and focus indicators against nearby colors. Check focus when headers, footers, or overlays are present. |

Compare a wide and narrow screenshot with the intended design. If several issues appear, identify the structural cause before adjusting individual offsets. Fix an overflow by finding what sets the minimum width. Fix weak hierarchy by revisiting the focal point, scale, and spacing.

## Walk the main task

Perform the real actions from entry to the expected result. A landing page might lead into a signup form. A dashboard might start with a filter, then open a record and complete an edit. A portfolio might require opening and closing a project detail before returning to the same place in the index.

- Activate the important links and controls. Verify the destination or state change. For updated routes, check any back, forward, reload, or deep-link behavior that matters.
- Use the keyboard to reach and operate the main controls. Check focus order, visibility, and restoration from overlays. Try a touch or narrow-device view for the same flow.
- Exercise the applicable state transitions, such as pending submission, a validation error, retry, and successful completion. Use a safe test target if the flow would create a real order, send a message, or make another external change.
- With effects enabled, test the interaction that triggers them. Then turn on reduced motion and rerun the same task. For heavy media, check that the main experience works while loading and when a fallback is visible.

## Check accessibility and performance where they matter

- Verify target sizes, accessible names, form labels and errors, heading order, and relevant announcements. Aim for WCAG 2.2 AA contrast where applicable. Normal text calls for 4.5:1 and large text for 3:1. Automated scans can help find issues. Keyboard and browser checks are needed for behavior and visual context. [WCAG quick reference](https://www.w3.org/WAI/WCAG22/quickref/)
- Reload the affected route and look for broken requests, errors caused by the change, slow appearance of the main content, and layout shifts. Reserve dimensions for media and prioritize the main asset. Test a representative slower device or connection when the change adds substantial media or JavaScript.
- Use performance tooling when a change could affect rendering, interaction, or layout stability. Core Web Vitals good field thresholds are LCP at or under 2.5 seconds, INP at or under 200 ms, and CLS at or under 0.1, assessed at the 75th percentile. Describe local measurements as lab observations and use field data for field claims. [Web Vitals](https://web.dev/articles/vitals)

## Prioritize fixes and report evidence

1. Fix problems that prevent a task, obscure focus or essential content, or make a state misleading.
2. Fix visible issues with the page's main hierarchy and layout, including poor reflow and a missing link between sections or states.
3. Polish local details that affect clarity, consistency, or feel. Rerun the affected checks after edits.

Keep a short record of the route, viewport, action, and outcome. Distinguish defects fixed from constraints that remain. If browser execution is unavailable, state which checks you performed and which still require a running browser. A passing build verifies buildability. Visual and interaction claims need separate evidence from the running page.
