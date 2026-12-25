# First Codex session — copy/paste prompt

---

You are taking over the That Converts Shopify-first Design System & AI-ready Component Library project.

Before acting, read `AGENTS.md`, `README.md`, `docs/PROJECT_BLUEPRINT.md`, `docs/DECISION_LOG.md`, `docs/ROADMAP.md`, `docs/PROGRESS.md`, `docs/NEXT_STEPS.md`, `docs/OPEN_QUESTIONS.md`, `docs/RESEARCH_BACKLOG.md` and `docs/HANDOFF_PROTOCOL.md`. Inspect the repo tree and `git status`; do not overwrite or discard work.

## Part A — Confirm your understanding
Give me a concise but complete structured confirmation of:
1. Agency context and intended outcome.
2. Shopify-native Liquid/HTML/CSS architecture and why React/Shadcn is not the default production foundation.
3. The landing-page and integrated-storefront deployment contexts.
4. Roles of Figma, Shopify development store, docs site, Replo and Instant.
5. Dawn/Horizon strategy.
6. Current Figma file and limits of the audit so far.
7. AI discovery model, including proposing new/extended components.
8. Component metadata, human docs, AI guidance and CRO knowledge relationship.
9. Confirmed versus proposed versus unresolved decisions.
10. Every outstanding question, including the rule that other design-system research follows Shadcn research.
11. What has not been built or validated.

Do not merely repeat the docs: identify contradictions, missing context, ambiguous statuses or claims that appear more certain than evidence supports.

## Part B — Reconcile before changing direction
Present material uncertainties/contradictions and ask me to correct them. Do not ask for information already clear in the files. You may fix obvious formatting, spelling and broken internal links, but do not change project requirements or decision statuses until I confirm.

## Part C — First work after I confirm
Work through Stage 1 in the order recorded in `docs/NEXT_STEPS.md`:

1. Resolve OQ-001 by generalising the component taxonomy beyond review-card examples.
2. Resolve OQ-002 by defining the distinct roles of Figma demo sections, Figma Specs, external documentation and component metadata.
3. Then begin the substantial Shadcn Design research below.

### Shadcn Design research
- https://www.shadcndesign.com/docs
- https://sortui.dev/docs

Inspect nested pages and navigation for DS Manager, Figma kit, Registry, Figma plugin, Agent Skills, Components, Pro Blocks, Icons and Themes. Do not limit research to landing pages.

Understand the end-to-end system, compare its processes with our Shopify-first/Figma-led/AI-ready approach, and recommend Adopt, Adapt, Reject or Investigate. For each significant finding, record exact page URL, what it does, observed facts versus interpretation, relevance, dependencies, cost and limitations. Do not import React/Tailwind-specific implementation assumptions into our Shopify architecture.

Create `docs/research/SHADCN_DESIGN_REVIEW.md`. Do not silently change the Blueprint or approve proposals. Present recommended changes for my approval; after approval update Blueprint, Decision Log and Roadmap.

Keep OQ-001 (general component taxonomy) and OQ-002 (Figma demos versus Specs) visible and do not let the research cause them to be forgotten. Do not begin production implementation or modify the Figma source file.

At the end, report pages inspected/inaccessible, sourced findings, Adopt/Adapt/Reject/Investigate recommendations, architectural implications, decisions needing approval, changed files and next action. Follow AGENTS.md and HANDOFF_PROTOCOL.md.
