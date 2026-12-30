# From answers to a buildable plan

Use the user's preferred format. By default create the relevant Markdown documents under docs/project/ in the intended workspace when file output is wanted and available. Otherwise give copyable sections in chat. Use one PROJECT.md if requested. Preserve unrelated edits and existing naming conventions. Omit unused sections. Never put credentials or unnecessary personal data into handoff files.

## Deliverables

- **BRIEF.md** — one-paragraph promise, primary users, problem evidence, current workaround, example journey, principles with rationale, measurable success, constraints, launch scope, later and exclusions.
- **REQUIREMENTS.md** — component inventory and detailed cards. Include actor, trigger, starting state, ordered content and sample copy, actions, rules, exceptions, permissions, dependencies, owner, outcome and acceptance cases. Include navigation, sketches and state changes where visual.
- **DESIGN.md** — selected approach, alternatives, decision criteria, boundaries, dependencies and failure recovery. For software include a component diagram, stack table (layer, count, choice, why, starter, entry point, first test), contracts, records, permissions, operations and AI evaluation as applicable. For other projects describe workflow, resources, roles and quality controls.
- **PLAN.md** — smallest end-to-end milestone first. Group tasks by dependency. Use checkboxes with linked requirement IDs, deliverable, owner if known, prerequisites and observable completion. Include validation, rollout, fallback, cost assumptions and review. Label estimates and their basis.
- **DECISIONS.md** — decision log, unresolved conflicts, assumptions to test, declined suggestions, open questions with owner and blocking milestone, deferred topics and resume point. Separate user-confirmed, delegated, proposed and superseded choices.
- **HANDOFF.md** — copy-ready instructions for another AI stating the objective, files to read, approved boundaries, next authorized action, checks to run, blockers and what to report. Avoid treating a planning request as implementation authority.

## Specialist attachments when relevant

For training projects add an experiment plan in DESIGN.md or a linked EXPERIMENTS.md. Include the dataset card and split rule, environment and version evidence, preprocessing, baseline, parameter table, trial matrix, failure budget, evaluation slices, promotion criteria and deployment parity checks. Mark every proposed value, verified library default and measured result distinctly.

Example of planning detail for an image classifier with grouped photos:

| Item | Proposal | Why | Check before accepting |
| --- | --- | --- | --- |
| Split | Group by physical item ID | Multiple angles can leak across splits | No group ID occurs in two splits, class counts remain viable |
| Batch size | Trial 8, then 16 at fixed input size | Laptop memory unknown | Measure peak memory and throughput, record effective batch |
| Gate | Minimum defect recall set by owner | A missed defect has a business cost | Estimate on held-out items and report sample count |

For other projects include the domain-specific artifact someone will actually use, such as a timed run sheet, content storyboard, bill of materials or service procedure. Populate it from answers and flag missing inputs.

## Trace one complete slice

Example for a document assistant after the user requires citations.

- D03 · confirmed · Show a verifiable page for every factual answer. Missing evidence must be visible.
- R04 · student asks a question about a selected PDF. Display answer, page and a link to that page, or a clear no-evidence message.
- T02 · depends on page extraction · implement the evidence view for R04.
- AC04a · given a fixture with the due date on page 3, when asked for that date, show the fixture date and open page 3 on click.
- AC04b · given no exam date, when asked for it, show “ไม่พบวันสอบในเอกสารนี้” without a fabricated date or page.
- Q05 · open · who may see the original PDF? Blocks shared links. A private preview can be tested first.

Check every launch requirement links to a task and a pass/fail example. Check the reverse for unrequested work. Reconcile numbers, terminology, owners and statuses across files. Explicitly distinguish expected checks from tests actually run.
