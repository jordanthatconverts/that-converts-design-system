# Repository instructions for Codex

These instructions apply to all work in this repository.

## Establish context first
At the start of every new session or substantial task, read this file, `docs/PROGRESS.md`, `docs/PROJECT_BLUEPRINT.md`, `docs/DECISION_LOG.md`, `docs/ROADMAP.md`, `docs/NEXT_STEPS.md`, and relevant entries in `docs/OPEN_QUESTIONS.md` and `docs/RESEARCH_BACKLOG.md`. Inspect the repository tree and `git status`. Do not assume chat history is more current than repository documents. Reconcile explicit new user information with the files.

## Decision governance
- Never treat an exploration, assumption or recommendation as approved without explicit user approval.
- Use the status vocabulary in `README.md`.
- Give each material decision a stable ID (`DEC-001`, etc.). Record decision, status, date, rationale, implications, dependencies and validation state.
- When a decision changes, preserve the old entry as Superseded and link its replacement; do not erase history.
- Update the Blueprint when approved requirements or architecture change; update Roadmap/Next Steps when priorities or dependencies change.
- Put unresolved issues in Open Questions rather than resolving them by assumption.
- Distinguish user-confirmed decisions from Codex recommendations.

## Documentation is part of the work
After each meaningful work unit, update relevant canonical docs, `PROGRESS.md`, `CHANGELOG.md`, and `NEXT_STEPS.md` as appropriate. Check consistency and report files changed. Avoid rewriting every file after trivial messages, but do not leave an approved material decision undocumented at the end of a work unit.

## Research standards
Prefer current primary/official sources. Record exact URLs, access date, findings, limitations and implications. Separate observed facts from interpretation. For design-system research, assess relevance to our Shopify/Liquid, Figma-first and AI-ready constraints. Do not claim a feature exists unless sources support it. Research recommendations do not automatically become approved decisions.

## Implementation guardrails
- Do not begin production implementation until the user explicitly authorises it.
- Shopify-native Liquid, HTML and CSS are the production foundation; use modular JavaScript where required.
- Do not default to React/Shadcn as the production component architecture.
- Replo and Instant are secondary compatibility targets; test rather than assume compatibility.
- Dawn is the primary initial baseline; Horizon is secondary. Avoid coupling core architecture to either theme's internals.
- Preserve Figma variable/component bindings. No broad renames or restructuring without migration plan and approval.
- Never invent client results, experiment data, testimonials, CRO evidence or team knowledge.
- Keep client-confidential data isolated.

## Figma context
- Current working file: **⭐️ Sort UI 2.0 (Copy)**, key `5CBTO9wf9jhrM6UWpN5ifl`.
- Original Sort UI: `UVlP4B8B0gzFKwprTTRFwT`.
- Koala UI kit reference: `1Tv7oHOWVTx2IfGp4yyTUB`.
A URL or file ID does not prove the file was inspected. State what was and was not accessed. Sort UI is the primary visual/component reference, not the production architecture authority.

## Work-unit and stage reporting
Report objective, completed work, decisions (approved vs proposed), sources, validation performed/not performed, risks, dependencies, files changed and next action. At stage completion create a report using `docs/templates/STAGE_REPORT_TEMPLATE.md`.

## Handoffs
Follow `docs/HANDOFF_PROTOCOL.md`. Update canonical docs first, create a dated handoff under `docs/handoffs/`, include exact next tasks and a copy-ready prompt, then verify files. Never rely on transcript dumps alone or claim completion without checking.

## Git hygiene
Do not commit, push, publish or alter remote settings without user authorisation. Never discard user changes. Check `git status` before and after substantial edits. Suggest commit messages if useful, but do not commit unless asked.

## Communication
Be concise but sufficiently detailed. Explain trade-offs and downstream effects. Ask one focused question if essential information is missing. Do not ask for information already recorded.
