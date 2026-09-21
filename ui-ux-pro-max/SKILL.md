---
name: ui-ux-pro-max
description: "UI/UX design intelligence for Flutter (Dart) mobile apps. Use this skill whenever the task changes how a screen, widget, or flow looks, feels, moves, or is interacted with: building or refactoring screens, bottom sheets, dialogs, forms, lists, cards, navigation, themes (ThemeData / ColorScheme / ThemeExtension), dark mode, RTL/localization layout, animations, loading/empty/error states, accessibility (Semantics, text scaling), or reviewing Flutter UI code for polish and usability. Also use when the user says a screen looks 'unprofessional', 'off', or 'inconsistent', even if they don't mention design. Covers 50+ styles, 160+ palettes, 57 font pairings, 99 UX guidelines, and 25 chart types via a searchable CLI, plus Flutter-specific rules. Skip for pure business logic, API/data layers, or non-visual work."
---

# UI/UX Pro Max — Flutter Edition

Design guidance for Flutter apps (Material 3 first, Cupertino where platform idiom matters). Every rule below maps to a concrete Flutter API, so output should be copy-paste-ready Dart, not generic advice.

**Decision test:** if the change alters how a feature looks, feels, moves, or is tapped, use this skill. Otherwise skip it.

---

## Workflow

Do only the steps the task needs. A small widget fix does not need a design system.

| Task | Steps |
|------|-------|
| New app / new module / new screen family | 1 → 2 → 3 (if needed) → 4 |
| Single new widget or screen inside an existing design | 3 (`ux`, `style`) → 4 |
| Review or fix existing UI | Skip to **Rules** and **Pre-Delivery Checklist** |
| Pick style / color / font | 2 |

**1. Analyze.** Extract: product type, audience and usage context (commute, one-handed, low bandwidth), style keywords, and which languages/directions (LTR/RTL) the app must support. Stack is always Flutter.

**2. Generate a design system** (new projects or new module families only):

```bash
python3 scripts/search.py "<product> <industry> <keywords>" --design-system -p "Project Name"
# persist for reuse across sessions:
python3 scripts/search.py "<query>" --design-system --persist -p "Project Name" [--page "checkout"]
```

Persisted output lives in `design-system/MASTER.md`. Page overrides live in `design-system/pages/<page>.md` and win over MASTER. When building a page, read MASTER first, then check for a page file.

**3. Deep-dive searches** (only for what is still undecided):

```bash
python3 scripts/search.py "<keyword>" --domain <style|color|typography|ux|chart|landing|product|google-fonts> [-n 5]
```

**4. Flutter stack guidance:**

```bash
python3 scripts/search.py "<keyword>" --stack flutter
```

Then implement. Translate the result into `ThemeData` tokens first, widgets second (see **Theme Foundation**).

---

## Priority Order

Fix higher rows before polishing lower ones.

| # | Category | Impact | Must have | Avoid |
|---|----------|--------|-----------|-------|
| 1 | Accessibility | CRITICAL | 4.5:1 contrast, `Semantics` labels, text scaling to 200% | Icon-only buttons with no label, fixed-height text containers |
| 2 | Touch & Interaction | CRITICAL | 48×48dp targets, 8dp gaps, pressed feedback, loading state on async buttons | Tiny `GestureDetector` icons, silent taps |
| 3 | Performance | HIGH | `const`, builder lists, scoped rebuilds, sized images | Rebuilding whole screens, `Column` + `map` for long lists |
| 4 | Style consistency | HIGH | One style, one icon set, theme tokens | Mixed filled/outline icons, emoji as icons, ad-hoc colors |
| 5 | Layout & Responsive | HIGH | `SafeArea`, no overflow at 320dp and 200% text, tablet/landscape | Hardcoded widths/heights, `RenderFlex overflow` |
| 6 | Navigation | HIGH | Predictable back, state preserved, ≤5 bottom destinations | Silent stack resets, modal-as-navigation |
| 7 | Typography & Color | MEDIUM | Type scale from `TextTheme`, semantic colors | Raw `Color(0xFF…)` in widgets, gray-on-gray |
| 8 | Animation | MEDIUM | 150–300ms, transform/opacity, reduced-motion respected | Decorative motion, animating layout size |
| 9 | Forms & Feedback | MEDIUM | Visible labels, inline error under field, correct keyboard type | Placeholder-only labels, errors only in a top banner |
| 10 | Charts & Data | LOW | Legends, tooltips, non-color cues | Color-only meaning |

