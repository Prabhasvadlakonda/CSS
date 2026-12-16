# D17 · UX research & process — 8 sections · 80 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Discovery & problem framing — 11

- `UX.01.01` **Problem before solution** [P0] · Why: most bad UX solves the wrong problem. Apply: write the user problem without naming a feature. Fails: "add a dashboard" as a requirement.
- `UX.01.02` **Jobs to be done** [P0] · Why: users hire products for outcomes. Apply: "When ___, I want to ___, so I can ___." Fails: personas with no job.
- `UX.01.03` **Problem statement** [P1] · Why: aligns scope and success. Apply: who, what, why it matters, evidence, constraint. Fails: a statement so broad it covers the product.
- `UX.01.04` **Assumptions** [P0] · Why: hidden beliefs cause failures. Apply: list assumptions, rank by risk, test the riskiest first. Fails: building on "users will configure it themselves".
- `UX.01.05` **Hypothesis** [P1] · Why: makes research actionable. Apply: "We believe ___ for ___ will achieve ___ measured by ___." Fails: an opinion with no measurable outcome.
- `UX.01.06` **Success criteria** [P0] · Why: defines done. Apply: task success, time on task, error rate, satisfaction, conversion. Fails: shipping with no acceptance measure.
- `UX.01.07` **Stakeholder alignment** [P1] · Why: conflicting goals surface late. Apply: workshop the problem, agree on non-goals. Fails: a redesign that ignores the sales team's requirement.
- `UX.01.08` **Competitive analysis** [P2] · Why: establishes context and gaps. Apply: compare 3–5 flows, note what users expect, find the underexplored angle. Fails: copying without understanding.
- `UX.01.09` **Constraints** [P1] · Why: shape viable solutions. Apply: technical, legal, brand, timeline; document explicitly. Fails: designing a flow the backend cannot support.
- `UX.01.10` **Non-goals** [P1] · Why: prevents scope creep. Apply: list what this release will not do. Fails: a "small" feature absorbing the roadmap.
- `UX.01.11` **Evidence standard** [P0] · Why: distinguishes fact from opinion. Apply: state the source: analytics, interview, usability, or assumption. Fails: "users want it" with no data.

## §2 Research methods — 12

- `UX.02.01` **Generative vs evaluative** [P0] · Why: different questions. Apply: interviews for discovery, usability tests for evaluation. Fails: usability testing a concept nobody needs.
- `UX.02.02` **Qualitative vs quantitative** [P0] · Why: why vs how many. Apply: interviews and observation for reasons, analytics and surveys for scale. Fails: a survey explaining motivation.
- `UX.02.03` **User interviews** [P0] · Why: reveals context and language. Apply: 5–8 per segment, open questions, ask about past behavior. Fails: "would you use this?".
- `UX.02.04` **Contextual inquiry** [P1] · Why: observed behavior differs from reported. Apply: watch the task in the real environment, note workarounds. Fails: a clean demo environment hiding the mess.
- `UX.02.05` **Surveys** [P1] · Why: scale and segmentation. Apply: short, unbiased wording, one concept per question, pilot it. Fails: leading questions and a 5% response rate.
- `UX.02.06` **Analytics** [P0] · Why: shows actual behavior. Apply: funnels, drop-off, search terms, rage clicks, path analysis. Fails: optimizing a page nobody reaches.
- `UX.02.07` **A/B tests** [P1] · Why: causal evidence. Apply: one change, power calculation, enough duration. Fails: calling a 2-day test at 40 users.
- `UX.02.08` **Diary studies** [P2] · Why: behavior over time. Apply: 1–4 weeks, short prompts, incentives. Fails: a one-week study for a quarterly behavior.
- `UX.02.09` **Card sorting** [P2] · Why: mental models for navigation. Apply: open sort for discovery, closed to validate a structure. Fails: sorting with internal jargon.
- `UX.02.10` **Tree testing** [P1] · Why: validates IA without visual noise. Apply: task-based findability on the text tree, measure first-click success. Fails: a nav that works only with labels you invented.
- `UX.02.11` **Benchmark studies** [P2] · Why: tracks usability over time. Apply: fixed tasks, same protocol, quarterly. Fails: changing tasks and comparing scores.
- `UX.02.12` **Research ethics** [P0] · Why: trust and legality. Apply: informed consent, minimal data, recording permission, easy withdrawal. Fails: recording without telling participants.

## §3 Personas, JTBD, mental models — 10

