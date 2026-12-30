# Software interview map

Follow one real user action through the system first. Revisit the relevant rows for each distinct flow. Ask one at a time. Skip capabilities ruled out by the scope.

## Shape and foundations

- Which device, OS, browser, network conditions and input methods matter? Public indexed pages, private dashboard, installable app, offline client, API consumers or a combination? Which version ships first?
- What exists already? Inspect authorized manifests, lockfiles, routes and deployment config. Distinguish installed dependencies from actual usage. Ask what must stay and where migration is acceptable.
- Who maintains this, in which languages, with what hosting constraints and budget? Which tools are required, preferred, unfamiliar or forbidden?
- Count frameworks, deployable apps, processes, services and data stores separately. What earns a separate deployment (independent scaling, runtime, release cadence, ownership)? Explain overlap. Example for a small team with a slow document task — one full-stack web framework, two processes (web and worker), one database. A worker need not introduce a second web framework.
- For every layer capture purpose, chosen tool, alternatives declined, starter/template, runtime and compatible version policy, package manager, entry point, first working behavior, configuration names and owner. Use proposed names for greenfield work. Verify precise versions before pinning.
- Compare one repo vs separate repos, shared types and API boundaries, environments, local fixtures and a clean-machine startup sequence. How should someone verify the first successful run?

## Interface and frontend

- Draw the route tree by role. Where do new, returning, invited and unauthorized users land? What can they do before login? How do deep links, back, refresh and interrupted sessions behave?
- For each screen ask for the primary action, section order, headings, example copy, data source, editable fields, validation, default values, filters, sorting, pagination, navigation and exit. Who writes and updates each piece of content?
- Show a narrow and wide sketch before asking about layout. Compare concrete alternatives such as split preview vs guided steps. Request references and what to borrow or avoid. Confirm typography, spacing, colors, density, themes, icons and motion.
- Walk empty, loading, partial, success, stale, offline, denied, invalid, failed, cancelled and retry states where meaningful. What should persist after leaving? Is deletion reversible?
- Check keyboard order, labels, focus recovery, contrast, reduced motion, screen reader updates, translations, Thai line wrapping, dates, units and time zones.
- Which rendering model per route (static, server, client, hybrid)? Why? What depends on search indexing, personalization, load time or hydration?
- Choose only necessary companions for styling, components, form validation, client and server state, caching, routing, charts, uploads and rich text. Identify built-in coverage and avoid duplicate responsibilities.

## Identity, collaboration and money

- Is an account needed for the first valuable action? Compare guests, email links, passwords, social providers and organization SSO. Ask each independent provider separately if needed.
- Map sign-up, verification, recovery, account linking, duplicate emails, MFA, logout on other devices, expiry, suspension, export and deletion. How does anonymous work transfer?
- Build a role × resource × action matrix including ownership, workspace membership, invitations, revocation, support access and audit events. Test direct access across tenants and stale permissions.
- For notifications define trigger, recipient, channel, consent, quiet hours, retry and unsubscribe. For collaboration define conflicts, presence, version history and recovery.
- For payments identify buyer, currency, plan, usage unit, free limits, renewal, cancellation, refund, failed charge and entitlement transitions. What happens on duplicate or out-of-order billing events?

## Backend and integrations

- Trace request → validation → authorization → business rule → storage → response. Which rules must hold even under concurrent edits? Which operations need a transaction, idempotency or reconciliation?
- Compare in-framework handlers, a dedicated API and managed services against client diversity, team experience and runtime limits. For each public contract show verb/event, path, caller, example input/output, error codes, pagination, limits and compatibility.
- Which operations exceed interactive latency? Ask about queues, scheduling, concurrency, deadlines, cancellation, deduplication, retry limits, failed job recovery and progress display.
- For each integration record responsible party, scopes, sandbox, quotas, signature checks, outages, data shared and fallback. What if the remote service succeeds and local storage fails?

## Data and operations

- Ask for an example record, its lifecycle, relationships, cardinality, uniqueness, ownership, common queries, search, growth and consistency needs. Compare storage options based on these answers. Ask explicitly about an existing preference.
- Separate structured data, files, cache and search indexes. Identify source of truth, invalidation, retention, deletion propagation, residency, encryption requirements and redaction. For files cover type, size, scanning, access expiry and interrupted uploads.
- Define schema migrations, seed data, rollback, backup frequency, acceptable data loss, restore time and a restore test. Which historical records must remain readable?
- Quantify expected peak concurrency, payload, p95 latency, availability and cost ceiling. Agree on how and where to measure. Distinguish target from benchmark.
- Identify environments, deployment owner, domains, secret handling, CI checks, preview data, observability, alert recipient, feature flags, rollback trigger and outage playbook.
- Pick risk-based unit, integration, contract, accessibility, end-to-end and load tests. Include an unauthorized action and a dependency failure where applicable. Name launch gates, analytics events and post-launch review date.

## Additional branches

- Mobile — native vs shared UI, device permissions, background sync, local storage, app links, store review and upgrade compatibility.
- CLI or automation — trigger, arguments, dry run, exit codes, logs, resumability, repeated runs, least privilege and undo.
- Data pipeline — source contract, freshness, missing rows, schema drift, backfill, lineage, quality checks and consumers.
- Games — core loop, controls, progression, save format, frame budget, art pipeline, multiplayer authority and playtest criteria.
