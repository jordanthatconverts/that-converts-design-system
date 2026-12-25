# Decision Log

Statuses: Confirmed, Proposed, Needs decision, Deferred, Validated in build, Superseded. Reconstructed record date: 2026-12-25; this is not necessarily the original decision date. Confirmed does not mean technically validated.

## Confirmed decisions/directions

### DEC-001 — Shopify-native production foundation
- **Status:** Confirmed
- **Decision:** Liquid, HTML and CSS are the production foundation, with modular JavaScript where required.
- **Validation:** Not validated in a build.

### DEC-002 — Figma-first design approval
- **Status:** Confirmed
- **Decision:** Figma is the primary design environment for client approval; production code generally follows approval, with concurrent prototypes where justified.

### DEC-003 — Replo and Instant are secondary compatibility targets
- **Status:** Confirmed
- **Decision:** Compatibility matters from day one but neither is the primary production environment. Test rather than assume.

### DEC-004 — One shared library for landing and storefront contexts
- **Status:** Confirmed
- **Decision:** One shared architecture supports dedicated landing pages and integrated storefront pages, using scoped CSS/adapters as needed.
- **Validation:** Not validated in a POC.

### DEC-005 — Dawn primary, Horizon secondary
- **Status:** Confirmed
- **Decision:** Dawn is the initial primary baseline; Horizon secondary. Avoid theme-specific coupling.
- **Validation:** Not tested.

### DEC-006 — AI may propose new or extended components
- **Status:** Confirmed
- **Decision:** AI must identify gaps and propose new/extended components when existing assets are unsuitable.

### DEC-007 — Multidimensional component discovery
- **Status:** Confirmed direction
- **Decision:** Distinguish content type, presentation pattern, composition context, component family and use-case category; do not force a strict visual hierarchy.
- **Validation:** General taxonomy still needs to be worked through.

### DEC-008 — Figma slots and production composition need explicit mapping
- **Status:** Confirmed direction
- **Decision:** Map Figma slots to Shopify theme blocks/production child contracts explicitly; some design-only slots may not map directly.

### DEC-009 — CRO knowledge base deferred
- **Status:** Confirmed
- **Decision:** Defer full CRO KB to a later dedicated stage; use placeholder CRO notes initially.

### DEC-010 — Do not fabricate team/performance evidence
- **Status:** Confirmed
- **Decision:** Build capability but leave empty until real data exists; never invent results or infer ineffectiveness from absent evidence.

### DEC-011 — Generic app integration placeholder
- **Status:** Confirmed direction
- **Decision:** Use vendor-agnostic App Integration Slot metadata for purpose, placement, functionality/data, integration type, dependencies and fallback. Vendor-specific adapters need a real test case.

### DEC-012 — Sort UI is primary visual/component reference
- **Status:** Confirmed
- **Decision:** Use ⭐️ Sort UI 2.0 (Copy), key `5CBTO9wf9jhrM6UWpN5ifl` as primary visual/component reference; rebuild production architecture Shopify-first.
- **Validation:** Partial inspection only; full audit outstanding.

### DEC-013 — Repository is persistent project record
- **Status:** Confirmed
- **Decision:** Version-controlled repository is source of truth for requirements, decisions, roadmap, progress and handoffs. Codex maintains docs and eventual implementation; ChatGPT may support research and architecture exploration.

## Proposed / not approved

### DEC-014 — JSON as canonical token source
- **Status:** Proposed
- **Proposal:** Structured JSON tokens as canonical, controlled Figma import/export, no uncontrolled bidirectional sync.
- **Open:** Compare formats, Figma Variables, Tokens Studio and round-trip/migration constraints.

### DEC-015 — Canonical structured component record with generated views
- **Status:** Proposed
- **Proposal:** One record generates discovery summary, detailed AI guidance and human docs.
- **Open:** Schema, authoring, generation and manual approval workflow.

### DEC-016 — Structured relationship types
- **Status:** Proposed
- **Proposal:** `related_to`, `commonly_paired_with`, `requires`, `alternative_to`, `contains`, `used_within`.
- **Open:** Validate semantics and V1 scope.

### DEC-017 — Docs previews use production Liquid
- **Status:** Proposed
- **Proposal:** Documentation previews render actual Liquid components, not a separate React implementation.
- **Open:** POC and hosting/runtime decision.

### DEC-018 — Figma component page pattern
- **Status:** Proposed
- **Proposal:** Published component set, demo examples, usage guidance and related components.
- **Open:** Resolve overlap with Figma Specs.

### DEC-019 — Documentation governance structure
- **Status:** Proposed
- **Proposal:** Blueprint, Decision Log, Roadmap, Progress, Next Steps, Open Questions, Research Backlog, Handoff Protocol and stage reports.
- **Open:** User/Codex to validate after repository setup.

## Historical palette references — not current approved tokens
Brand `#615FFF` (earlier `#4A53FF`), headline foreground `#312C85`, semantic foreground `#0A0A0A`, muted `#626262`, Brand/200 `#C6D2FF`, background `#FCFCFC`, Brand Light background Brand/25, Dark background `#0A0A0A`. Earlier surface preference: Slate/50 first, Radix Sand/4 second. Reconfirm against current Figma file.

## Supersession history
None recorded yet. Preserve superseded decisions and link replacements when they occur.