- `UX.03.01` **Personas** [P1] · Why: keeps a real user in the room. Apply: based on research, 2–4, goals and context, not demographics alone. Fails: a fictional "Marketing Mary" with no data.
- `UX.03.02` **Anti-personas** [P2] · Why: prevents designing for everyone. Apply: who this is not for, explicitly. Fails: a tool trying to serve admins and consumers equally.
- `UX.03.03` **Jobs to be done** [P0] · Why: stable motivation across solutions. Apply: functional, emotional, social dimensions. Fails: "use the export button" as a job.
- `UX.03.04` **Mental models** [P0] · Why: mismatches cause errors. Apply: match existing conventions (files, folders, carts), explain departures. Fails: a novel navigation users cannot predict.
- `UX.03.05` **User stories** [P1] · Why: shared planning unit. Apply: "As a ___, I want ___, so that ___" plus acceptance criteria. Fails: a story with no success condition.
- `UX.03.06` **Scenarios** [P1] · Why: context for a flow. Apply: persona + goal + trigger + constraints. Fails: designing the happy path only.
- `UX.03.07` **Proficiency levels** [P1] · Why: novices and experts need different UI. Apply: progressive disclosure, shortcuts for experts, labels for novices. Fails: an expert-only interface with no guidance.
- `UX.03.08` **Accessibility personas** [P1] · Why: disability is part of the audience. Apply: include screen-reader, motor, and low-vision scenarios. Fails: a11y as a final audit instead of a persona.
- `UX.03.09` **Empathy maps** [P2] · Why: organizes what users say, do, think, feel. Apply: from research quotes, not imagination. Fails: a wall of invented feelings.
- `UX.03.10` **Persona decay** [P2] · Why: stale personas mislead. Apply: review quarterly, tie to real quotes and data. Fails: a 2019 persona driving 2026 decisions.

## §4 Journey maps & service blueprints — 10

- `UX.04.01` **Journey map purpose** [P1] · Why: reveals the whole experience, not one screen. Apply: stages, actions, thoughts, emotions, pain points, opportunities. Fails: a map of the UI flow only.
- `UX.04.02` **Stages** [P1] · Why: structures the journey. Apply: discover, evaluate, onboard, use, support, renew. Fails: arbitrary stages with no evidence.
- `UX.04.03` **Emotional curve** [P1] · Why: shows where experience breaks. Apply: plot highs and lows per stage, annotate causes. Fails: a flat line with no insight.
- `UX.04.04` **Moments of truth** [P0] · Why: small moments decide retention. Apply: first value, first failure, first payment, first support contact. Fails: polishing the landing page and neglecting onboarding.
- `UX.04.05` **Pain points** [P0] · Why: prioritizes fixes. Apply: specific, quoted, quantified where possible. Fails: "users find it confusing".
- `UX.04.06` **Service blueprint** [P2] · Why: exposes backend causes of frontend pain. Apply: front stage, back stage, systems, policies. Fails: fixing the UI when the policy is the problem.
- `UX.04.07` **Touchpoints** [P1] · Why: consistency across channels. Apply: email, app, docs, support, billing; one voice and one state. Fails: different account names in email and app.
- `UX.04.08` **Handoffs** [P1] · Why: failure often happens between teams. Apply: map where ownership transfers, define the artifact passed. Fails: a support ticket with no context.
- `UX.04.09` **Journey metrics** [P1] · Why: makes the map actionable. Apply: conversion, drop-off, time, CSAT per stage. Fails: a pretty map with no numbers.
- `UX.04.10` **Living document** [P2] · Why: maps go stale. Apply: owner, review cadence, linked research. Fails: a workshop artifact nobody opens again.

## §5 Information architecture & flows — 10

- `UX.05.01` **IA definition** [P0] · Why: structure determines findability. Apply: hierarchy, labels, navigation, search, metadata. Fails: a flat list of 40 features.
- `UX.05.02` **Card sorting to structure** [P1] · Why: matches user mental models. Apply: group by task, not org chart. Fails: a nav mirroring internal team names.
- `UX.05.03` **Depth vs breadth** [P1] · Why: trade-off in clicks vs scanning. Apply: 2–3 levels for apps, shallow for content, use search for the long tail. Fails: six-level settings menus.
- `UX.05.04` **Task flows** [P0] · Why: the path to completion. Apply: start, steps, decision points, end, failure recovery. Fails: a flow with no back or cancel.
- `UX.05.05` **Decision points** [P1] · Why: branching needs clarity. Apply: one question per step, obvious defaults, explain consequences. Fails: a pricing step with 12 options.
- `UX.05.06` **Error and empty flows** [P0] · Why: real users hit them constantly. Apply: design failure, timeout, permission denied, empty. Fails: a dead end at the first error.
- `UX.05.07` **Cross-linking** [P1] · Why: users arrive mid-journey. Apply: contextual links between related objects, breadcrumbs, back paths. Fails: an invoice with no link to the customer.
- `UX.05.08` **Search vs browse** [P1] · Why: different intents. Apply: search for known items, browse for exploration, both for large catalogs. Fails: search-only for a small set.
- `UX.05.09` **Progressive disclosure** [P0] · Why: reduces cognitive load. Apply: essentials first, details on demand, remember state. Fails: 40 fields in one step.
- `UX.05.10` **Flow validation** [P0] · Why: flows fail at the seams. Apply: walk the flow with 5 users, measure completion and confusion. Fails: shipping a flow nobody tested end-to-end.

## §6 Prototyping & fidelity choices — 9

