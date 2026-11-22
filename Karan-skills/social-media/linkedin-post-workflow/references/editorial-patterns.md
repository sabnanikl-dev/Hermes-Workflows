# Editorial patterns and source anchors

Examples illustrate voice and reasoning; do not repeat them as boilerplate. Project evidence and publishing state remain in their project files.

## Voice calibration

Use the examples below and Karan's actual corrections to calibrate edits, not as reusable boilerplate. Match a trait to observable language and its boundary:

| Trait | Means | Does not mean | Existing anchor |
|---|---|---|---|
| Personal and concrete | Start with lived use and a recognizable setting | Generic AI predictions or manufactured vulnerability | Concrete opening |
| Strategic | Explain a choice, its purpose and its tradeoff | Abstract consulting language or an agent roster as the thesis | Personal thesis; honest tradeoff |
| Accessible | Translate a mechanism into something a novice can use | Strip necessary qualifiers or publish another obvious concept primer | Feature translated into value; purpose-based distinction |
| Responsible | State what Karan controls and remains accountable for | Claim guaranteed safety, perfect memory or universal superiority | Honest tradeoff; clear conclusion |

For enthusiasm, use specific excitement supported by Karan's own wording; do not manufacture an emotional quote to fill the profile. Attach future approved examples to the matching trait rather than adding an incident-specific rule. Keep accepted-copy evidence separate from performance evidence. During a revision, name the clarity, fidelity or usefulness problem internally; if there is none, leave the line alone.

## Effective patterns

**Concrete opening**
> My AI assistant lives in a Telegram conversation. But I care just as much about what happens behind that conversation.

A familiar experience with a reason to keep reading. Avoid unearned “This changed everything” claims.

**Personal thesis**
> For me, it’s the ability to shape the system around how I work.

Develop with project context, reusable instructions, review standards and approval boundaries. Explain the benefit, not merely a preference for open source.

**A feature translated into value**
> When we figure out a useful process, we can save it as a reusable skill instead of starting over in the next conversation.

A saved procedure is context for future work, not model retraining or guaranteed perfect memory.

**Purpose-based distinction**
> A project repository holds the work. The second brain connects the knowledge around that work.

When differentiating two of Karan's own systems (e.g. project repository vs. second brain), distinguish by purpose — deliver this project vs. carry learning forward — and acknowledge honest overlap rather than claiming a technology-exclusive boundary.

**Honest tradeoff**
> Running the agent on my computer also doesn’t mean everything stays local: cloud models still receive the context sent to them.

Connect privacy to specific data/access decisions and acknowledge maintenance. Do not claim self-hosting is universally safer.

**Clear conclusion**
> For me, a personal AI assistant should fit how I work—and let me decide what it can access, what it should remember, and when it needs to ask first.

Joins personalization, privacy and control in language a novice understands.

## Hook-and-transformation images

Use this composition when the story is translating ambiguous business needs into software:

1. Lead with a curiosity gap grounded in the human's actual role. A usable pattern is **AI capability + the business understanding it cannot supply by itself**. Avoid abstract titles that merely name the topic.
2. Make the transformation visible without requiring the reader to study a diagram. Place a disorderly requirements collage beside a polished, substantial app view; use one short bridge identifying the human's contribution. Reserve the detailed rule explanation for the caption.
3. Give the collage plausible intellectual complexity: questions about decision authority, overlapping roles, incomplete inputs, exceptions and cross-platform consistency. Use crossed-out assumptions, differing handwriting sizes, rotated layers, colored sticky notes and a few scribbled connectors. These are illustrative questions, not invented client quotations or claims that every pictured behavior has shipped.
4. Keep a few questions readable at feed size and let secondary notes act as texture. Do not make every scrap mandatory reading or shrink the headline to accommodate the collage. Keep app screens visually calm to preserve the contrast.
5. Distinguish creative intensity from deception. Strong hooks, scale and visual tension are useful; fabricated results, false screenshots and unsupported dramatic claims are not.

Avoid a technically correct but visually unrewarding payoff, such as an empty screen or a minor data-handling distinction, unless that distinction itself supplies a compelling story. When the user requests more mess, increase layered complexity on the input side rather than redesigning the accepted headline and product.

## Captions that explain the process behind the transformation

Use when the image promises messy business inputs becoming polished software:

1. Carry the accepted hook into the opening, then identify the client product by function and development stage. Do not reopen the visual direction while editing copy.
2. Describe the actual input mess: conversations, follow-up answers, files and changing decisions. Select a few consequential questions about authority, incomplete information or conflicting roles; do not invent a client conversation.
3. Explain how ambiguity is resolved before implementation. Preserve original answers, distinguish confirmed decisions from unanswered questions, and return conflicts for clarification rather than letting a coding agent choose business policy.
4. Translate the documented planning sequence into ordinary language: review behavior with mockups; decide where data and rules live; define what each component receives and returns; build one demonstrable end-to-end feature at a time. Avoid presenting gate names or method signatures as the reader's takeaway.
5. Explain implementation and independent evaluation briefly. Keep distinct reviewer responsibilities accurate, but introduce tool names only after the reader understands their jobs.
6. Include one verified correction as evidence that checking has substance. State what was wrong, how it was corrected and that it was rechecked; do not turn the whole caption back into a bug report.
7. End with what Karan can show the client and what he remains responsible for accepting. Preserve the difference between AI helping build software and explicit application code enforcing business rules.

