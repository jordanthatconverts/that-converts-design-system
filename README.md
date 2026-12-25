# That Converts — Design System & Component Library

A Shopify-first, AI-ready design system and reusable component library for That Converts.

## Purpose
This repository is the persistent source of truth for approved requirements, architecture, decisions, roadmap, progress, research and handoffs. It will eventually also contain production implementation, tests, tooling and documentation-site code. Until implementation is explicitly authorised, this is a planning/governance repository: do not begin production code merely because a task appears on the roadmap.

## Start here
1. Read `AGENTS.md`.
2. Read `docs/PROJECT_BLUEPRINT.md`.
3. Read `docs/DECISION_LOG.md`.
4. Read `docs/ROADMAP.md` and `docs/NEXT_STEPS.md`.
5. Review `docs/OPEN_QUESTIONS.md` and `docs/RESEARCH_BACKLOG.md`.
6. Use `docs/PROGRESS.md` for the concise current state.

## Repository setup on Mac
1. Download and extract this ZIP into your development/repositories folder.
2. In GitHub Desktop choose **File → Add Local Repository…** and select the extracted folder.
3. If GitHub Desktop says it is not a Git repository, choose **Create a Repository**, using this folder as the local path and retaining its existing files. The ZIP intentionally has no `.git` history.
4. Do not create a nested repository.
5. Open the repository in Codex and paste `docs/CODEX_STARTER_PROMPT.md`.

## Main files
- `AGENTS.md` — Codex operating instructions.
- `docs/PROJECT_BLUEPRINT.md` — canonical project brief and architecture.
- `docs/DECISION_LOG.md` — decisions, statuses and rationale.
- `docs/ROADMAP.md` — staged plan and exit criteria.
- `docs/PROGRESS.md` — current state and validation status.
- `docs/NEXT_STEPS.md` — immediate actions.
- `docs/OPEN_QUESTIONS.md` — questions that must not be lost.
- `docs/RESEARCH_BACKLOG.md` — competitor/design-system research queue.
- `docs/HANDOFF_PROTOCOL.md` — session continuity procedure.
- `docs/CODEX_STARTER_PROMPT.md` — first-session prompt.

## Status vocabulary
- **Confirmed:** explicitly agreed by the user.
- **Proposed:** recommended, not approved.
- **Needs decision:** unresolved; requires user input.
- **Deferred:** intentionally postponed.
- **Validated in build:** verified through implementation or testing.
- **Superseded:** replaced by a later decision; retain history.

A decision can be Confirmed without being technically validated. Keep these separate.
