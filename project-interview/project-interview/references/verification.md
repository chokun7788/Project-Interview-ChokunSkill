# Verify the selected technical stack before finalizing

Run this check for every selected technology, including user-mandated choices. Start collecting evidence as choices settle. Recheck after changes. Do not mark the technical specification final until all selected items and relevant integration boundaries have evidence.

1. Derive an inventory from every section of the prospective plan, including language/runtime, OS or device constraints, package manager, framework, starter template, libraries, model weights, training backend, drivers, database, service APIs, deployment target, build, tests and export runtime. Include relevant transitive constraints. Separate rejected alternatives. If there are no technology choices, record why the check is inapplicable.
2. Inspect available manifests and lockfiles. For each selected item consult official, version-specific documentation, compatibility tables, support policy, release notes or maintainer metadata. For hosted services check the actual API revision, region and relevant limits. Use published model cards for weights, preprocessing and usage conditions. Record exact version or supported range, source URL, section, access date and what the source establishes. Do not infer support from similar names, search snippets or release dates.
3. For each interaction compare requirements on both sides. Examples include Python ↔ PyTorch ↔ torchvision ↔ fastai, hardware ↔ driver ↔ runtime build, pretrained weights ↔ transforms, model export ↔ target runtime, frontend framework ↔ runtime ↔ deployment adapter, ORM ↔ database. Check shared constraints across the entire proposed environment. Individually valid pairs can require different Python versions.
4. Distinguish official support, locally observed behavior and proposals. If authorized and feasible use a disposable environment to check dependency resolution, imports, sample inference or a representative build. Record exact commands and observed results separately. A smoke test alone does not establish official support. Never report unrun tests as passing.
5. If a source is inaccessible, compatibility undocumented, a version undecided or constraints conflict, mark the row unresolved or incompatible. Explain impact and offer evidenced alternatives with minimal changes. Ask before replacing a user's fixed choice. Keep the affected spec in draft and finish independent planning. Recheck dependent decisions after resolving the issue.

Write evidence to docs/project/COMPATIBILITY.md and link from DESIGN.md. Use a row per component and a row per relevant integration.

| Component or integration | Target environment and versions | Official link, section and check date | Constraint and finding | Local test status | Decision or blocker |
| --- | --- | --- | --- | --- | --- |

At review reconcile inventory against the plan. Report counts of selected items and integrations verified, unresolved and incompatible. Cite direct official sources alongside the findings. Use no fictional references. When research tools are unavailable, ask for versioned official documentation or leave specific rows pending. Never invent a check date.