- `UX.06.01` **Fidelity matching** [P0] · Why: wrong fidelity distracts or under-specifies. Apply: low-fi for structure, mid for flow, high for visual and usability. Fails: a pixel-perfect mock reviewed for the wrong questions.
- `UX.06.02` **Paper and sketches** [P1] · Why: fastest iteration. Apply: 6–10 variants before choosing. Fails: committing to the first idea.
- `UX.06.03` **Wireframes** [P1] · Why: structure without style debates. Apply: boxes, labels, hierarchy, real copy where possible. Fails: lorem ipsum hiding layout problems.
- `UX.06.04` **Interactive prototypes** [P1] · Why: tests flow and feedback. Apply: clickable paths, real states, no dead buttons for the tested path. Fails: a prototype that cannot reach the key screen.
- `UX.06.05` **Code prototypes** [P2] · Why: real constraints and motion. Apply: minimal HTML/CSS/JS, real data shape, throwaway scope. Fails: a prototype that becomes production by accident.
- `UX.06.06` **Prototype scope** [P1] · Why: protects the question. Apply: prototype only what the test must answer. Fails: building a full app to test one label.
- `UX.06.07` **States in prototypes** [P0] · Why: reviewers judge the happy path. Apply: include loading, empty, error, long content. Fails: an empty state that was never designed.
- `UX.06.08` **Handoff artifacts** [P1] · Why: implementation needs intent. Apply: tokens, spacing, states, copy, edge cases, motion specs. Fails: a screenshot with no behavior notes.
- `UX.06.09` **Prototype fidelity trap** [P2] · Why: polish invites nitpicks, not feedback. Apply: clearly label fidelity, ask about the specific question. Fails: feedback about button color for a navigation study.

## §7 Usability testing & synthesis — 9

- `UX.07.01` **Test plan** [P0] · Why: unplanned tests produce anecdotes. Apply: research question, tasks, success criteria, participants. Fails: "let's watch someone use it".
- `UX.07.02` **Task design** [P0] · Why: tasks determine validity. Apply: realistic goal, no UI vocabulary, no leading steps. Fails: "click the gear icon".
- `UX.07.03` **Moderated vs unmoderated** [P1] · Why: depth vs scale. Apply: moderated for why, unmoderated for breadth and benchmarks. Fails: unmoderated tests for a nuanced first-run experience.
- `UX.07.04` **Think-aloud** [P1] · Why: exposes expectations. Apply: prompt participants to narrate, stay quiet, probe neutrally. Fails: the facilitator answering the question.
- `UX.07.05` **Sample size** [P1] · Why: 5 users find most major issues in a flow. Apply: 5 per round per segment, iterate. Fails: waiting for statistical significance on qualitative data.
- `UX.07.06` **Severity ratings** [P0] · Why: prioritizes fixes. Apply: frequency × impact × persistence, critical/major/minor. Fails: a list of 40 issues with no order.
- `UX.07.07` **Synthesis** [P0] · Why: raw quotes are not findings. Apply: affinity mapping, themes with evidence counts, recommendations. Fails: a report that is a transcript.
- `UX.07.08` **Bias control** [P1] · Why: facilitators bias results. Apply: neutral prompts, no leading, recruit representative users. Fails: testing with colleagues who know the product.
- `UX.07.09` **Closing the loop** [P1] · Why: participants and stakeholders need outcomes. Apply: share what changed and why, tag issues to tickets. Fails: research that never affects the roadmap.

## §8 Process, critique, handoff — 9

- `UX.08.01` **Double diamond** [P1] · Why: shared process model. Apply: discover, define, develop, deliver; diverge then converge. Fails: jumping to solutions in discovery.
- `UX.08.02` **Design critique** [P0] · Why: improves quality and alignment. Apply: state the goal, critique against it, separate taste from evidence. Fails: "I don't like it" with no criteria.
- `UX.08.03` **Critique format** [P1] · Why: structure prevents defensiveness. Apply: context, demo, clarifying questions, feedback, next steps. Fails: a 5-minute walkthrough of every pixel.
- `UX.08.04` **Design review with engineering** [P0] · Why: catches feasibility early. Apply: review flows before visual polish, agree on states and data. Fails: discovering the API cannot paginate after design is done.
- `UX.08.05` **Handoff quality** [P0] · Why: intent gets lost in translation. Apply: annotated specs, tokens, states, responsive rules, edge cases. Fails: "make it look like Figma" with no behavior.
- `UX.08.06` **Design QA** [P0] · Why: implementation drifts. Apply: compare built UI to spec at each breakpoint, file fidelity bugs. Fails: 12px off everywhere and nobody notices.
- `UX.08.07` **Documentation** [P1] · Why: decisions outlive the meeting. Apply: decision log with context, alternatives, and rationale. Fails: the same debate every quarter.
- `UX.08.08` **Iteration cadence** [P1] · Why: design is never done. Apply: ship, measure, refine; small loops beat big launches. Fails: a redesign every two years with no measurement in between.
- `UX.08.09` **Design debt** [P2] · Why: inconsistency compounds. Apply: track known gaps, allocate a fixed percentage per sprint. Fails: every sprint adding new patterns.
