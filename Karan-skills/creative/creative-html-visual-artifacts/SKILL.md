---
name: creative-html-visual-artifacts
description: "Use when producing browser-rendered visual artifacts: HTML mockups, diagrams, Excalidraw, p5.js/pretext sketches, DESIGN.md tokens, popular design-system recreations, and one-off visual prototypes."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [creative, html, diagrams, prototype, p5js, excalidraw, design]
    related_skills: [claude-design, local-web-preview]
---

# Creative HTML / Visual Artifacts

## Overview
This umbrella covers browser-rendered creative artifacts and design prototypes. Use it for one-off HTML reports, landing pages, visual diagrams, design tokens, Excalidraw JSON, p5.js/pretext sketches, and design-system-inspired mockups.

## When to Use
- Generate architecture/cloud/infra diagrams as HTML/SVG.
- Build throwaway or polished HTML mockups, reports, decks, or prototype pages.
- Produce Excalidraw-style diagrams or hand-drawn visual systems.
- Write p5.js or pretext generative/typographic sketches.
- Create or validate DESIGN.md token specs.
- Borrow patterns from known web design systems.

## Subworkflows

### Diagrams and Excalidraw
Start from the message's architecture/flow, choose the representation (SVG/HTML vs Excalidraw JSON), and verify the artifact renders locally.

For HTML/SVG node-and-edge diagrams (flows, knowledge graphs):
- Derive edge endpoints and label positions from live card geometry, not hand-guessed coordinates — read each node and label box with `getBoundingClientRect()` via JS, start/end lines a few pixels outside the measured card edges, and place edge labels in verified empty gaps between cards. Guessed coordinates drift from rendered positions, producing arrows that stop short of cards and labels overlapping card text.
- Run an independent vision QA pass over the rendered screenshot with concrete checklist questions (headline clipping, card containment and overlap, arrow-to-card contact, label placement, footer visibility), fix, and re-capture until clean. If the built-in vision tool errors out (e.g. routed to a non-multimodal model), fall back to the `openrouter-image-analysis` skill's OpenRouter vision call — write the QA script to a file and run it via terminal so base64 image payloads don't hit stdout caps.
- Export at 2x `deviceScaleFactor` for crisp feed-size images, hash-verify the saved copy against the capture, and keep the editable source next to the final asset so later edits don't rebuild from scratch.
- When badges/chips straddle a window's border (e.g. layer labels on a mock app window), attach them to a positioned wrapper around the window — `overflow:hidden` on the window clips anything placed inside it at negative offsets. Before screenshotting a fixed-size canvas, assert `scrollHeight == clientHeight` so added sections don't silently push content out of frame.

### HTML mockups and reports
Make complete standalone files with inline CSS/JS unless the user asks for a framework. Use `local-web-preview` for realistic rendering and screenshot verification.

For research/report artifacts synthesized from repo dives, NotebookLM, or subagent findings:
1. Build a real standalone `.html` file with navigable sections, executive summary, evidence/caveats, and concrete next actions — not just prose dumped into HTML.
2. For meeting briefs, make dense opening pages scannable: use a numbered workflow diagram for process, first-version/later panels for scope, and decision cards with note space for discussion. Avoid turning approved prose into another unbroken column. Scope layout-only changes to the requested pages, preserve source wording, and verify untouched PDF pages by pixel comparison when practical. Karan prefers visual grouping over walls of text in meeting materials.
3. Verify the file exists and contains the required sections before previewing. Serve the containing directory with a temporary local HTTP server and open `http://127.0.0.1:<port>/<file>` rather than relying on `file://`.
4. Run visual QA with a screenshot/browser vision pass for layout, legibility, cards/tables/diagrams, and responsive plausibility.
5. Check the browser console for JavaScript/render errors. For paginated HTML-to-PDF reports, inspect the actual PDF, not only screen screenshots: screen `min-height` can expand and hide print clipping. Under print media, assert each page's `scrollHeight <= clientHeight` and the last content block ends above its footer; then verify PDF page count and render all pages for a visual pass. Temporarily make sticky navigation static when taking section screenshots so it does not overlay later sections. Check decorative-font digits and punctuation at full size; demo fonts can replace a hyphen with a watermark glyph. Use a system-font span or rephrase the affected heading, then re-render.
6. For high-stakes operational plans, use the iterative source-feedback + adversarial-review loop in `references/iterative-plan-artifact-review-loop.md`: send a compact plan summary back to source notebooks/research systems, patch the artifact, run separate adversarial reviewer lenses, patch again, then re-render/verify.
7. Stop the temporary preview server before final handoff.
8. In the final response, give the artifact path plus what was actually verified.

