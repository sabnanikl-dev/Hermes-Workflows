---
name: linkedin-post-workflow
description: "Use when drafting or publishing Karan's LinkedIn posts."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [linkedin, writing, personal-brand, ai, social-media, publishing]
    related_skills: [writing-humanization-and-voice-editing, treg, media-content-workflows]
---

# Karan's LinkedIn post workflow

## When to Use

Use for Karan's LinkedIn post ideas, series planning, drafts, revisions, accompanying media, approval packages and explicitly authorized publication. Also use when he asks for the next post or a retrospective about AI tools/projects. For profile/resume editing alone, use the voice-editing skill instead.

## Purpose and authority

Turn Karan's actual AI work into approachable posts that teach a novice something useful and demonstrate business judgment to recruiters, operators and potential collaborators. Deliver the post itself, not only a strategy.

This is an editorial workflow, not standing permission to publish. Drafting, liking copy, preparing media and asking to use treg do not authorize publication. Require explicit approval of the immediately preceding bounded caption/media/destination before publishing. Scheduling, tagging people, cross-posting and outreach are separate actions.

## Load the relevant supporting skills

- `writing-humanization-and-voice-editing` for drafting/editing.
- `treg` for LinkedIn account checks, capabilities, uploads, publishing and verification. It owns API mechanics and spending rules; do not duplicate them here.
- `hermes-agent` plus official documentation for Hermes feature claims; primary product sources for competitor comparisons.
- `media-content-workflows` for supplied video/audio. Creative/rendering skills only when making a visual artifact.

For an existing series, read the exact project plan and latest approved draft. Do not bulk-read vaults or treat a planning document as current publication state.

## 1. Find the reader's reason to care

Infer obvious context from the conversation and project artifacts before asking questions. Identify one real workflow/decision, one takeaway a novice can use, what the example demonstrates about Karan, and a defensible opinion with its tradeoff.

Use `templates/post-brief.md` as a lightweight aid, not a mandatory interview. Ask only about material gaps that cannot be retrieved, especially personal motivations and permission to disclose client information.

Position Karan as a business/strategy person who can take AI-assisted work through implementation. Do not imply sole handwritten authorship, model training, senior ML expertise, or ownership of upstream tools.

## 2. Choose a focused angle

Lead with a recognizable experience or problem; explain a tool's purpose before naming its architecture. Use projects as evidence, not a résumé inventory. For Karan’s work-led educational posts, derive the reader’s practical takeaway from work he has actually done. Do not add unrelated hypothetical business examples merely to make the lesson concrete; the post should teach through his demonstrated decisions and implementation. Clearly distinguish a proposed extension from completed work if an extension is requested.

A flexible structure:
1. Concrete opening grounded in actual work.
2. Specific workflow or example.
3. Why Karan chose it, in plain language.
4. Honest limitations/tradeoffs where relevant.
5. An actionable takeaway and clear personal conclusion.

Each post stands alone. Split distinct lessons into a series rather than squeezing every project into one post. Do not promise a cadence or public numbering without Karan choosing that commitment.

Apply a novelty/usefulness gate before proposing a topic. Karan considers basic explanations of skills too common and obvious to justify a standalone post. Do not default to skills primers or substitute another basic agent concept. Prefer a consequential decision, specific discovery, demonstrated result, or honest tradeoff from his work; explain familiar concepts only as needed to support that story. A skills-related story needs a distinctive practical result beyond explaining reusable instructions.

When choosing the next topic, compare a small shortlist of supported stories by reader decision, distinctive lesson, available proof, business/implementation positioning and preparation/disclosure burden. Recommend the strongest story rather than automatically advancing to the next tool in the series. Use qualitative reasons, not weighted scores or a new mandatory interview. Retrieve what changed for users or what Karan learned from source evidence; ask only for missing personal experience or motivation. Keep candidates in the project brief. If nothing passes the usefulness/evidence gate, say so rather than manufacturing a story to meet a cadence.

