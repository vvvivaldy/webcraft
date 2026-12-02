# Art direction

Use this guide for a new visual direction or a substantial redesign. For a focused change, choose the section that addresses the issue and keep the existing design system as your starting point.

## Extract principles from references

Choose references by the design problem. A landing page might use one example for a product-led opening and another for how proof appears. A dashboard might use real screens for filter layout, row density, and empty states. When a reference includes a `DESIGN.md`, compare its notes with the actual page or screenshots. Open the specific example or flow and record its URL.

For each reference, write three short notes.

| Note | What to capture |
| --- | --- |
| Observed | Name a specific structure, visual relationship, or interaction that you saw. |
| Useful here | Explain how it helps the audience understand, trust, or act. |
| Adaptation | Explain what the technique becomes with this project's content, brand, and constraints. |

For a reference with a split viewport, measure how the headline, imagery, and call to action share the available space. For movement, observe the trigger, feedback, and resting state. For a complex product interface, follow a task far enough to see the defaults and recovery states. Distinguish your own interpretation from what is visible.

## Define the direction in a small brief

Write the brief in planning notes when it helps the task. Reuse an existing design brief if the project already has one.

| Decision | Question to answer |
| --- | --- |
| Audience and task | Who is here, what do they need, and which action or information comes first? |
| Content sequence | Which sections or states earn their place, and what question does each answer? |
| First viewport | Where does the eye land, what identifies the product, and how does the next step read? |
| Visual system | What layout, type roles, color roles, spacing, and asset treatment make the page coherent? |
| Signature detail | What one treatment could make the experience recognizable, and does it serve the product? |
| Small screens | What reorders, crops, wraps, collapses, or simplifies when space is tight? |

Anchor the direction in something the project actually offers. For example, “a gallery that feels like a studio visit” can translate into large piece photography with numbered captions and an understated booking path. “Premium, modern, clean” leaves typography, imagery, hierarchy, and interaction undecided.

### Adjust the direction to the surface

| Surface | A good focal point | Evidence it works |
| --- | --- | --- |
| Marketing or landing page | A clear offer paired with a meaningful product image, demo, or example. | A visitor can identify the product, understand the benefit, and take the main action. |
| Portfolio or editorial page | A lead story or a representative body of work with an intentional reading order. | The work is recognizable, browsing has a clear path, and the page holds together below the opening. |
| Product UI or dashboard | The next task, decision, or status users need in their workflow. | Key data, controls, and status are useful at realistic density and with keyboard and touch. |
| Existing page or focused fix | The element or flow the user asked to improve. | The issue is resolved and the change looks at home among nearby components. |

## Shape the composition

- **Hierarchy.** Give the first viewport an intentional reading order. On a landing page, pair a concrete offer with a visible next action. In a workspace, show the user's tools, information, or next task early. Keep heading levels meaningful in the DOM.
- **Section rhythm.** Map each section to a user question. Choose the simplest structure that fits the content. Use a table for comparison, a list for scanning, a full-width feature for a defining visual, or cards when genuinely independent items need boundaries. Vary density and scale while repeating common edges, spacing, and type roles.
- **Typography.** Choose roles for display, headings, body, labels, and data. Tune width and line height against real content. Check glyphs and fallbacks in the site's language, including diacritics, Cyrillic, or non-Latin scripts where relevant. Check long labels, numbers, and headings early. Use tabular numerals where aligned values improve comparison.
- **Color and surfaces.** Give colors roles such as background, surface, text, muted text, border, accent, and semantic feedback. Check contrast in each pairing, especially small type, text over photography, and focus states. Use a shared treatment for related controls and their states.
- **Responsive composition.** Pick layout changes where the content begins to crowd. Reorder media and copy by meaning, preserve important image crops, and inspect what happens with larger text. Keep the primary action and useful navigation easy to reach. Use consistent gutters at narrow widths. Retain the task when collapsing a sidebar or data-heavy arrangement.

## Plan assets and copy

- Start from the user's approved imagery, brand assets, product evidence, and data. When suitable assets are missing, use licensed imagery, create original work where available, or record the placeholder as such. Brief new photography or illustration around the subject, environment, visual treatment, aspect ratio, and space the layout needs. Confirm usage terms for external code, fonts, and assets.
- Specify each important image's purpose, crop or focal point, approximate rendered size, and narrow-screen treatment. Reserve its space so it can load without moving controls. Provide useful alt text for informative images, and mark presentation-only images as decorative.
- Keep interface text and controls as live content. A poster, product packaging, or logo may have intentional text inside the asset. A navigation bar, input, and primary action need to remain usable HTML or equivalent accessible UI.
- Write copy around the tasks, outcomes, and known facts. Replace empty slogans with details a visitor can act on. Remove decorative copy and repetition before reducing font size. Keep invented claims and endorsements out of production content.

## Diagnose generic results

| What you see | Revision to try |
| --- | --- |
| The hero could introduce several unrelated products. | Name the product and its outcome. Show a telling detail such as the object, the interface in use, or a finished result. |
| Every section is a heading over three identical cards. | Give each section a job. Compare features in a table, show a process as a sequence, and give unique proof room to breathe. |
| Several accents, effects, and headings compete for attention. | Pick a primary focal point. Lower surrounding contrast or density and reserve the strongest treatment for the core message or action. |
| The mobile view looks like squeezed desktop columns. | Reorder by task, choose a narrow crop or a new layout, and test that controls and reading order still make sense. |
| Stock imagery introduces a style the rest of the site cannot carry. | Define a repeatable treatment for subject, lighting, crop, or image placement and choose assets accordingly. |

## Worked examples

**Ceramics studio.** A reference uses a large, tightly cropped object with a small material caption. Reuse the image-to-caption relationship with the studio's own piece and clay name. Put “Book a workshop” next to the first useful session information. On a phone, place the action before the long image sequence and check that course titles wrap naturally.

**Operations dashboard.** An example keeps filters next to the table and puts row actions at the end of each record. Adapt that grouping to the team's real columns, and distinguish the active filter from the result count. Keep identifiers, critical status, and the primary action visible on narrow screens. Use loading, empty, and recovery states as part of the layout, with realistic sample data for visual checks when production data is unavailable.

Draw on the project's existing system and the [reference catalog](catalog.md) when you need relevant examples.