Write a narrative, not a numbered procedure in the public caption. Let concrete practices establish differentiation; avoid unsupported uniqueness, efficiency or outcome claims. Save the complete replacement as a new candidate with its character count and media pairing, keeping internal evidence notes outside the copy-ready text.

## Failure modes

- **Résumé disguised as a post:** listing projects/frameworks without a useful lesson. Select one workflow and explain a transferable decision.
- **Abstract enterprise analogy:** “You don’t need an enterprise IT department to ask where your data goes” needed explanation. State directly what the individual should understand/control. Enterprise governance can supply practical questions, but should not obscure the point.
- **False feature exclusivity:** do not claim only Hermes remembers things, uses tools or works in the background. Check competitors; differentiate flexibility and tradeoffs.
- **Manufactured proof:** a realistic-looking fake Telegram exchange remains illustrative. Prefer actual media and label mockups. Never infer achieved metrics from a simulated exchange.
- **Confusing intent with results:** a clip ending with “I’ll merge it” shows intent after approval, not a verified merge. Limit the description to what footage establishes unless additional evidence exists.
- **Revision drift:** do not let a requested security paragraph erase the customization thesis Karan liked. Preserve accepted parts and edit the targeted portion.
- **Agent without a home:** describing a specialist agent (e.g. Karan's DevOps engineer) through its permissions alone left readers unclear on what it is, and centering the tool (OpenRig) instead was also rejected. Karan wants the storyline to be the real project being built (e.g. "how I'm using OpenRig to build Lead Distro"): the project and its delivery flow lead, the tool is the how, and individual agents appear as members of that flow. Ground in the repo's conventions/PR history. One storyline per post; cut side agents that dilute it. Describe a client-owned product by function ("a territory-planning tool for their field sales team") and name it only with confirmed client permission. For OpenRig/team posts, Karan wants the team itself (seat locations, jobs, communication channels, task flow, approvals) — not the product's slice plan or build progress. Ground in `~/.openrig/specs/*/CULTURE.md`, rig specs and hosts.yaml. Split a long team post into parts (part one: seats + task flow; later: communication channels, culture-file rules, co-orchestrator/rigger) rather than cramming; state the part framing in the caption.
- **Recreating a tool's UI:** for the IMAGE of an OpenRig post Karan wants the real TUI look, not a hand-drawn dashboard. Run the actual renderer in demo mode with a fixture of his team. Recipe: mirror `@openrig/cli` layout in scratch (`pkg/tui/dist` copied; `pkg/daemon`, `pkg/dist`, `pkg/node_modules` symlinked — tui imports `../../daemon`); replace `tui/dist/demo-data.js` with his seats (hosts[0] is treated as local, so swap host order to render the second machine's seat table); set `effort`/`effortSource` on agents so CFG EFF isn't `?`; launch `OPENRIG_REDUCED_MOTION=1 node tui/dist/main.js --demo` in tmux at 162 cols (narrower truncates SEAT/ACTIONS); Down Down Enter into the rig; `tmux capture-pane -p -e`; convert SGR truecolor to HTML spans (`post06-tui-ansi2html.py` + `post06-tui-template.html` in the linkedin-review project dir); crop the 33-col explorer sidebar; render 4:5 at DSF 2. Label as a real TUI rendering with sample task names.
- **Example crowding the takeaway:** when the concrete example needs more explanation than the lesson it proves, compress it to its supporting role (what was researched, tried, learned) and let the central benefit lead. A post that spends more words explaining the example than the takeaway becomes a post about the example.

## Series angles to adapt

- Personalized assistant via messaging: useful context and tools behind a familiar interface.
- Project brief: what the AI must not guess; give readers a usable brief.
- Where not to use AI: predictable automation versus interpretation.
- Claude Code builds/Codex reviews: separate creation from checking, with tests and human acceptance.
- Skills: make corrections reusable and inspectable.
- Profiles: responsibilities, context and permissions rather than a theatrical AI org chart.
- Product case study: business requirements through small testable features; label unfinished work.
- Build-versus-adopt retrospective: retrieve the actual reason for a switch rather than inventing frustration, failure or superiority.

## Bounded continuity locators

Existing workspace: `/Users/creator/projects/consultancy/linkedin-review-2026-10-24/`.

Resuming mid-series: the latest candidate is the highest `-vN` suffix for that post number (`linkedin-post-0N-*-vN.txt` + `linkedin-post-0N-review-note-vN.md`); the review note's Status line and Open section carry the pending decisions. Read those two files first, then the plan.

Read only relevant exact artifacts:
- `linkedin-series-plan.md`: proposed series, not a current publishing ledger.
- `linkedin-post-01-video-draft.txt`: approved caption/voice example.
- `linkedin-post-01-verified.json`: publication verification locator.
- `client-product-evidence.md`, `agentic-portfolio-evidence.md`, `lead-distro-delivery-evidence.md`: dated evidence audits, not current runtime truth.

Source paths/private evidence URLs are internal, not public copy. If artifacts move, retrieve their current canonical owner instead of turning this reference into a stale status tracker.
