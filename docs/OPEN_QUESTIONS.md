# Open Questions — do not drop during handoffs

## OQ-001 — Generalise component taxonomy beyond review cards
**Status:** Needs decision. Review cards were only an easy example; similar distinctions may apply to many component types. Determine a general model for content type, presentation pattern, composition context, component family and use case, with examples across multiple component families and a pragmatic V1 scope.

## OQ-002 — Figma demos versus Figma Specs
**Status:** Needs decision. Do demo sections and Figma Specs overlap? Decide what belongs on the canvas, in Specs, external docs and component metadata. Aim for minimal duplication and a clear division of responsibility.

## OQ-003 — Shadcn Design research
**Status:** Not started; high priority. Sources: https://www.shadcndesign.com/docs and https://sortui.dev/docs. Inspect nested docs for DS Manager, Figma kit, Registry, Figma plugin, Agent Skills, Components, Pro Blocks, Icons and Themes. Understand end-to-end workflows; compare with Shopify-first/Figma-led/AI-ready plan; identify adopt/adapt/reject/investigate ideas. Deliver sourced report, workflow map, comparison and recommendations.

## OQ-004 — Other design-system docs research
**Status:** Deferred until OQ-003 is complete.
- Create UI: https://createui.co/docs — inspect Getting Started, Components, Blocks, Foundation, AI tabs and nested horizontal navigation; include Agent Skills.
- Frames X: https://react.cocokits.com/?path=/docs/getting-started-welcome--docs
- Radix Themes: https://www.radix-ui.com/themes/docs/overview/getting-started
- Radix Primitives: https://www.radix-ui.com/primitives/docs/overview/introduction
- AffectUI: https://www.affectui.com/docs/introduction — include Agent Skills/AI guidance.
- Blank: https://useblank.design/docs/getting-started/introduction
Deliver a comparison with reusable structures/workflows and recommendations.

## OQ-005 — Canonical token source and Figma sync
**Status:** Needs decision. JSON canonical with controlled import/export was proposed, not approved. Compare formats, Figma Variables, Tokens Studio and round-trip/migration constraints.

## OQ-006 — Component metadata schema/generated views
**Status:** Needs decision. Define canonical record, generated discovery/AI/human views, lifecycle, approval and manual editing workflow.

## OQ-007 — Docs preview architecture
**Status:** Needs decision. Proposal is preview actual Liquid components rather than a separate React implementation. Requires POC/hosting decision.

## OQ-008 — Six-mode theme selector
**Status:** Needs decision. Visible segmented selector preferred if usable; dropdown alternative. Decide during docs prototype.

## OQ-009 — Demo versus reusable composition policy
**Status:** Needs decision. Demo frames are educational, not automatically reusable. Define promotion criteria and coordinate with OQ-002.

## OQ-010 — Implementation scope/order
**Status:** Deferred until research and architecture. Approve POC scope before code implementation.
