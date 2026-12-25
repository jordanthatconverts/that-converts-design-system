# Session Handoff and Context Continuity Protocol

## Purpose
The repository is the persistent source of truth. A handoff is a concise snapshot and launch instruction, not a transcript dump or replacement for canonical documents.

## When
Create a handoff when requested, before a stage ends, when context continuity may be at risk, before changing environments/agents, or after complex work where a clean session boundary helps. Do not wait until the context is unusable.

## Required procedure
1. Inspect `git status`; identify user changes and never discard them.
2. Re-read canonical docs and relevant work products.
3. Update Blueprint, Decision Log, Roadmap, Progress, Next Steps and relevant Open Questions/Research files.
4. Check statuses and cross-references for consistency.
5. Create `docs/handoffs/YYYY-MM-DD_<topic>.md`.
6. Include a copy-ready next-session prompt in the handoff or a separate prompt file.
7. Verify files exist and content is correct.
8. Tell user which files changed, handoff path, next task and exact prompt to copy.

## Required handoff contents
Project identity/objective; current stage/status; completed work; approved decisions with IDs; proposals/open questions; constraints/non-goals; sources/findings; changed artifacts; validation performed/not performed; risks/blockers/dependencies; ordered next tasks; user approvals required; copy-ready prompt.

## Next-session prompt must instruct the next agent to
Read AGENTS.md and canonical docs; inspect repo and git status; summarise understanding and ask for correction of material errors; preserve decision statuses; execute only the first scoped task unless authorised; update canonical docs after meaningful work; report changed files and remaining tasks.

## Avoid
Transcript-only handoffs, duplicating the whole Blueprint, unverified completion claims, dropping questions not mentioned recently, assuming a prompt means docs were updated, or failing to verify the files.
