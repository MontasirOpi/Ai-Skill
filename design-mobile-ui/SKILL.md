---
name: design-mobile-ui
description: Analyze mobile app screenshots, compare UI and UX design patterns, and turn references or product requirements into original mobile screen specs or implementation. Use for screenshot audits, flow redesigns, design systems, and mobile UI builds in Jetpack Compose, Flutter, SwiftUI, or the project’s existing stack.
---

# Design Mobile UI

## Choose the deliverable

- **Audit** when asked to analyze or compare. Cover each distinct reference screen and provide a cross-app comparison with specific trade-offs.
- **Design** when asked for a screen, flow, design system, or implementation prompt. Produce an original, buildable specification. Use any references as evidence for pattern selection.
- **Implement** when asked to build or edit an app. Inspect the project, reuse its theme, components, routes, and state patterns, and implement through the normal entry point. Follow the requested platform and scope.

## Audit the references

1. Inventory by app, screen purpose, and visible state. Assign stable IDs, collapse exact duplicates, and separate materially different states. If an attachment is unavailable, flag its ID and work from the available evidence.
2. Trace what someone notices first, what decision they can make, what action follows, and what remains visible while scrolling. Examine layout, hierarchy, typography roles, spacing rhythm, color roles, imagery, surfaces and elevation, iconography, navigation, control placement, feedback, and content density. Identify screen-specific behavior only when supported.
3. Distinguish **Observed**, **Inferred**, and **Proposed**. Screenshots support claims about visible appearance. Use tentative language for gestures, transitions, hidden states, and flow relationships. Treat source pixels as image units, not dp or pt. Use role names for typography and color unless exact values are available from a reliable source.
4. Record each pattern as **screen evidence → job it serves → trade-off → where to adapt it**. Group shared patterns across apps. Separate system UI and screenshot attribution from the app’s design.
5. Use [Screenshot audit](references/screenshot-audit.md) for the six supplied app references and [Pattern selection](references/pattern-selection.md) to evaluate fit for a new screen.

## Design an original flow

1. Define the user’s goal, entry point, main action, and completion state. Prioritize the data or visual that helps them decide. Adapt patterns by task and use the project’s own colors, typography, imagery, icons, and layout rhythm. Keep the result visually distinct from proprietary references.
2. Choose a screen structure for the task. Use compact rows for repeated lookup, photos for visual choice, maps for location-led decisions, and explicit progress for an ordered task. Keep the primary action easy to identify. Let secondary controls recede, except when actions serve equally important goals.
3. Specify screens in flow order. For each, give the top-to-bottom layout, data hierarchy, components and token roles, primary and secondary actions, navigation and back behavior, and relevant states. Record transitions as trigger, resulting state, and recovery where applicable.
4. Cover entering and returning, loading, empty, partial content, error and retry, success, and disabled states as relevant. Add permission, offline, keyboard, external-app fallback, or destructive-action recovery when the flow calls for them. Keep content and controls reachable around safe areas, system bars, and pinned surfaces.
5. Give design decisions as proposed token roles and values in logical units. Prefer existing tokens. Check contrast across media and translucent surfaces, touch targets, text scaling, screen-reader labels and focus, reduced motion, and wrapping with long localized text. Pair color with a label, icon, shape, or position for important states.

## Implement and verify

- Use [Platform implementation](references/platform-implementation.md) when turning the spec into code. Keep screenshot-derived presentation separate from navigation, data, and business rules.
- Exercise the primary flow from its real entry point. Check relevant state changes and recovery, a compact width, large text, keyboard and system insets, and at least one long title or metadata value. Compare screenshots or rendered UI when tooling permits. Report which checks ran and any gaps in verification.
- Deliver the requested audit or screen spec, or summarize the shipped changes with verification. Keep observations traceable to screen IDs and group implementation decisions around user-facing behavior.