### Scoped visual revisions and layered collages

1. Preserve the accepted source as a versioned baseline. For a request to change one visual region, copy the source and scope new markup/CSS to that region; do not retune the approved headline, product UI, palette or caption incidentally.
2. Build deliberate disorder with positioned wrappers, rotated backing sheets, handwritten annotations, strike-throughs, sticky notes and scribbled connectors. Use stacking order to keep the finished product above decorative input layers. Separate decorative marks from semantic diagram edges; only the latter need node-to-node geometry.
3. Keep intended partial occlusion distinct from accidental text overflow. After rendering, check each sticky/card with `element.scrollHeight <= element.clientHeight`; increase its height/padding allowance or reduce local type size when wrapping pushes text outside the paper. Rotated bounding boxes alone cannot detect internal text spill.
4. Inspect both the full export and a phone-feed-sized preview. Let secondary collage text provide texture, but keep the hook, focal questions, main product and illustrative/stage labels legible. Never infer visual quality from a no-overflow assertion alone.
5. Verify preservation at the level actually checked: compare unchanged source fragments or component styles, then inspect the render. Claim pixel-identical preservation only after an image comparison passes; matching source is not proof of identical rasterization. Save editable source and final export together and deliver the image with a brief targeted-change summary.

### Engineering-aligned app walkthrough videos

When the user wants a process/app video grounded in a design document, use `references/engineering-aligned-ui-video.md`. It covers canonical-source storyboarding, honest scripted-simulation labeling, measured narration, deterministic HTML/CDP capture, efficient narrated holds, H.264/AAC encoding, chapter-overlay clipping checks, and actual encoded-media verification.

### p5.js / pretext sketches
Prefer single-file demos. Include controls only when useful. Verify in-browser rendering and animation behavior.

### Design tokens and design systems
For DESIGN.md, validate structure and token semantics. For popular design systems, copy principles, not copyrighted assets.

## Package References
Historical source skill packages were re-homed under `references/absorbed/<skill-name>/`.

## Client-facing HTML slide decks delivered over chat
Use this pattern when the user asks for a polished standalone deck/report and wants the file sent directly in Telegram or another chat channel.

1. Build a single self-contained `.html` artifact unless the user explicitly asks for a framework or repo integration.
2. Embed required brand assets and approved real photos as data URIs when practical so the file travels cleanly without a folder of dependencies.
3. Include deck controls that work without external libraries: next/previous buttons, keyboard navigation, slide count, and print CSS.
4. Use real brand tokens and known client constraints from the relevant client skill; do not invent client claims or use stock/AI imagery when the client requires real assets.
5. For diagrams, favor visually clear layperson flows over technical completeness: named nodes, one-sentence purpose text, arrows, and owner-safe language.
6. Verify structure with deterministic checks: file exists, byte size, slide count, required topic terms, embedded asset count, keyboard/print CSS presence.
7. Render via local HTTP server when possible. If browser automation is unavailable on macOS, `qlmanage -t -s 1400 -o <preview-dir> <artifact.html>` is a useful thumbnail QA fallback; inspect it with vision for clipped text, legibility, logo rendering, and obvious layout issues.
8. If QA reveals clipping, fix layout immediately before final delivery: reduce hero font/logo size, tighten gaps, or add a cover-specific CSS override rather than shipping a visually broken first slide.
9. Stop any temporary preview server before final handoff.
10. Deliver the actual file using `MEDIA:/absolute/path/to/file` and briefly state what was verified.

## Verification Checklist
- [ ] Produce a real artifact file, not just a description.
- [ ] Render it in a browser/local preview when possible.
- [ ] Check visual requirements: layout, colors, responsive behavior, and legibility.
- [ ] For standalone decks/reports, verify slide/section count, embedded assets, navigation, and print CSS.
- [ ] Preserve any source package support files under `references/absorbed/` when consolidating.