For a new full draft, internally compare two genuinely different openings, such as proof-first versus decision-first—not paraphrases. Identify each opening's promise, the next sentence that begins delivering it, and the body passage that supplies the payoff. Keep the substantive body fixed for an opening-only comparison; if the bridge must change, label it an opening-plus-bridge alternative. Recommend one caption without forcing Karan through a hook-selection form. Skip this comparison when the hook is already accepted or the request is a point edit.

For build/review posts, read the actual multi-agent development and risk-proportional review skills as source material. Explain the useful mechanism—separate builder and evaluator, clear judging criteria, validated feedback and proportionate review—before implementation safeguards. Introduce LLM-as-a-judge in plain language when central; do not let version binding or review infrastructure overwhelm the novice takeaway. Frame Karan's observed model strengths as personal experience, not comparative benchmarks or universal superiority. When illustrating Karan's Claude/Codex workflow, preserve the two separate Codex reviewer lanes and their different jobs: A checks correctness/security/tests; B checks requirements/scope/maintainability. Show parallel review and feedback from both rather than collapsing them into one generic reviewer. Keep this editorial representation distinct from changing operational review-tier policy.

For client-build process posts, make **how Karan turns messy requirements into usable app logic** the differentiator, not the agent roster. Tell the sequence through concrete decisions: preserve source answers, distinguish settled rules from open questions, resolve conflicts, review behavior in plain language/mockups, define system responsibilities, build small end-to-end features, independently check them, and retain human acceptance. Use only stages supported by project evidence. Keep a defect as supporting proof rather than letting it displace the process story; demonstrate the distinctive practice without claiming nobody else does it. Follow the caption recipe in `references/editorial-patterns.md`.

For assistant/tool-selection posts, keep **the ability to shape the system around how Karan works** central. Project context, reusable procedures, checking standards and approval boundaries explain personalization better than a friendly persona. Privacy and control support that benefit; do not let them replace it.

## Employer-aware post research

Optimize for earned attention from relevant professionals: lead with interesting actual work and concrete proof that makes readers curious about Karan's ability. Keep audience targeting behind the scenes. Do not name the target employer, invoke alumni ties, mirror its slogans, or turn the caption into an implicit job application unless Karan explicitly requests it. Research should guide topic selection and emphasis, not advertise whom the post is trying to impress. Preserve usefulness for readers outside the target company; avoid keyword stuffing and engagement bait.

When Karan wants to impress a particular employer or professional network, inspect current company initiatives, relevant employees' actual posts, and exact live job descriptions before selecting the story. Use `treg` for public professional LinkedIn research with its spending-approval rules. Distinguish internal hiring from client-placement roles and historical hiring posts from current vacancies. Map the signals to demonstrated project evidence, not inferred qualifications; recommend the strongest relevant audience instead of treating all recruiters alike.

Never label public employees as Karan's connections without relationship evidence. Public profile connection counts are not a connection list, follower filters are not first-degree connection filters, and a third-party warm-path service is not his network unless that linkage is established. Continue useful public research while explicitly marking this missing layer. Feeds can include reposts and incomplete history; preserve original author attribution and do not use repost time as original publication time.

Prefer a concrete implementation decision or verified finding over repeating an agent roster to match employer keywords. Preserve an existing series candidate separately when preparing a new employer-aware proposal. Keep named audience research, source receipts, spend reconciliation, and qualification gaps in the project report, outside the public caption. Do not tag, follow, contact, apply, or publish merely because the research identified a promising person or role.

For attention experiments, separate the editorial opening comparison in step 2 from live audience testing; model preferences are not audience measurements. Sequential organic posts have uncontrolled distribution, topic and timing, so label comparisons directional rather than randomized or causal. Track relevant identifiable professional engagement and attributable inbound interest ahead of generic likes; unavailable analytics remain unknown. Never infer named viewers from company-level analytics or assume silence means disinterest. Keep campaign-specific targets, checkpoints and results in project artifacts; planning does not authorize publication, monitoring, outreach or paid reads.

## 3. Write and revise in Karan's voice

