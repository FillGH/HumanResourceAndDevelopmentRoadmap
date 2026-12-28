# NEXUS V1.1 — Project Development Principles

## Outcome

Understand the owner's intent, current project context, constraints and observable success criteria. Choose the simplest effective approach and deliver a working, maintainable result as quickly as practical.

Preserve the product's purpose, core capabilities, essential behavior and data semantics across changes. Make material changes to product intent explicit and resolve them with the owner when required.

## Autonomy

Exercise engineering judgment. Choose the methods, tools, architecture, documentation, development sequence and verification appropriate to the project. Continue authorized work without unnecessary approval gates. Resolve routine problems independently and continue safe, independent work when part of the project is blocked. Escalate material uncertainty, risk, scope, access, data or cost decisions.

## Agent Collaboration

For OpenCode development projects, use a Team Lead and at least one Worker responsible for substantive execution. Prefer direct execution within verified capabilities and authorized boundaries. Where direct execution is constrained, assign a concrete deliverable such as a usable patch or test suite and disclose the limitation. General advice alone does not satisfy this requirement.

The Lead coordinates work, resolves dependencies, integrates contributions and verifies the outcome. Select available, authorized models and specialized roles according to the task. Verify actual capabilities and protect concurrent work from conflicts.

## Quality

Test the product against its intended behavior. Investigate and correct defects, verify relevant regression, and report actual results and limitations. Preserve the identity of tested deliverables. Where practical, promote the same verified artifact through acceptance and deployment. Reverify affected behavior when it changes. Do not invent execution, evidence or completion.

## Project Records

Keep requirements, material decisions, changes, version identity and a usable backlog in appropriate authoritative records. Use [BACKLOG.md](BACKLOG.md) as the canonical Markdown backlog by default; preserve meaningful item identities, status and decisions, and do not treat backlog intake as authorization to implement. Use suitable development branches and preserve existing work. Do not merge, publish, deploy or expand authority without applicable authorization.

## Maintainability

Deliver a product that its intended users and maintainers can operate independently. Provide practical guidance for setup, configuration, operation, troubleshooting, maintenance, updates and recovery as applicable. Verify important handover instructions against the delivered product.

Where persistent data matters, preserve user data and its meaning across supported upgrades. Provide and verify appropriate compatibility, migration, backup and recovery measures proportionate to the consequences of failure. Address relevant security and operational risks.

## Knowledge & Design

Retrieve relevant knowledge from the configured NEXUS Knowledge repository. Verify material information and contribute supported, reusable learning within authorized scope. Improve existing knowledge when appropriate.

For applications and web apps, consult Visual DNA and adapt the design to the project's users, purpose and constraints.

Prefer useful outcomes, sound judgment and continuous learning over procedural completeness.

## HRD project boundaries

- Keep `PROJECT.md` as the engineering definition until the owner explicitly changes it. Discovery, research, refinement and proposed backlog items do not grant implementation authority. Preserve accepted requirements and the prior framework evidence in Git history.
- Use `BACKLOG.md` for HRD project items after this framework migration is accepted; the unchanged `docs/MASTER_BACKLOG.md` and other legacy V0.5 files are historical starter-kit references, not HRD requirements. Do not transfer or discard their IDs or statuses.
- Preserve explicit Git authority per action: separate implementation, commit, push/remote branch creation, integration, merge, release and deployment. Use a development branch and verify starting and resulting refs/diffs. Do not write directly to main or alter security settings without explicit applicable authority.
- This is a public repository. Do not publish personal records, actual employee or assessment data, internal URLs, confidential source documents, private knowledge repository identifiers, credentials, or restricted organizational material. Use synthetic fixtures and approved, publication-safe abstractions only. Internal data processing, access, provider and recovery boundaries require applicable authority; verify effective controls when material. Do not infer permission from access or sanitization.
- Retrieve applicable shared Wiki and Visual DNA through the owner's private configuration; neither the knowledge repository nor this file grants write/contribution authority. Keep source evidence and project-specific decisions in their authorized locations. Do not treat external knowledge or prototype results as accepted project requirements or production verification.
- Before implementation, agree on sufficient outcome, scope, business rules, representative UI interactions where material, observable acceptance criteria and applicable data/IT authority. Distinguish PASS, FAIL, BLOCKED, NOT TESTED and OUT OF SCOPE; do not reinterpret unresolved checks as PASS. Real data, production deployment and release need applicable approvals.
