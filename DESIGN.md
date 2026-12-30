# Visual Design Contract

`DEVELOPING.md` → Preserve existing work is the canonical statement of the
blank-canvas rule — check `app/routes/_index.tsx` and `app/global.css`,
preserve any real UI/brand already there, and only treat the canvas as blank
when those files still show the starter's placeholder. This file does not restate that rule; it records
**this app's** visual direction. The fields below are the source of truth for
that direction: once filled in, read and preserve them on every build; while
they are still empty, the first substantial UI pass fills them in.

## Non-negotiable: impress by default

When this app is still a blank canvas, it must look **spectacular on first
load**, even when the build prompt gives no design direction. "Looks like a
clean, intentional product" is the floor, not the goal. The gray tokens and the
Inter font are placeholders: never ship them as the design.

Take the direction from the first source that has one: the user's explicit
constraints, then an existing brand, design system, Figma file or reference,
then the preset from `ChooseDesignStyle` when that tool is offered, and only
then a direction you choose. The `frontend-design` skill says how to apply each
one and which generic defaults to refuse; its `references/starter-tokens.md`
covers the palette and radius in `app/global.css` (light and dark), which the
Base UI parts follow, and fonts in `app/tokens/tokens.css`.

Execute one direction fully: one visual world, one signature detail, and
focus, hover, empty, loading and dark states that belong to it. Never average
toward generic SaaS. Once a direction is recorded below, preserve and extend it
rather than starting over unless the user asks for a new one.

## Fill in before building the first surface

Once the fields below are filled in, they describe this app's established
visual direction — read and preserve them on every subsequent build; do not
re-derive a new direction. The first UI pass must fill these fields in as
part of that build, not leave them as an empty template.

- Product mode: `operate` | `read` | `persuade` | `experience`
- Audience and cadence:
- Token source (existing brand, `ChooseDesignStyle` preset name, or chosen here):
- Visual world (name + the feeling it creates):
- Palette family + neutral undertone:
- Type treatment:
- Composition:
- Shape language:
- Anti-references (defaults this app must not drift toward):

## Agent-Native is structural, not visual

This shell already meets the Agent-Native contract: data in SQL, actions as the
single source of truth, application state for navigation/selection, and
real-time sync. **Chat and the agent rail are opt-in, not default.** Build the
product UI first. Add an `AgentSidebar`, a full-page chat route, or
`sendToAgentChat` handoffs only when the user asks for agent interaction — and
when you do, follow `agent-native-toolkit` → Agent Surface Contract and
`frontend-design` → Coordinate the UI with the agent so the surfaces are wired
correctly.

## Guardrails

- Keep semantic token names and shared component seams intact; express the
  direction through token _values_, type, spacing, and composition — not by
  forking the design system.
- Density comes from data, not prose. Subtract explanatory chrome; never
  subtract the visual craft that makes the app impressive.
- Compare against real products in the chosen mode, not against the starter.
- Build controls from the Base UI parts; style layout and custom surfaces
  with Tailwind utilities on the elements themselves. The preview reloads
  on every file write, so markup that depends on classes you haven't written
  yet renders unstyled mid-build. If a surface genuinely needs custom CSS in
  `app/global.css`, write it before, or in the same step as, the markup that
  uses it.