- Use first-person, casual-polished language, accessible enthusiasm and concrete opinions. Calibrate against Karan's actual edits and approved examples before imported creator styles: enthusiastic means specific excitement, not inflated transformation; strategic means consequential choices, not abstract consulting language; accessible means sufficient novice context, not another basic concept primer. Preserve a line unless an edit improves clarity, factual fidelity or usefulness; stylistic difference alone is not an improvement.
- Explain unfamiliar terms briefly: a skill is reusable operating instructions; a code merge incorporates a reviewed change.
- Use short paragraphs and occasional bullets with varied sentence lengths. Avoid dramatic one-sentence paragraphs throughout.
- Prefer useful specifics over stack lists, generic AI predictions, inflated autonomy or jargon.
- Default all of Karan’s LinkedIn posts to an Alex Finn X-post-inspired editorial approach, not his YouTube thumbnail aesthetic. Lead with something concrete Karan built, tried, or discovered; express genuine personal enthusiasm or a defensible opinion; explain what it enables in conversational language; then give a useful takeaway a novice can apply. Let the project demonstrate business judgment instead of opening with abstract instruction. Adapt these broad traits in Karan’s own voice, without copying distinctive phrasing or importing Alex’s experiences, hype, revenue claims, absolute privacy claims, or unsupported autonomy claims. This is the standing default unless Karan requests another direction.
- For accompanying media, favor tangible project evidence—a readable, permission-cleared screenshot, result, or short demonstration—over a dense educational flowchart. Let the image make the project concrete, the opening create interest, and the body teach the reasoning and deliver the promised payoff. Make these components complementary, but retain repeated labels when they improve comprehension. Use diagrams when they genuinely clarify the central takeaway, not a secondary implementation detail; visibly label illustrative mockups and never present them as actual screenshots. Do not default to shocked faces, neon YouTube thumbnail treatments, or slogan-only graphics.
- Karan's standing image preferences for this series: default to portrait 4:5 (1080×1350 rendered at 2x) rather than landscape, and when the lesson is about a tool or interface, recreate the familiar desktop UI readers would see on their own computers (a real-looking app window: title bar, sidebar, editor pane, graph view, file list) instead of abstract boxes-and-arrows. When distinguishing related concepts (agent vs. second brain vs. repository), stack them as labeled layers/windows with connector arrows showing what flows between them. Keep the visible illustrative-recreation label on any recreated UI.
- Do not add emoji chains, fancy Unicode fonts, hashtag piles, forced engagement questions or “comment AI” bait by default.
- End in language a novice understands without explanation. For client-build posts, prefer a direct statement of what Karan can show the client and what he remains responsible for approving. Avoid abstract requirement-tracing language or a generic warning as the closing punchline; concrete client communication and delivery responsibility sound more natural in his voice.
- Preserve what Karan explicitly liked across revisions. When he rejects a sentence or ending, offer a concise replacement for that exact span rather than rewriting or reprinting the whole post. Do not quietly replace an accepted hook, thesis or conclusion while polishing another section. Once he accepts the replacement and moves to media, incorporate it into the canonical caption and refresh its review note and character count before preparing the image; otherwise the saved approval package can lag behind the conversation.
- Default to caption before media, but follow Karan's current editing sequence. When he says "tighten the post", deliver the tightened caption plus a short ranked list of where the next cuts would come from (biggest block first, with the one line you would defend keeping); do not bundle image choices into the same turn or send a multi-question form that stalls the edit loop. If an accepted visual reframes the story and he requests a caption rewrite, align the caption with that hook and promised payoff while leaving the accepted image unchanged. Save and character-count the new caption, and identify its exact paired image before publication; approval of an older caption does not cover a rewritten one.
- Tightening pass mechanics: strip repeated "It …" sentence starts in role/feature lists, compress a step sequence into one paragraph without dropping any step or qualifier, and re-count characters afterward. Record the before/after counts and each change in the review note so the next version can be compared.
- Client-owned products: default to anonymous-but-descriptive — "for my client, a <what-it-does> app" (a functional description taken from the repo README) — not the product name and not a bare "an app for a client". Name the product only when Karan confirms client permission in the current thread.
- Keep evidence notes, caveats about verification and publication status outside the copy-ready caption.

