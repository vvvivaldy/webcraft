# Interaction and motion

Use this guide for control states, overlays, animated transitions, scroll behavior, and immersive scenes. Start with the state a person needs to understand, then pick the implementation.

## Define the interaction

For the primary control or flow, identify its trigger, state change, visible feedback, and recovery.

| State or action | What to design and verify |
| --- | --- |
| Ready | Give the control a clear label and a visible focus treatment. Use a native button, link, or field when it matches the action. |
| Pressed or selected | Show the change immediately. Keep visual state and programmatic state in sync with native semantics or established component primitives. |
| Pending | Preserve layout and give feedback close to the action. Prevent duplicate writes when repeated activation would create duplicate work. |
| Empty | Distinguish a collection with no items from a search or filter with no matches. Offer the relevant way to add items or clear filters. |
| Error | Preserve useful input. Explain the problem at the point of correction and give a recovery action. Associate field errors with their inputs. |
| Success | Confirm the result and continue the expected task. Keep keyboard focus predictable when a region updates or an overlay closes. |

Hover can enrich interactions that already work with touch and keyboard. For dialogs, use a well-tested accessible primitive or a native modal dialog, keep focus within an open modal, offer dismissal, and return focus to the trigger where appropriate. Ensure sticky bars and overlays leave focused controls visible. Test the actual keyboard behavior of custom composite controls. [WCAG quick reference](https://www.w3.org/WAI/WCAG22/quickref/) · [W3C form notifications](https://www.w3.org/WAI/tutorials/forms/notifications/)

## Match the tool to the effect

Use a working tool already in the project when it fits. Add a dependency when its features materially simplify the requested interaction and its integration cost makes sense.

| Need | Starting point | What justifies more |
| --- | --- | --- |
| Hover, press, focus, disclosure, or a basic entry transition | CSS transitions or keyframes. Use the Web Animations API for imperative playback. | Shared layout transitions, coordinated exit states, or a reusable state-driven pattern. |
| Component or layout transitions | Motion or Anime.js if they fit the stack and the type of transition. | Multiple dependent elements, timeline controls, or precise sequencing. |
| Coordinated timelines or scroll-linked storytelling | GSAP where precise timelines matter. Keep native scroll where it serves the experience. | Lenis only when scroll interpolation is part of the creative direction and the core behavior survives without it. |
| Prepared motion asset | Optimized video or Lottie Web according to the asset format, controls, and rendering cost. | A timeline renderer if the deliverable includes custom generated video. |
| Original character animation | Curio Motion when the brief calls for an editable, seekable scene drawn in TypeScript. | Open the source project's authoring guide. Export an MP4 for the site when the scene only needs playback. |
| Data-rich 2D interactions, particles, or editors | DOM or SVG for modest scenes, Canvas for representative workloads that need it. | Two.js, Konva, or Proton when their drawing, interaction, or particle primitives cover a real need. |
| Experiential background or interactive 3D | Start with a poster or static composition. Add Vanta, Three.js, or Babylon.js if the scene carries the experience. | A dedicated 3D workflow when camera, scene data, or interaction cannot be represented adequately in simpler media. |

Find the projects and related references in the [catalog](catalog.md).

## Give movement a job

- **Expose a change.** A pressed state can confirm input, a transition can show where a panel came from, and progress can explain a wait. Update feedback promptly. Use duration and easing to make related elements feel connected.
- **Protect reading and input.** Avoid moving the focal point while someone reads, prevent layouts from jumping as content arrives, and keep key controls available during transitions. An effect behind text should preserve contrast through the whole sequence.
- **Plan a reduced-motion version.** Honor `prefers-reduced-motion`. Remove or reduce nonessential panning, zooming, parallax, and scroll effects. Preserve the final state and feedback with immediate changes or a restrained opacity treatment when appropriate. Keep the content and controls usable with that preference enabled. [MDN reduced-motion reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)
- **Keep scrolling and deep links reliable.** With smooth scrolling or pinning, test touch, wheel, keyboard, in-page anchors, back and forward, and nested scroll regions. Preserve content order and provide a straightforward path when the effect is disabled.
- **Measure a real frame when movement stutters.** Where helpful, animate transforms or opacity and profile the browser. Defer heavy rendering until it is useful and stop offscreen loops when practical. Clean up observers, animation frames, resize listeners, and media handlers when a route or component unmounts. [Browser animation performance guide](https://web.dev/articles/animations-guide)

## Fallbacks for expensive effects

Decide on a still image, CSS composition, or static content before implementing a heavy scene. Ensure the main content and action are available while media loads, when a renderer fails, and when motion is reduced. Start heavier effects after the main experience is usable, and test on a narrow device profile. If using video, use an appropriate poster and captions or controls when the content calls for them. If 3D is the product, give a useful message or alternative view when the browser cannot render it.

For example, a landing page for a woodworking workshop can use a still photograph as its opening image and layer in subtle depth only for suitable devices. The workshop name, schedule, and booking path are available during loading and in the still version. Test the booking path with animation active and reduced.

Finish with the relevant checks in the [browser review guide](browser-review.md).
