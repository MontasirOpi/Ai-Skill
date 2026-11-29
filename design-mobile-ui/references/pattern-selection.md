# Pattern selection

Choose one dominant structure per screen. Add supporting patterns when they solve a separate user need. The screen IDs refer to the supplied screenshot audit.

| User need | Pattern and evidence | Validation criterion |
| --- | --- | --- |
| Find a known item quickly | Search-led entry with a clear query summary and contextual filters, Airbnb 051954 and 052009. | Users can search immediately, see applied filters, clear them, and return from details with the query and position intact. |
| Browse curated media or products | A featured image or a short horizontal rail with a peek, Airbnb 051954 and Apple Music 052321. Follow with compact rows if the catalog is large, as in Apple Books 052052. | The visible item communicates what it is without swiping. Horizontal content remains accessible by keyboard or assistive navigation when supported, and important results have a vertical route. |
| Compare locations | Map plus results sheet, Airbnb 052009. | Markers, result count and selected card agree. The list is usable on its own. Keep sheet and map gestures distinct and support collapse, expand and dismiss where applicable. |
| Evaluate one object | Asset-led detail with utility actions and structured evidence, Airbnb 052022, Apple Books 052047, Apple Music 052313. | Title and crucial facts remain understandable with a missing image or long text. Any rating, price or date shown carries clear context. |
| Act while reading detail | Fixed action surface with necessary context, Airbnb 052022. | The action and its prerequisites remain discoverable. Content scrolls fully above the surface. Validate the action’s pending, unavailable, and recovery states. |
| Teach or verify a task | Keep workspace stable and swap its feedback and next action, Brilliant 052148 and 052208. | Show the input and outcome together. Announce completion or error, preserve useful user input, and support retry, replay, explanation or continuation as appropriate. |
| Return to a structured routine | Explicit progress, next step and milestones, Ahead 052240 and 052244. | Current, upcoming, and completed steps are distinct in text or semantics. Opening the app brings the next action into view. |
| Surface a global tool or activity | Separate search or chat when it has a clear identity, Apple Books 052047 and Ahead 052240. Keep an active, ongoing control available, Apple Music 052321. | Each surface has a clear role and selected state. Measure bottom crowding and prevent hidden or blocked controls at narrow widths and large text sizes. |
| Explain a product before asking for input | One outcome per panel with a focused form next, Pool 052416 and 052422. | The demo is understandable without animation. The first input has a clear label, keyboard, validation, accessible advancement, and back behavior. |

## Surface and typography choices

- Use a calm base for discovery and frequent scanning. Put saturation in imagery, status, selection, or a decisive action. On artwork-tinted screens use semantic foreground colors and an opaque fallback whenever the underlying content makes contrast unreliable.
- Choose standard surface, raised panel, sheet and floating control as distinct elevation roles. Give scrolling content bottom clearance equal to the full occupied height of visible overlays plus insets. Verify keyboard and sheet interactions together.
- Pair strong titles with quieter metadata. Display serif is optional for editorial titles and benefit statements. Keep controls and dense rows readable at system font scales.
- Start with the project's spacing and type scales. For a greenfield mobile proposal, consider 16 logical units for outer gutters, 8–12 between related items, and 24 between sections as adjustable defaults. Size Android targets around at least 48 dp and iOS targets around at least 44 pt, with the nearest existing platform pattern taking precedence.
- Animate when movement clarifies the change, such as sheet expansion, saved confirmation, or success feedback. Keep motion optional where it is decorative, respect reduced motion, and preserve the same state and tap path with animation disabled.

## Example adaptation for a social-link saver

- **Share capture**. Enter through the Android Sharesheet with a supported shared link. Show a compact branded capture surface with source, editable title or optional note, and Save. Preserve the URL if platform detection or metadata fails. Use a clear success state, and handle existing links and unsupported payloads with a specific message. Treat this surface as a product design derived from the user’s requirements. Pool’s supplied screen demonstrates reopening a source inside an onboarding preview.
- **Library**. Open on a searchable list with filters for source and content type. Use compact rows with a source fallback, title or recognizable URL, and a relevant secondary line. A preview image can lead when it helps identification. When the user returns from detail, restore the query, filters and scroll position.
- **Detail**. Give the title, note and source enough space. Make Open original the primary action. Handle an unavailable source app via a browser fallback when the URL can be opened, and give a recoverable message when launch fails. Keep edit, copy link and delete in secondary locations appropriate to how often users need them.
- **Visual direction**. Compose a neutral library with one brand accent for selection and Save. Add source indicators as small labels or symbols. Keep optional branded illustration on empty or onboarding screens where it can explain how to save the first link. Use the project’s own assets and typography.
