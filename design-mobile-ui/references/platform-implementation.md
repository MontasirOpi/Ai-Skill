# Platform implementation

Inspect the project's real entry points, design tokens, routing, data contracts and existing localization before choosing widgets. Prefer native accessibility, system insets and supported controls. Use the project’s conventions for layering and state ownership.

| Concern | Kotlin and Jetpack Compose | Flutter | SwiftUI |
| --- | --- | --- | --- |
| Theme and typography | Reuse Material or app theme and semantic color roles. Use dp and sp with system scaling. | Reuse ThemeData, color scheme, text theme, and localization. Use logical pixels and honor text scaling. | Use semantic colors and Dynamic Type text styles. Use points and SF Symbols where appropriate. |
| Screen shell and collections | Use the project’s Scaffold or equivalent and lazy lists. Apply content padding and the correct system or IME insets. | Use Scaffold, SafeArea and lazy or sliver lists. Budget overlay clearance and account for keyboard insets. | Use the existing navigation, tab and sheet system with List or lazy stacks. Use safe-area insets for pinned actions. |
| State | Render immutable screen state and emit events. Wire ViewModel or existing state holder and keep persistence in data layers. | Keep widgets presentation-focused. Reuse the existing Riverpod provider/notifier or other state holder and existing repositories. | Drive views from the project’s observable or state model and use bindings for editable fields. |
| Interaction | Check Semantics, labels, focus and TalkBack. Support system back and test edge-to-edge layouts. | Check Semantics, focus and screen-reader navigation. Exercise small devices, long translations and RTL if supported. | Check VoiceOver labels, selected state, accessibility actions, reduced motion and back or dismiss affordances. |

## Verification scenarios

1. Run the screen from the entry point people use, including a system share or deep link if the feature has one. Exercise the main action, back navigation, input recovery and reopening.
2. Exercise relevant content extremes. Use empty, loading, missing image, error, success, long title, large text, narrow viewport and dark/light surfaces as appropriate.
3. Interact with the last item in each list and the primary action while relevant overlays or keyboard are visible. Confirm safe-area padding, ordering, scroll restoration and visible focus.
4. Check each selected or completed state without relying on color alone. Verify accessible names on icon-only controls and status feedback when it changes.
5. Run the project checks that are available. Use emulator, simulator, browser preview or reliable render evidence when possible and report runtime or visual checks that remain unverified.
