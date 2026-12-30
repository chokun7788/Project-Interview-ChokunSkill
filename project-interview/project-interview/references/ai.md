# AI feature interview

Start with a real input and the ideal visible result. Run this map separately for each AI capability. Use fictional or sanitized examples.

## Job and boundaries

- What decision or task changes for the user? Which part benefits from a model? Compare a rule, search, template or manual baseline. What would make AI unnecessary?
- Who supplies the input, in which languages, formats and sizes? What happens with mixed Thai and English, bad scans, empty files, conflicting sources or unsupported requests?
- Show a good result, a plausible wrong result and a useful refusal. Define tone, length, structure, citations, uncertainty, editing, regeneration and human review.
- Is the model drafting, recommending or acting? For every tool state allowed parameters, identity, permissions, approval point, spending limit, undo and audit trail. Which actions must remain impossible?

## Design decisions

- Count model roles, distinct models, providers and calls per user action separately. Can one model cover several roles? When would a smaller classifier, embedding model, reranker, fallback or local model earn its cost?
- Compare hosted vs local inference using privacy, quality on representative examples, hardware, context, latency and operating budget. Ask about preferred providers. Verify current capabilities and prices before making specific claims.
- Define prompt ownership, versioning, structured output schema, validation, invalid-output retry cap and fallback UI. Which parts are deterministic? What may stream before validation?
- What knowledge is required? Compare direct context for short inputs, retrieval for large changing collections and other approaches when justified. For retrieval trace ingestion, parsing, chunk boundaries, overlap, metadata, permissions before retrieval, ranking, citations, refresh, deletion and no-match behavior.
- What persists across turns and users? Separate session history, long-term preferences, logs and training consent. Where can users inspect, correct or erase memory?
- For multi-step work define state, stop condition, time and tool limits, interruption, recovery and duplicate side effects. What would a single call miss?

## Safety, quality and budget

- Identify sensitive content, redaction points, retention by each party, tenant isolation and external transfers. Treat retrieved text and uploads as untrusted data. Enforce authorization outside the model.
- Ask how the product should handle misleading instructions in files, fabricated references, harmful requests, unavailable providers, truncated streams and exhausted credits.
- Estimate monthly cost from actions × calls per action × measured input/output usage × applicable rates plus retrieval, storage, retries and infrastructure. Keep unknown rates symbolic. Ask who receives spend alerts and what degrades first.
- Define first-token and completion targets, concurrency, per-user quotas, timeout, cache isolation and fallback behavior. Compare speed vs reviewable accuracy using a real flow.
- Construct a small evaluation set with expected outputs, disallowed outcomes, reviewer, scoring method, minimum pass level and regression policy. Include normal, ambiguous, missing-evidence, long, multilingual and unauthorized examples. Separate retrieval misses from generation errors.
- Decide what feedback is stored, who inspects failures, how prompt/model changes are compared and what triggers rollback.

## Example probe

A student asks “When is the exam?” The course PDF only lists a registration date. Show two previews before asking which behavior fits.

A. “I couldn't find the exam date in this file. Page 2 lists registration only.” Recommended when answers must be grounded. May leave more questions unanswered.

B. “No exam date found. Search the approved course calendar?” Better when an authorized second source exists. Adds an integration and a permission check.

Follow-up if B wins — who maintains the calendar, what scopes are available, and which source wins a conflict? Ask these separately.