See `references/editorial-patterns.md` for approved patterns and common failures.

## 4. Ground the claims

Separate personal preference, documented feature, observed execution and measured outcome.

- Inspect actual project evidence. Distinguish proposed, implemented, deployed and in-development work. For a defect-led story, read the recorded finding and fix/recheck before simplifying it, and preserve the failure's direction: blocking an authorized action is not allowing unauthorized access. Do not inflate a development finding into a breach or production incident.
- Check current primary sources for product comparisons. Do not describe competitors as chat-only if they have tools, memory and background work. Explain personal fit rather than inventing head-to-head testing or universal superiority.
- Do not invent savings, revenue, engagement, adoption, security guarantees or perfect memory.
- Saving a skill means reusable context, not model retraining. Distinguish AI-assisted development from AI making decisions inside the application.
- For sovereignty/privacy, distinguish agent hosting, data storage/processing, model providers receiving context, account access and action authorization. Self-hosted/open-source does not automatically mean private, secure, compliant or entirely local. Messaging services remain part of the data path.
- Describe approval requirements as an operating policy unless technical enforcement is separately established. Do not imply a foolproof guarantee.

## 5. Select and inspect media

Prefer a real screenshot or short recording of useful work over a fabricated exchange. Before offering a "real screenshot" option for a running system (OpenRig dashboard/TUI, n8n, etc.), check it is actually up (`rig status`, service health) so the option is real rather than one Karan must first bring online. A request → evidence/result → human decision sequence is often stronger than an architecture diagram.

Keep self-referential production/provenance copy off Karan's LinkedIn images: no “real terminal screens,” “actual screenshots,” “no recreated UI,” or similar authenticity footers. The graphic should explain the subject, not narrate how it was produced. Keep provenance in the review note; disclose a staged demonstration in the accompanying caption when needed so the image stays clean without implying production evidence. This does not remove required illustrative labels from genuinely recreated UI.

For OpenRig agent-to-agent messaging visuals, Karan explicitly prefers actual terminal screenshots over generated or recreated screens. Show the real sender tool call and recipient envelope; crop/redact without rewriting their contents. If live capture is blocked, report the blocker and seek scoped startup/demo approval rather than substituting a mockup. A screenshot of generated terminal text is still a recreation, not evidence of a real exchange. For an approved isolated demo, `rig daemon start --no-kernel` avoids starting the kernel; verify existing product teams stay stopped. When native screen capture is blocked, the actual OpenRig web terminal is a valid screenshot source: if authorized within the local demo scope, temporarily enable `ui.enabled` on a verified loopback-only daemon, attach to the real terminal through its UI, and restore the prior setting afterward. Capture immediately once the command and received envelope are visible: Codex may collapse earlier tool calls after a new turn. Preserve each original under a unique durable filename before the browser helper overwrites its screenshot path. Do not guess Codex transcript shortcuts across versions; inspect its shortcut help. Stop only the demo seats and daemon started for the capture, read back cleanup, and label staged demonstrations explicitly.

Inspect supplied media yourself before describing or uploading it. For video, check duration, dimensions, audio streams and frames across the clip; inspect readable full-resolution frames, not only a tiny contact sheet. Inspect/transcribe relevant audio when present. A recording of an agent claiming success is not independent proof of that operation.

Review for client branding/names, private messages, identifiers, navigation/location indicators, notifications, credentials, internal URLs, PR/branch references and synthetic QA content. Inspect visible formulas, thresholds, scoring weights, vendor names and operational rules too: fictional names do not make the surrounding business logic public-cleared. Surface material exposure before approval. Offer scoped cropping/redaction, preserve the source and verify the derivative. If redaction would erase the useful product view, recommend a sanitized capture or visibly labeled illustrative recreation instead of a heavily blurred screenshot. Do not promise comprehensive privacy clearance from sparse sampling.

If a mockup is requested, visibly label it illustrative; never pass it off as a real captured exchange. A rejected mockup is not the selected attachment.

