# Project Blueprint

**Project:** That Converts — Shopify-first Design System & AI-ready Component Library  
**Status:** Working baseline reconstructed from prior discussions; user/Codex must validate it.  
**Reconstructed:** 2026-12-25

## 1. Purpose and outcome
Build a reusable, theme-agnostic, Shopify-first design system and component library for That Converts, an ecommerce CRO agency. It should support Figma design workflows, production Shopify components, AI-assisted research/composition/generation/QA, and controlled improvement from real project learning.

AI must not be constrained to existing components: it should identify gaps and propose new components or extensions when appropriate.

## 2. Agency context
That Converts (thatconverts.agency) is a UK solo ecommerce CRO agency serving established ecommerce brands globally. Services include landing pages, funnels, CRO strategy and ongoing optimisation/testing. Existing tools include Figma, Replo, Notion CRO dashboard, Microsoft Clarity, AfterSell and Intelligems. Replo is currently used; Shopify-native Liquid is the intended production foundation.

## 3. Core architecture direction
### Production foundation
**Confirmed direction:** Shopify-native Liquid, HTML and CSS, with modular shared JavaScript where interactions require it and progressive enhancement where practical. Do not default to React/Shadcn for production.

### Workflow and environments
- Figma is the design-first environment for initial client design approval.
- Production code generally follows design approval; concurrent prototypes may be justified for specific technical questions.
- Shopify Partner development store is the primary environment for previews and testing real Liquid components.
- Documentation previews should use actual production Liquid components, not a separate React implementation.
- Replo and Instant are formal secondary compatibility requirements, not primary implementation environments. Test compatibility rather than assume it.
- Dawn is the primary initial Shopify theme baseline; Horizon is secondary. Neither should dictate core architecture.

### Two deployment contexts, one shared library
1. Dedicated landing pages: campaign-specific layout/theme, minimal host-theme dependency, scoped CSS and only required scripts/assets.
2. Integrated storefront pages: homepage, product, collection, about, etc., integrated with host theme tokens, global elements, cart/product functionality and existing app integrations.
Prefer one shared component architecture with adapters/configuration where necessary. Avoid separate code versions unless a demonstrated constraint requires them.

### Performance and isolation
Scope CSS; support theme token mapping; load only assets/interactions required by page components; avoid unnecessary carousel/modal scripts and duplicate global CSS/JS. Audit client themes before deployment. Avoid Dawn-specific coupling.

## 4. Figma and design-system foundation
### Working files
- Current working file: **⭐️ Sort UI 2.0 (Copy)** — key `5CBTO9wf9jhrM6UWpN5ifl`.
- Original Sort UI: `UVlP4B8B0gzFKwprTTRFwT`.
- Koala UI kit reference: `1Tv7oHOWVTx2IfGp4yyTUB`.
Sort UI is the primary visual/component reference for components, states, variants and interaction patterns, not the production architecture authority. The working copy was restarted to simplify foundations and extend only where justified.

### Known variable collection inventory
Previously observed:
- Primitives, Radius, Spacing, Typography, Opacity, Motion — each one `Value` mode.
- Themes — six modes: Light, Brand Light, Brand Primary, Brand Dark, Brand Dark Strong, Dark.

This is only a collection/mode inventory, not a complete audit of values, aliases, bindings or behaviour.

### Token governance
One canonical token source is desired. JSON token data as canonical with controlled Figma import/export and no uncontrolled bidirectional sync was proposed, not approved. Audit variable names/grouping, primitive values/aliases, semantic values across all six modes, component bindings, duplicates and dependencies before changes. Preserve bindings and avoid broad restructuring without a migration plan.

Historical palette references (not assumed current): Brand `#615FFF` (earlier `#4A53FF`), headline foreground `#312C85`, semantic foreground `#0A0A0A`, muted foreground `#626262`, Brand/200 `#C6D2FF`, background `#FCFCFC`, Brand Light background Brand/25, Dark background `#0A0A0A`. Earlier surface preference: Slate/50 first choice, Radix Sand/4 second choice. Reconfirm against current file.

### Slots and compositions
Support default component composition, curated slot compositions and free-form exploration. Distinguish preferred slot values, pre-built compositions and free-form design. Figma slots support design composition; Shopify theme blocks/nested blocks support production composition. Define explicit metadata mapping and supported-child contracts; some design-only slots may not map directly to code. Create reusable compositions only for recurring meaningful patterns.

Candidate Figma component page structure: main published component set, demo examples, usage guidance, related components. Demo frames are educational and not automatically insertable reusable assets; promote only genuinely reusable compositions. Demo-vs-Figma-Spec division remains open.

