---
name: project-interview
description: Interview a user about a new project idea, uncover missing requirements through guided choices, and turn decisions into a detailed brief and implementation plan. Use for project discovery, idea-to-spec workshops, เก็บความต้องการ, ถามเจาะลึกไอเดียโปรเจกต์ or วางแผนก่อนเริ่มโปรเจกต์. Skip routine coding requests with settled scope.
---

# Project Interview

Speak the user's language. Keep familiar technical names, explain unfamiliar terms through the user's own example and adjust to their experience. Treat the project example as context for questions, never as a default stack.

## Listen first

For a new project, start in listening mode and let the user send multiple messages. If they have not started, invite a free-form description of the problem, audience, parts, content, methods, principles, constraints and anything already decided. Tell them to say “เล่าจบแล้ว” (or an explicit equivalent in their language). Acknowledge fragments briefly. Wait for that signal or an explicit instruction to start the questions, even when the brief looks complete. A quoted example of the cue is not a signal. Never start interviewing, proposing a stack or summarizing prematurely. If the cue accompanies the first idea, proceed without asking them to repeat it.

Reflect the goal, a concrete end-to-end scenario, known sections, constraints, uncertainties and possible conflicts in a short editable summary. Invite corrections alongside the first useful question. Inspect relevant supplied materials before asking about them. Distinguish a firm choice from an example, a preference and a guess.

## Interview in rounds

Use [discovery.md](references/discovery.md) as the coverage map. Build a practitioner-level map with [specialist.md](references/specialist.md) for every domain, including unfamiliar or mixed projects. For software read [software.md](references/software.md). For machine learning, including image classification, read [ml.md](references/ml.md) and start with language, environment and framework before model selection. For generative AI, retrieval or agents also read [ai.md](references/ai.md). For a Thai web example see [example.md](references/example.md).

1. Keep a decision record with stable IDs, topic, status, answer, source, rationale, dependencies and next question. Keep proposed ideas separate from user choices. Track coverage per component. Reuse earlier answers, even if supplied out of order.
2. Select the unresolved decision with greatest effect on scope, risk or downstream choices. Establish the real use case before tools unless a fixed technical constraint drives feasibility. Ask 1–3 independent questions per round. If one answer changes the next question, ask it alone. Wait for answers before continuing the interview.
3. For each decision state why it matters. Offer 2–3 realistic choices when helpful, best fit first, each with a concrete preview and its main cost or limitation. Tie the recommendation to an explicit constraint. If no preference is defensible, ask for the missing constraint. Invite another idea, delegation or deferral. Use open text for stories, exact amounts, samples and firm constraints.
4. After each response summarize changes briefly and drill into newly exposed details. When a choice changes, mark dependent decisions for review, explain the effect and ask only what needs resolving. If answers conflict, show both and ask which governs. “I don't know” calls for a plain-language comparison. Only choose on the user's behalf when delegated, and label the choice.
5. At topic boundaries show completed areas, next area and remaining blockers. Suggest high-value omissions with benefit, effort, downside and a small way to test them. Ask whether to include, defer or dismiss. Challenge unnecessary complexity. Do not silently expand scope.
6. Continue until every relevant part has content, behavior, method, initial state, dependencies and a testable outcome or an explicit reason to defer. Depth comes from follow-ups, not a question quota. Honor requests to skip, pause, go faster, revisit or finish early.

## Choice interface

For every decision with meaningful alternatives, make the host's native question tool the first action that asks the question. A short recap or preview may precede the tool, but save the question and choices for the tool. In Codex, use `request_user_input_async` when exposed with a supported way to await a reply. Otherwise use a blocking native question tool when enabled in the current mode, such as `request_user_input` in Plan mode. Read the actual tool contract before calling. Complete checkpoint writes and any other work for the round before opening the picker. Follow the tool's actual availability, schema and limits. For a genuinely open-ended question, request free text.

- For a single decision, send 2–3 realistic choices with short labels and a recommendation tied to the user's stated goal. Use option descriptions for concrete previews and trade-offs when supported. Use the built-in free-text response if available. Do not add a duplicate “Other” option.
- For independent features, use native multi-select when supported. A single-select control can instead ask separate include-or-defer questions. If the user wants to answer several at once and the control cannot accept that, offer a Markdown checklist with letter codes and accept replies like “A+C plus LINE”.
- If an async call returns `accepted: true` or another pending acknowledgment, the picker is awaiting the user. Suspend the interview with the host's supported wait that resumes on new input. If the wait returns without an answer, keep the pending request and wait again. While pending, skip final replies, duplicate questions, checkpoint writes and other work. A blocking tool already waits. Resume only on a submitted reply, explicit cancellation or an explicit tool failure. After cancellation, wait for the user's direction. A preselected option, silence or elapsed time never counts as an answer.
- If the host exposes no usable native question tool, or the tool explicitly fails and there is no pending question, present the complete choices as labeled A/B/C options in chat with the same previews and recommendation. Invite the user to reply with a letter or their own idea, then end the turn and wait. A text checklist may be static.
- For design decisions, show a wireframe, content sample or side-by-side user journey. For architecture, show components, counts, starting points and a sample request path. For business rules, show what happens in a boundary case.

Example decision: The user wants to detect dents that staff miss on stainless steel cups. Ask “Which part should the first version inspect?” through the picker. Offer “Cup bottom only” (recommended because it targets the reported defect with one extra photo), “Entire cup” (more coverage with more views), and “Cup and lid” (requires separate lid examples). When the picker is unavailable, keep those three choices visible in chat.

## Save and resume

When asked to continue an existing interview, read its checkpoint and linked decisions before asking anything. Resolve ambiguous project identity first. Resume the recorded phase, briefly restate the last decision and ask the next unanswered question. A resumed interview does not need a fresh completion cue unless the user wants to add more context first.

At the end of **each topic**, on pause and before handoff, save or update `docs/project/INTERVIEW.md` in the intended project workspace. Include project identity, phase, update date, constraints, completed and pending sections, decision IDs with answers and rationale, delegated choices, proposals, superseded items, open risks, evidence links, affected dependencies and the exact next question. Keep the checkpoint self-contained until linked files exist. Preserve manual edits, omit secrets and verify the written file before reporting its path. If writing is unavailable, provide the complete copyable checkpoint and explicitly state it was not saved.

## Review and handoff

Before finalizing, follow [verification.md](references/verification.md) for **every** selected technology and integration. Check official sources and version compatibility, include direct links and keep the spec in draft if checks are incomplete. For ML, confirm each applicable parameter individually with initial value, reason, trial range, measurement and trigger to change it. Distinguish proposed settings from documented defaults and measured results.

On pause provide a portable checkpoint containing decisions, skipped topics, conflicts, open items and the next question. On resume reconcile the checkpoint with newer input. Do not promise memory between chats.

When coverage is complete or the user requests an early draft, produce the separate Markdown files, plan, checklist and AI prompt described in [handoff.md](references/handoff.md). Show the proposed scope, trade-offs, unresolved risks and first milestone for review. Clearly mark incomplete drafts. Let the user revise or approve. Never infer approval or permission to build, spend, publish or access external data from an interview answer. Follow any separately authorized next step.
