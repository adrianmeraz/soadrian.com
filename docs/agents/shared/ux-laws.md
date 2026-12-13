<!-- Managed by engineering-standards (source: standards/ux-laws.md, sha256: 45487b8e615a).
     Do not edit this copy directly; edit upstream and run sync_standards.py. -->

# UX Laws & Multi-Viewport Audit for Web UI Changes

Distilled from https://lawsofux.com/ and applied to every change to web UI templates, stylesheets, client scripts, or server code that changes what a page displays.

## Feedback and State

- **Doherty Threshold.** Respond to a click within `400 ms`. Show a busy state immediately, not after the network reply arrives. Longer work needs visible progress text or a spinner and a clear final outcome.
- **Von Restorff Effect.** A control that is off or busy must look clearly different from live controls. Opacity alone is not enough. Drop its filled primary color, switch to a dashed border and muted text, use `cursor: progress` while working and `cursor: not-allowed` when permanently disabled, and set `disabled` plus `aria-busy="true"` while working. Never leave a filled primary color on an unclickable button.
- **Law of Proximity / Common Region.** Show action progress and outcome right next to the control that triggered it, inside the same card or banner, in addition to any page-level toast. Do not force the user's eye to travel across the screen to see whether an action succeeded or failed.
- **Zeigarnik Effect / Goal-Gradient Effect.** Unfinished work stays on the user's mind. State what is running, what happens next, and when it finishes. Show step progress for multi-step jobs.
- **Peak-End Rule.** Finish every action with a clear result (done, failed and why, what to do next), never silence or a vanished spinner.
- **Flow.** Do not interrupt active typing, reading, or running work with unexpected modals, input resets, or layout jumps. Keep button labels and dimensions stable while busy so control rows do not shift.
- **Skeletons on first load only.** Show shape-matched skeleton placeholders mirroring the eventual cards, rows, or preview blocks while a panel has no data yet so initial loading is obvious and the layout does not jump. On subsequent refreshes when content is already displayed, keep existing cards and rows visible and show the busy state on the Refresh control (and an inline status if needed). Never wipe rendered content back to skeletons.

## Choices and Content

- **Hick's Law / Choice Overload.** Fewer, clearer options. One primary action per card, view, or banner. Tuck rare or advanced actions into a menu, secondary controls, or `<details>`.
- **Miller's Law / Chunking / Working Memory.** Group related facts into short labelled chunks. Do not make the user remember a value from one view or tab on the next. Keep lists and step counts scannable.
- **Cognitive Load.** Remove anything that does not help the current task. Keep default helper descriptions concise (`<= 120` characters by default unless a complex safety or operational topic requires more).
- **Law of Prägnanz / Occam's Razor.** Prefer the simplest layout and explanation that works.
- **Serial Position Effect.** Put the most important items first and last in a list or toolbar, with destructive or secondary controls clearly separated at the end.
- **Selective Attention.** Match visual emphasis to importance. Put status and actions where the task points, and reserve danger or warning colors for genuine alerts and destructive actions, never routine content.

## Layout and Consistency

- **Jakob's Law / Mental Model.** Behave like standard tools people already know. A disabled button looks inert, a link looks like a link, a destructive action looks distinct from a safe one, and disclosures expand predictably. Reuse existing UI and CSS primitives before inventing new ones.
- **Law of Similarity / Uniform Connectedness.** Same kind of control, same look. Different kinds look different. Connect related items inside a shared border or container.
- **Fitts's Law.** Make interactive targets at least `36 px` tall on desktop (`>= 40 px` on phones), keep primary actions close to their inputs, and keep destructive actions separated from frequent ones.
- **Aesthetic-Usability Effect.** A tidy interface is judged easier to use. Check alignment, spacing, and clipping in real rendered screenshots.
- **Postel's Law.** Accept user input liberally (trim whitespace, normalize casing and separators), send conservatively.
- **Tesler's Law.** Some complexity cannot be removed. Absorb avoidable complexity in code rather than pushing it onto the user.
- **Paradox of the Active User.** Users do not read manuals. Put concise hints directly in the control label, placeholder, hint text, or inline status line at the point of use.

## Key/Value Data and Pretty Printing

- **Structured rows over prose walls.** Never pack three or more key/value metrics or metadata fields into a single punctuation-separated prose line. Render them as labelled structured rows (such as `<dl class="fact-list">` with `<dt>` body-font labels and `<dd>` values, or a structured key/value table).
- **Monospace values, body-font labels and prose.** Put exact, scannable, comparable, or copyable values (numbers, latencies, counts, timestamps, clock windows, IPs, hostnames, IDs, flags, paths, fingerprints, policies) in monospace (`var(--mono)` / `.mono-value`). Keep labels (`<dt>`, `<th>`), explanations, and guidance in the body font. Never wrap prose paragraphs in monospace.
- **Match the scope of the surface.** A single-item card or dialog shows facts for that item, not repeated global summaries or boilerplate.
- **Wrap instead of truncating.** Every fact row, chip, and control must stack or wrap cleanly at `390 px` with `overflow-wrap: anywhere` and zero horizontal scrolling.

## Mandatory Multi-Viewport Audit Checklist

Before reporting any UI or CSS change as done:

1. Verify every action gives feedback within `400 ms` with an inline end state right beside the triggering control.
2. Verify busy and disabled controls look visibly inert (`disabled`, `aria-busy`, no filled primary color, dashed border, muted text, `cursor: progress` while working and `cursor: not-allowed` when permanently disabled) and expose status to assistive tech (`aria-live`).
3. Verify each surface has one clear primary action and dense key/value metrics use structured rows with monospace values and body-font labels.
4. Run programmatic element-level geometry checks in headless Chromium across all four viewport classes (covering active, muted/inactive, disabled, and open popover/disclosure states):
   - **Widescreen desktop:** `1920×940`, `1440×900`
   - **Normal laptop:** `1366×768`, `1280×720`
   - **Split-screen / half-laptop:** `820×840`, `720×840`, `640×840`
   - **Phone:** `390×844`
   Assert:
   - zero console errors and zero uncaught page errors
   - zero horizontal overflow (`documentElement.scrollWidth <= clientWidth`) and zero dialog, topbar, card, or rail overflow
   - zero button/label text or child bleed outside border boxes (`scrollWidth <= clientWidth + 2` and child rects within button bounds)
   - equal-width control rows without orphan wrapping and zero overlapping visible interactive controls
   - interactive target heights `>= 36 px` (`>= 40 px` on `390 px` phone)
   - unclipped popovers, disclosures, cards, and previews
5. Open and visually inspect captured screenshots across representative widths (widescreen/laptop, split-screen, and `390 px` phone), and report which states were verified by screenshot versus assertions.