## 5. Component taxonomy and discovery
Avoid a strict visual parent-child hierarchy for every component. Distinguish:
- content type (what information is represented);
- presentation pattern (card, inline callout, modal, etc.);
- composition context (carousel item, section, product hero, etc.);
- component family (shared structure/implementation lineage);
- use-case category (task/page purpose).

A review is a content/purpose category, not necessarily a card. Review cards were illustrative; generalise this principle across many component types. Use stable canonical IDs, one primary category, multiple use-case tags, component/content type, presentation/composition metadata and relationships to components/sections/templates.

Proposed relationship types: `related_to`, `commonly_paired_with`, `requires`, `alternative_to`, `contains`, `used_within`. V1 should stay simple: primary category, basic tags, stable IDs, related links and family/context links. Defer advanced filters/ranking until justified.

## 6. AI and component documentation
AI should retrieve candidates using task, content, use case and constraints; inspect detailed guidance only for shortlisted components; recognise gaps; propose new/extended components; understand composition rules, limitations, relationships and accessibility; and respect client privacy.

Proposed canonical structured component record with generated views:
1. Discovery summary (ID, name, category, purpose, use cases, tags, composition, status, relationships).
2. Detailed AI guidance (when to use/not use, CRO considerations, constraints, slots, limitations, implementation, accessibility).
3. Human docs (visual demos, examples, rationale, technical details).

Avoid manually maintaining three copies. AI may draft and propose changes, but approved content must not be silently overwritten. Preserve change history and distinguish draft, approved and validated records. Broad CRO research belongs in a separate knowledge base and should be referenced by stable IDs. Full CRO knowledge base is deferred; initial prototypes can use placeholders.

## 7. Documentation site
Planned: sidebar navigation, live previews of actual Liquid components, code and variants, six-mode theme preview, responsive controls, relationships/search, and manual editing with AI-proposed updates. A visible six-mode segmented selector is preferred if usable; dropdown remains an option. Exact interface and technical mechanism require a prototype.

## 8. App integrations
Use a generic vendor-agnostic App Integration Slot in Figma and metadata. Capture purpose, placement, expected functionality/data, integration type, dependencies and fallback. Do not assume arbitrary HTML embeds are supported: Shopify apps may use app blocks, app embeds, snippets, scripts or adapters. Build vendor-specific adapters only for a real client/app test case. Example: subscription options in purchase area with one-time purchase fallback.

## 9. Theme compatibility and client audits
Dawn primary initial baseline; Horizon secondary; custom themes later against real/representative work. Third-party theme market-share estimates previously varied and are not official Shopify statistics or evidence of conversion superiority.

Landing audit: theme/version, routing/rendering, relevant scripts/styles, apps, performance constraints/conflicts. Full storefront audit additionally covers theme structure, global styles/tokens, section/template architecture, product/cart/collection behaviour, customisations and app dependencies. Use repeatable checklists. Validate POC with one landing-page-style and one storefront-integrated section using the same core architecture.

## 10. Team notes and performance evidence
No team/performance data has been supplied. Build capability but leave records empty until real data exists. Never invent results or treat missing evidence as evidence of ineffectiveness. Appropriate empty states: “No team notes yet”, “No experiment results recorded”, “No validated performance insights available yet”. Later experiment records may include project/client, component/section/template IDs, experiment ID, hypothesis, control/variant, primary and guardrail metrics, duration, sample size, result, confidence/limitations and audience/store context. Protect client-confidential data.

## 11. CRO knowledge base — deferred
Potential categories: ecommerce CRO, consumer psychology, health/wellness, experimentation, funnels, compliance and sources. Potential sources: Baymard, CXL, Intelligems, Shopify, AfterSell, FTC, ASA/CAP and relevant research. Maintain source IDs, URLs, dates, evidence, jurisdiction, reliability and review cadence. Separate established findings, emerging findings, agency hypotheses and client-specific findings. Deep Research supports periodic synthesis, not continuous live updating.

## 12. Staged plan
See `ROADMAP.md`: repository governance; resolve open questions and competitor research; audit Figma; finalise architecture/data contracts; Shopify proof of concept; metadata/AI discovery; core components; Figma library; docs site; templates/app adapters; Replo/Instant validation; CRO knowledge base.

## 13. Boundaries
Do not assume historical token values are current. Do not claim a complete Figma audit. Do not turn recommendations into approved decisions. Do not begin production implementation until explicitly authorised. Do not drop unresolved questions or research backlog.