---

## Theme Foundation (do this before any screen)

Centralize everything so widgets never contain raw values.

```dart
ThemeData buildTheme(Brightness b) {
  final scheme = ColorScheme.fromSeed(seedColor: kBrandSeed, brightness: b);
  final base = ThemeData(useMaterial3: true, colorScheme: scheme);
  return base.copyWith(
    textTheme: base.textTheme.apply(fontFamily: kFontFamily),
    extensions: const [AppSpacing(), AppRadii()],   // ThemeExtension<T>
    filledButtonTheme: FilledButtonThemeData(
      style: FilledButton.styleFrom(minimumSize: const Size.fromHeight(52)),
    ),
    inputDecorationTheme: InputDecorationTheme(
      border: OutlineInputBorder(borderRadius: BorderRadius.circular(12)),
    ),
  );
}
```

- Build light and dark together with `ColorScheme.fromSeed(brightness:)`, or hand-tune both schemes. Never invert colors.
- Put spacing, radii, elevation, and non-Material semantic colors (success, warning, price-drop) in `ThemeExtension`s.
- Spacing scale: `4, 8, 12, 16, 24, 32, 48` as `const` values. Nothing else.
- Read colors via `Theme.of(context).colorScheme.*` and text via `Theme.of(context).textTheme.*`. Never hardcode.
- Use `color.withValues(alpha: 0.5)` (Flutter 3.27+); `withOpacity` is deprecated.
- Fonts: declare in `pubspec.yaml` (bundled) for offline reliability; use `google_fonts` only when runtime download is acceptable. For Arabic/multi-script apps, pick one family with full coverage or set explicit per-locale fallbacks.

---

## Rules by Category

### 1. Accessibility (CRITICAL)
- `color-contrast` — 4.5:1 normal text, 3:1 large text and icons. Verify both themes separately.
- `semantics-label` — Wrap icon-only controls: `IconButton(tooltip: 'Search', …)` (tooltip doubles as label) or `Semantics(label: …, button: true)`.
- `semantics-merge` — Group a card's fragments with `MergeSemantics` so a screen reader reads one item, not five.
- `semantics-exclude` — `ExcludeSemantics` for purely decorative images/icons.
- `text-scaling` — Support `MediaQuery.textScalerOf(context)` up to ~2.0. Never fix text-container heights; use `constraints: BoxConstraints(minHeight:)`, `Flexible`, `Wrap`. Never override the scaler to `noScaling`.
- `reduced-motion` — Check `MediaQuery.disableAnimationsOf(context)`; set durations to `Duration.zero` or skip decorative motion.
- `color-not-only` — Pair error/success color with an icon or text.
- `focus-order` — Reading order equals visual order; use `FocusTraversalGroup` / `OrdinalSortKey` only when the default is wrong.
- `escape-routes` — Every sheet, dialog, and multi-step flow has a visible close/back.

### 2. Touch & Interaction (CRITICAL)
- `touch-target` — Minimum `kMinInteractiveDimension` (48dp). For smaller visuals, wrap in `InkResponse`/`IconButton` with padding, or `ConstrainedBox(minWidth: 48, minHeight: 48)`.
- `touch-spacing` — ≥8dp between adjacent tappables.
- `press-feedback` — Use `InkWell`/`FilledButton`/`ListTile` (ripple) inside a `Material`. If using `GestureDetector`, add your own pressed state. Feedback within 100ms.
- `loading-button` — Disable during async (`onPressed: loading ? null : submit`) and show a small `CircularProgressIndicator` inside the button. Prevent double submits.
- `gesture-alternative` — Never gesture-only for critical actions (swipe-to-delete needs a visible button too).
- `gesture-conflict` — Avoid horizontal drags inside horizontally scrolling parents and near the system back-swipe edge.
- `haptics` — `HapticFeedback.selectionClick()` for toggles/selection, `lightImpact()` for confirmations. Sparingly.
- `disabled-state` — Real disabled semantics (`onPressed: null`), reduced emphasis (0.38–0.5 alpha), not just gray paint.