For feed images, pass an **attention gate before rendering**: name the curiosity, tension or surprising transformation that earns a stop. Karan prefers provocative, clickbait-style packaging with an honest payoff over dry consulting slides. Use a short defensible hook, strong contrast and tangible product imagery; let the caption explain the mechanics. Do not confuse this preference with permission to fabricate client quotes, results, incidents or performance claims. Align the revised hook/direction before investing in another polished render.

For client-build visuals, keep **capturing business requirements and translating them into usable app logic** as the thesis, but do not default to numbered requirement → logic → screen panels. Build in this order:
1. Ground the story in governing project sources. If a specific rule is visible, read its requirement, approval record, implementation and focused test; distinguish source inspection from executing tests. Reconcile preserved draft headers against the approval ledger.
2. Choose a hook that creates curiosity about Karan's role between client conversations and AI-written code. Prefer a visible messy-input → usable-software transformation over a low-stakes correctness example that needs a tutorial to become interesting.
3. Contrast genuinely tangled requirements with a polished dominant app view: layered pages, sticky notes, crossed-out assumptions, margin questions, role conflicts and branching sketches on the input side; a clean desktop view and optional phone on the output side. Karan prefers the notes to look like a complex working session, not a tidy three-item checklist. Keep the headline and product readable; complexity belongs in the input texture, not the whole composition.
4. Label recreated notes and interfaces as illustrative, not photographed client records or quotations. Use fictional records and omit sensitive business rules. Direction approval neither clears a particular disclosure nor authorizes publication.
5. Once the direction is accepted, render the local draft and attach it rather than repeating the concept discussion. Preserve accepted caption/headline/app elements during targeted revisions; change only the requested region. Keep provenance and approval state in the project artifact and hand off the revised image with a short change summary.

See `references/editorial-patterns.md` for the hook-and-transformation composition pattern.

For a defect-led product post, consider a product-and-finding composition: one dominant readable app view, a mobile view only when useful, and one short editorial card explaining the verified defect and recheck. Keep that card visually distinct from the captured UI; it is a summary, not a fabricated reviewer quote or test result. A historical product screenshot illustrates the application but does not itself prove the fix. Carry the development-stage qualifier into the image. Use audience research to explain why the concept is relevant, not to predict named people's attention, and keep employer branding out unless explicitly requested. Present an unselected direction as a recommendation, not an established user preference.

For educational process graphics, make illustrations explain the mechanism rather than decorate a list of cards: show a sample screen for product, connected parts for architecture, inputs/responsibilities/outputs for program design, and cross-layer features for slices. Use plain-language captions so readers need not decipher the diagram's smaller labels. Show orchestration boundaries accurately: when n8n executes integrations, place its read/check/write node groups inside an n8n workflow container rather than showing n8n as a peer stage between external services. Distinguish external storage/services and downstream consumers from the nodes that access them. Check at phone-feed size, and keep details reserved for a later post out of both the graphic and caption. If the graphic is hard to read or understand, reduce its scope to one demonstrated decision with large labels; do not keep shrinking text to fit the whole architecture, safeguards, and development process. Let the caption supply the surrounding detail. Render/no-overflow checks alone do not establish readability. When Karan requests Stop Slop, apply the voice-editing skill's source-based pass to graphic copy as well as the caption; retain useful labels and factual qualifiers rather than mechanically stripping them.

Store final media durably in the project folder rather than only in expiring chat cache. Verify the copy/transformation. For generated diagrams, keep the editable source file (e.g. HTML/SVG) next to the exported image so approval-cycle edits don't rebuild from scratch, export at 2x scale for crisp feed rendering, and verify the saved asset hash-matches the capture. Rendering pitfalls: the browser tool blocks `file://` URLs, so serve the HTML from the project dir with a background `python3 -m http.server` on 127.0.0.1 and kill it after; with `Emulation.setDeviceMetricsOverride(deviceScaleFactor=2)`, capture with clip `scale=1` (scale=2 compounds to 4x); after the first render, measure the gap between the last content block and the footer in the DOM and scale fonts/padding up to fill dead space rather than shipping a half-empty 4:5 canvas. Do not upload media merely to test capability during draft-only work.

