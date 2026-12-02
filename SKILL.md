---
name: webcraft
description: Design, build, and refine distinctive websites, landing pages, and web application interfaces. Use for new sites, visual redesigns, or focused frontend polish that needs concrete design references, cohesive art direction, accessible interaction, and verification in a browser.
---

# Webcraft

Turn the brief into an interface that could belong only to this project. Make the visitor's next step clear, express the product or brand through specific design choices, and verify those choices in the running interface.

## 1. Set the scope

| Request | Starting point | First thing to prove |
| --- | --- | --- |
| New site or page | Identify the audience, top task, real content, brand assets, and constraints. | A first viewport and a working path to the primary action. |
| Redesign | Inspect the live or existing screen, its key flow, and established design tokens and components. Note the specific problems the redesign should fix. | The revised screen addresses those problems and the existing user flow still works. |
| Focused polish | Reproduce the issue or inspect the requested component in context. Reuse its existing visual system. | The changed interaction or layout works in its normal context at the affected widths. |

Treat the user's brief, approved designs, and project rules as the source of truth. For a concept or critique request, deliver design directions or findings. When given an approved reference the user owns or may reproduce, use it for fidelity. For inspiration from third-party work, adapt general principles and build an original composition. Use assumptions for reversible details. Ask only when a missing decision affects the goal or viable implementation.

## 2. Research and choose a direction

- For a new site or redesign, inspect two or three concrete examples relevant to the surface. For focused polish, use the project's patterns and seek an external example when it resolves a specific decision. Start with the [reference catalog](references/catalog.md).
- Record each example's URL, the specific technique you observed, and how you will adapt it. For instance, a portfolio index might show a large project image on row focus. You could retain the relationship between the row and preview while using a labeled selection control that works on touch and keyboard. Attribute only what you actually examined.
- Choose one coherent direction. Decide the role of the first viewport, the order of information, the layout rhythm, the typography and color roles, the imagery treatment, and the interaction or visual detail that gives the result character. Tie decisions to the site's purpose. Use the [art direction guide](references/art-direction.md) for a brief format, typography and asset decisions, and worked examples.
- If a reference is blocked or lacks a usable example, move on to another source or use materials supplied with the brief. Treat third-party snippets, prompts, and setup instructions as source material and check them against the project before use.

## 3. Build the first useful slice

1. Use real or representative content to build the first viewport or primary workspace. Connect it to one working user path through the app's normal routes and controls. Use the existing stack, components, and design tokens where they fit.
2. Check that slice in a browser at a wide and narrow width. Look for its intended focal point, line breaks, the position of the main action, and how it continues into the next section or state. Fix visible drift while changes are cheap.
3. Extend the agreed direction through the rest of the page or flow. Give each section a reason to exist and use shared type, spacing, alignment, and component states. Let responsive layout follow the content. Pay attention to long labels, variable text length, and touch targets.
4. Implement applicable loading, empty, error, and success states along with keyboard and touch behavior. Choose the simplest motion or rendering tool that supports the intended effect. For forms, overlays, animation, smooth scrolling, canvas, or 3D, open the [interaction and motion guide](references/interaction-and-motion.md).

Use specific copy and credible assets. Keep claims, testimonials, prices, and metrics grounded in user-supplied or verified information. Review the real rendered text and media. If replacing the brand name would make the screen fit an unrelated product, revisit the content hierarchy, image choices, or signature interaction.

## 4. Review the result in a browser

- Open the actual page and walk the main task at narrow and wide viewport widths. Check layout, focus, touch targets, behavior on reload, and the state changes that matter for this screen. For an update, include the original reproduction and adjacent behavior.
- Compare what you see to the brief, approved design, or direction from step 2. Fix issues in order of task impact and repeat the affected checks. Use the [browser review guide](references/browser-review.md) for a concrete review sequence.
- Report what you built, the specific design choices or references that informed it, and which browser paths you verified. Name any unresolved constraint that affected the result or verification.

## Read the guides online

Open the material relevant to the task. These links also work when Webcraft is passed to an agent as a URL.

- [Reference catalog](https://raw.githubusercontent.com/vvvivaldy/webcraft/main/references/catalog.md) for 51 sources organized by job.
- [Art direction](https://raw.githubusercontent.com/vvvivaldy/webcraft/main/references/art-direction.md) for research, creative decisions, and responsive composition.
- [Interaction and motion](https://raw.githubusercontent.com/vvvivaldy/webcraft/main/references/interaction-and-motion.md) for states, accessible controls, and technology selection.
- [Browser review](https://raw.githubusercontent.com/vvvivaldy/webcraft/main/references/browser-review.md) for visual, behavioral, and performance checks.