### 3. Performance (HIGH)
- `const-widgets` — Mark every possible widget/constructor `const`. Enable `prefer_const_constructors` lint.
- `scoped-rebuilds` — Split large `build` methods into small widget classes (not helper methods that return widgets). Keep reactive scopes tight: with GetX, wrap the smallest subtree in `Obx`/`GetBuilder(id:)` rather than the whole screen; with Riverpod use `ref.watch(provider.select(...))`.
- `lists` — Use `ListView.builder` / `SliverList.builder` / `GridView.builder` for anything dynamic. Give `itemExtent` or `prototypeItem` when rows are uniform. Never `Column(children: list.map(...))` for long lists; never `shrinkWrap: true` inside a scroll view for big lists (use slivers).
- `images` — Always size network images. Use `cacheWidth`/`cacheHeight` or `cached_network_image` with `memCacheWidth`. Declare `width/height` or `AspectRatio` to prevent layout jump. Provide `errorBuilder` and a placeholder.
- `repaint` — `RepaintBoundary` around expensive, frequently animating subtrees (maps, shimmer, carousels). Avoid `Opacity` on large subtrees; prefer `FadeTransition` / `AnimatedOpacity`. Avoid `saveLayer` triggers (`ClipRRect` with `antiAlias` on scrolling content, big `BackdropFilter`).
- `media-query` — Use `MediaQuery.sizeOf(context)` / `paddingOf` / `textScalerOf` (aspect-specific) instead of `MediaQuery.of(context)` to avoid unnecessary rebuilds.
- `async-ui` — Never block the UI isolate; use `compute`/`Isolate.run` for heavy JSON parsing or sorting large result sets (e.g. hundreds of flight offers).
- `skeletons` — For loads >300ms show skeletons that match the final layout (`skeletonizer`, `shimmer`) rather than a lone spinner.
- `debounce` — Debounce search-as-you-type (300ms) and throttle scroll listeners.
- `frame-budget` — Target <16ms per frame. Profile with DevTools in **profile mode**, never debug mode.

### 4. Style Selection (HIGH)
- `style-match` — Match style to product type (`--design-system` recommends).
- `consistency` — One style across all modules of the app family.
- `no-emoji-icons` — Use `Icons.*`/`CupertinoIcons`/an SVG icon set (`flutter_svg`, `lucide_icons`), never emoji.
- `icon-consistency` — One icon family, one stroke weight, one size token set (`16/20/24/32`). Don't mix filled and outline at the same hierarchy level.
- `elevation-scale` — Use Material 3 surface tint / `elevation` tokens consistently; no random `BoxShadow` values.
- `platform-adaptive` — Use `.adaptive` constructors (`Switch.adaptive`, `CircularProgressIndicator.adaptive`) or `Platform`-aware sheets when iOS idiom matters; otherwise stay consistent Material 3.
- `single-primary-cta` — One `FilledButton` per screen; secondary actions use `OutlinedButton`/`TextButton`.
- `blur-purpose` — `BackdropFilter` only to signal background dismissal, and keep it off scrolling lists.

### 5. Layout & Responsive (HIGH)
- `safe-area` — Wrap screens in `SafeArea` (or use `Scaffold` with proper `bottomNavigationBar`/`extendBody` handling). Bottom CTAs add `MediaQuery.paddingOf(context).bottom`.
- `keyboard-inset` — Scrollable forms + `resizeToAvoidBottomInset`; CTA stays reachable via `SingleChildScrollView` with `padding: EdgeInsets.only(bottom: MediaQuery.viewInsetsOf(context).bottom)` or `Scaffold` handling.
- `no-overflow` — Test at 320dp width, 200% text, and landscape. Use `Expanded`/`Flexible`, `Wrap`, `Text(maxLines, overflow: ellipsis)` with a way to see full text where meaningful.
- `responsive` — `LayoutBuilder` / `MediaQuery.sizeOf` with breakpoints `600 / 840 / 1200` (Material window size classes). Constrain content with `ConstrainedBox(maxWidth: 600–720)` on tablets; never stretch paragraphs edge to edge.
- `scroll-padding` — Give scroll views bottom padding equal to any floating bar/FAB height so the last item isn't hidden.
- `no-nested-scroll` — Avoid vertical scrollables inside vertical scrollables; use `CustomScrollView` + slivers.
- `spacing-scale` — Use the token scale only (4/8/12/16/24/32/48).