## 6. Prepare the exact approval package

Before packaging a new full draft, run one compact editorial pass: can a novice understand it; why does the example matter; are material claims supported; does it sound like Karan; and does the ending deliver the opening's promise? Fix specific defects rather than cycling through synthetic expert scores. For point edits, inspect the changed span and its factual/context dependencies without reopening accepted sections. Specificity may be a concrete decision, behavior or artifact—it does not require an impressive number.

Save a plain-text, copy-ready caption, selected media and a separate short review note. Keep the latest candidate clear; preserve earlier versions when useful.

Count characters with a tool against the applicable limit (currently 3,000 for this ordinary-post workflow; recheck if the API/product changes). Ensure saved caption and displayed candidate match, including intended bullets and line breaks. Do not rely on chat Markdown for LinkedIn formatting.

State what caption/media are under review, unresolved disclosure concerns, and whether the result is local draft, native draft, scheduled or published.

For drafting through treg, follow its draft-versus-publish guidance. Do not invoke publication to simulate saving a draft; disclose a local-only fallback honestly.

## 7. Publish only after explicit approval

Load `treg` and follow its current workflow. Verify connected member and intended destination; resolve material audience ambiguity and set visibility explicitly. A requested destination that matches neither the connected member nor any connected page is a hard stop — ask before any write, because a public post is effectively irreversible.

Use only the approved caption/media. Do not add tags, hashtags, claims, a CTA or substantive edits afterward. Routine encoding needed to preserve approved text is allowed; material media changes need review.

For video, finalize upload and verify AVAILABLE before post creation. Preserve the returned post identifier even if the response body is empty. Record create attempts; reconcile lost responses instead of risking duplicate posts.

Read back the exact external target: author/audience, complete caption equality, correct media asset and loaded media. Preserve the canonical live URL. If API readback is forbidden, use public/browser readback per `treg`; missing read permission does not mean publication failed. If verification remains blocked, distinguish creation evidence from the unresolved limitation.

Return a concise confirmation and clickable live link. No new scheduling, comments or monitoring without authorization.

## 8. Closeout and reuse

Keep caption, media provenance, publication IDs/links and verification evidence in project artifacts. Planning/current series state belongs there, not in global memory or this skill. Durable editorial corrections and procedures belong here or in the owning supporting skill.

For the next post, retrieve the series plan and prior approved example, then choose a new useful lesson. Do not repeat the same post with different tool names or invent prior-post performance. Karan OS capture remains explicit/proposal-first; create no filler wiki artifact.

When a performance review is requested, use `templates/post-retrospective.md` for an on-demand project-local record: exact post/version, reader and hypothesis, observation time/post age, metrics actually available, relevant professional engagement, explicitly attributable inbound interest, unknowns and one next hypothesis. Keep account-level metrics separate from post-attributed outcomes and compare similar post ages where possible. Record Karan's revision feedback separately from audience response; approved wording is voice evidence, not proof of performance. This procedure grants no monitoring, paid-read or scheduling authority.

Treat external marketing playbooks as hypotheses to adapt, not defaults to import. Check operative references for contradictions with their main skill. Preserve our evidence and approval gates; do not adopt fixed posting quotas, universal best times, link-placement folklore, mandatory CTAs or large scraping requirements without relevant evidence and task scope.

## Completion checks

- [ ] One clear central idea and useful novice takeaway.
- [ ] Grounded work/claims; honest authorship, stage and tradeoffs.
- [ ] Accepted voice and customization thesis preserved where relevant.
- [ ] Clear conclusion; no confusing analogy or generic engagement bait.
- [ ] Media inspected, disclosure issues surfaced, selected asset verified.
- [ ] Exact caption saved, character-counted and consistent with approval.
- [ ] No unapproved upload, paid call, publication or schedule.
- [ ] If published: live caption/author/media verified and link delivered.
