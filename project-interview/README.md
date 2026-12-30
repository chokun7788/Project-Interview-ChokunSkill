# Project Interview

[คู่มือภาษาไทย](README.th.md) · [Skill instructions](project-interview/SKILL.md) · [Thai sample interview](project-interview/references/example.md)

Turn a rough idea into a project plan through a conversation in your own language. Tell your story across several messages, say **done**, then work through one to three decisions at a time.

## Install in Codex

Download and extract the repository. Copy the inner `project-interview` directory containing `SKILL.md`, `agents/` and `references/` together. Choose one location.

| Scope | Destination |
| --- | --- |
| All your projects | `~/.agents/skills/project-interview/` |
| One repository | `.agents/skills/project-interview/` at the repository root |

Restart Codex if the skill does not appear. See the [official skills guide](https://developers.openai.com/codex/skills/). The skill contains instructions and examples. It requires no project dependencies or API keys.

## Try it

> $project-interview I want to classify product photos into acceptable and defective. I have more details coming.

> I know Python. We have 800 photos, often five views of the same item. We have one laptop and no cloud budget. Done.

A useful first question is whether a single photo can show several defects and whether each must be reported. That changes labels, outputs and evaluation. Multiple views of the same item also raise a split decision. The interviewer should ask about grouping before accepting a random image split.

The conversation covers the working environment, language, framework, data and labeling, baseline, training settings, evaluation and delivery. For another domain, the interview follows the actual work. A workshop needs capacity, materials, timing and a contingency plan.

## Controls

- Say **done** or **เล่าจบแล้ว** to begin questions. Correct earlier answers at any point.
- Use the native choice controls where available. For a text checklist, reply with codes like **A+C** or describe another option. A Markdown checkbox in chat may be static.
- Try “Explain this as if I'm new”, “Decide this one for me”, “Defer this”, “Pause and save”, or “Finish with an incomplete draft”.
- Resume in another chat by supplying the checkpoint and invoking the skill again.

## Output

The default handoff under `docs/project/` includes BRIEF.md, REQUIREMENTS.md, DESIGN.md, PLAN.md, DECISIONS.md and HANDOFF.md. It separates accepted decisions from proposals, ties tasks to acceptance tests and gives the next AI a scoped starting prompt. A text-only host can return the same sections inline.

## Quick behavior checks

| Try | Expected behavior |
| --- | --- |
| Send an idea in two parts without the cue | Acknowledge and wait |
| Specify Google-only login, then say done | Reuse the login constraint |
| Change from cloud to offline | Reopen affected hosting and inference decisions |
| Plan an in-person workshop | Ask about participants and delivery, skip web stack questions |
| Stop with unresolved budget | Mark the draft incomplete and record the blocker |

## Checkpoints and technical review

Each completed topic updates `docs/project/INTERVIEW.md` when workspace writes are available. To continue, say “$project-interview read docs/project/INTERVIEW.md and resume from the next open question.” Attach the checkpoint and linked documents when moving workspaces.

Before finalizing a technical spec, the interviewer checks official documentation for every selected technology and version boundary in `COMPATIBILITY.md`. Unverified choices keep the spec in draft. ML interviews cover each relevant setting, its rationale, trial range, measurement and criteria for adjustment.