### 6. Typography & Color (MEDIUM)
- `type-scale` — Use `textTheme` roles (`headlineSmall`, `titleMedium`, `bodyMedium`, `labelLarge`). Body ≥14sp (16sp preferred for reading), line height 1.4–1.6.
- `weight-hierarchy` — Headings 600–700, body 400, labels 500.
- `semantic-color` — Use `colorScheme.primary/onPrimary/surface/onSurface/error/…` plus extension tokens. Zero raw hex in widgets.
- `dark-mode` — Desaturated tonal variants, separate contrast check, visible dividers in both themes.
- `numbers` — Prices, timers, and table columns use tabular figures: `TextStyle(fontFeatures: [FontFeature.tabularFigures()])`. Format via `intl` (`NumberFormat.simpleCurrency`, `DateFormat`) with the active locale.
- `truncation` — Prefer wrapping to truncation. When truncating, keep full text reachable.

### 7. Animation (MEDIUM)
- `duration` — 150–300ms micro-interactions, ≤400ms transitions. Exit ≈ 60–70% of enter.
- `easing` — `Curves.easeOutCubic` entering, `easeInCubic` exiting, `Curves.fastOutSlowIn` for Material movement. Avoid `linear` for UI motion.
- `implicit-first` — Prefer implicit widgets (`AnimatedContainer`, `AnimatedSwitcher`, `AnimatedOpacity`, `TweenAnimationBuilder`) over hand-managed controllers. Use explicit controllers only for choreography; always `dispose()` them.
- `cheap-properties` — Animate opacity/transform (`FadeTransition`, `SlideTransition`, `ScaleTransition`). Avoid animating size/padding that forces relayout of large trees.
- `hero` — `Hero` for shared-element continuity (thumbnail → detail). Unique tags.
- `stagger` — 30–50ms between list items via `Interval` curves. Animate 1–2 focal elements per view.
- `interruptible` — Never block input during an animation.
- `scale-feedback` — Press scale 0.95–1.0 via `AnimatedScale`, restored on release; must not shift siblings' layout.
- `token-consistency` — Define `Durations`/`Curves` constants once and reuse.

### 8. Forms & Feedback (MEDIUM)
- `labels` — Visible `labelText` per field; hint is supplementary only.
- `error-placement` — `errorText` under the field, text states cause + fix. Validate on blur or submit (`AutovalidateMode.onUserInteraction` after first interaction), not per keystroke.
- `keyboard-type` — `keyboardType` (`emailAddress`, `phone`, `number`), `textInputAction` (`next`/`done`), `autofillHints` with `AutofillGroup`, `textCapitalization` for names.
- `focus-flow` — `FocusNode`/`onFieldSubmitted` chain fields; on submit error, focus the first invalid field.
- `input-height` — ≥48dp fields.
- `password-toggle` — Show/hide `suffixIcon` with tooltip.
- `submit-feedback` — Loading → success/error. Errors include a recovery action (retry/edit).
- `snackbar-toast` — `SnackBar` 3–5s for non-critical; don't steal focus; provide Undo for destructive actions.
- `confirm-destructive` — Confirm dialog with danger-colored action, visually separated from the primary.
- `unsaved-changes` — Guard with `PopScope(canPop: false, onPopInvokedWithResult: …)` (replaces `WillPopScope`).
- `empty-error-states` — Every list/screen has designed empty, error (with retry), and offline states.
- `timeouts` — Show clear timeout feedback with retry.

### 9. Navigation (HIGH)
- `back-behavior` — Predictable back; preserve scroll, filters, and inputs (`PageStorageKey`, `AutomaticKeepAliveClientMixin`, `IndexedStack`/`StatefulShellRoute` for tabs).
- `bottom-nav` — `NavigationBar` (M3) with 3–5 destinations, icon **and** label, active state clearly highlighted. Top-level only.
- `no-stack-reset` — Don't silently pop to root or reset the stack.
- `deep-links` — Key screens reachable by route/deep link (`go_router` or named routes with arguments).
- `modal-vs-nav` — Sheets/dialogs are for focused tasks, not primary navigation. Sheets: drag handle + swipe-down + close affordance (`showModalBottomSheet(isScrollControlled: true, useSafeArea: true)`).
- `predictive-back` — Support Android predictive back; don't intercept back without `PopScope`.
- `nav-consistency` — Same navigation placement on every page.

### 10. Charts & Data (LOW)
- Match chart to data (trend → line, comparison → bar, ≤5 categories for pie). `fl_chart` / `syncfusion_flutter_charts`.
- Legend visible, tooltips on tap, axis units, direct labels for small sets, patterns/shapes in addition to color, locale-aware numbers, empty and error states, `Semantics` summary of the chart's key insight.
- Aggregate >1000 points; provide drill-down and a table alternative.

---

## Internationalization & RTL (check whenever the app is multilingual)

- Use `EdgeInsetsDirectional`, `AlignmentDirectional`, `BorderRadiusDirectional`, `PositionedDirectional` instead of left/right variants.
- Icons that imply direction (back arrows, chevrons, progress) must mirror: `Icon(…, textDirection:)` or `Directionality`-aware icons; `matchTextDirection: true` for image icons.
- Never concatenate translated strings; use ARB placeholders/plurals (`intl`/`flutter_gen`).
- Give text room to grow 30–40% for translations (German, Russian) and check Arabic line height/diacritics clipping.
- Format dates, numbers, and currency per locale; keep tabular figures.
- Test every screen in both directions plus the longest language before delivery.

---

## Booking & Transactional Flows (search → results → details → checkout)

- **Multi-step progress:** show step indicator (`Stepper`/custom) and allow back without losing entered data.
- **Search forms:** default sensible values, remember recent searches, swap/origin-destination affordances, date pickers with clear range selection, bottom sheets for pickers.
- **Results lists:** skeleton first, then staggered fade-in. Sticky filter/sort bar. Price uses tabular figures and aligns right (or start in RTL). Show currency explicitly.
- **Price integrity:** show a total early, mark changes ("price updated") with icon + text, never silently change amounts.
- **Timers/expiry:** countdown with clear label; announce via `Semantics(liveRegion: true)` sparingly.
- **Checkout:** one primary CTA pinned above the safe area, disabled+spinner while submitting, idempotent against double taps, clear error with retry, success screen that offers next actions.
- **Trust:** show refund/cancellation rules near the CTA; never hide fees behind expandable sections.

---

## Anti-Patterns (never ship)

- Raw `Color(0xFF…)`, magic numbers for spacing, or hardcoded `TextStyle(fontSize:)` in widgets.
- `Container` with only `color`/`padding` (use `ColoredBox`/`Padding`), `GestureDetector` for buttons, `Opacity` wrapping large trees.
- Helper methods returning widgets in large screens (split into classes so `const` and element reuse work).
- Whole-screen `Obx`/`setState` for small state changes.
- `SizedBox(height: 700)`-style layout, fixed-height text boxes, unbounded `Column` inside scroll views.
- Hardcoded left/right in RTL-capable apps.
- `Navigator.popUntil(root)` as a shortcut; `WillPopScope`; `withOpacity`.
- `print`/debug banners left visible; missing `dispose()` of controllers, focus nodes, and text controllers.

---

## Pre-Delivery Checklist

**Visual**
- [ ] No emoji icons; one icon family, consistent size/stroke
- [ ] Only theme tokens (`colorScheme`, `textTheme`, spacing/radii extensions), zero raw hex
- [ ] Light and dark both checked; dividers, disabled, and pressed states visible in each

**Interaction**
- [ ] Targets ≥48dp with ≥8dp gaps; pressed feedback within 100ms
- [ ] Async buttons show loading and block double taps
- [ ] Destructive actions confirmed or undoable; no gesture-only critical actions

**Layout**
- [ ] No overflow at 320dp width, 200% text scale, and landscape
- [ ] `SafeArea` and keyboard insets handled; last list item not hidden by fixed bars
- [ ] Tablet width constrained; content uses breakpoints

**Accessibility**
- [ ] Contrast ≥4.5:1 (3:1 large/icons) in both themes
- [ ] All icon-only controls have tooltip/semantic label; decorative elements excluded
- [ ] Reduced motion respected; color never the only signal

**Performance**
- [ ] `const` everywhere possible; builder lists; scoped reactive rebuilds
- [ ] Images sized and cached with error/placeholder builders
- [ ] Controllers/nodes disposed; profiled in profile mode if the screen is heavy

**I18n**
- [ ] Directional insets/alignments; direction-aware icons
- [ ] No concatenated strings; locale-formatted numbers/dates/currency
- [ ] Verified in RTL and the longest translation