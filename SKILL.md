# Claude Design → SwiftUI Translation Skill

This skill tells Claude Code how to translate HTML/CSS prototypes exported from [Claude Design](https://claude.ai/design) into idiomatic SwiftUI that fits cleanly into an existing iOS codebase.

## Core principle

The goal is NOT a literal transpile. The goal is SwiftUI that a thoughtful iOS engineer would have written if they'd been given the design brief directly. That means:

- Use the repo's existing design tokens, view modifiers, and components. Don't recreate what's already there.
- Adapt web patterns to iOS-native equivalents (`overflow: scroll` → `ScrollView`, modal overlay → `.sheet`, page navigation → `NavigationStack`).
- Prefer semantic SwiftUI layout (`VStack`, `HStack`, `Grid`) over absolute positioning.
- Match the repo's existing naming, file structure, and style conventions.

## Step 1: Reconnaissance (ALWAYS do this first)

Before writing any SwiftUI, read:

1. **The project's existing design system folder** (`DesignSystem/`, `Tokens/`, `Theme/`, or equivalent) — look for color extensions, font extensions, spacing tokens, custom view modifiers.
2. **2–3 existing views in the same feature area** — learn the conventions (property wrapper usage, view composition, file layout, preview style).
3. **The Claude Design HTML export itself** — extract CSS custom properties (`--color-*`, `--font-*`, `--space-*`), layout structure, component boundaries.

If the repo has no existing design system, propose creating minimal extensions (`Color+App`, `Font+App`, `CGFloat+Spacing`) as a first pass and tell the user before writing the view.

## Step 2: Design token extraction

Map CSS custom properties to Swift:

| CSS | Swift target |
|---|---|
| `--color-primary: #5B21B6` | `Color.appPrimary` in `Color+App.swift` |
| `--font-heading: 24px/600/-0.02em` | `Font.appHeading` in `Font+App.swift` |
| `--space-md: 16px` | `CGFloat.Spacing.md = 16` |
| `--radius-lg: 12px` | `CGFloat.Radius.lg = 12` |
| `box-shadow: 0 4px 12px rgba(0,0,0,0.1)` | custom `.appShadow()` view modifier |

If the repo already has equivalents, USE THEM. Do not create parallel token systems. If names differ, the repo's names win.

## Step 3: Layout primitive mapping

| CSS/HTML | SwiftUI |
|---|---|
| `display: flex; flex-direction: row; gap: 12px` | `HStack(spacing: 12)` |
| `display: flex; flex-direction: column; gap: 16px` | `VStack(spacing: 16)` |
| `justify-content: space-between` | `HStack { A; Spacer(); B }` |
| `align-items: center` | `VStack(alignment: .center)` or default |
| `display: grid; grid-template-columns: 1fr 1fr` | `Grid` (iOS 16+) or `LazyVGrid(columns: [GridItem(.flexible()), GridItem(.flexible())])` |
| `position: absolute` | `ZStack` + `.offset` or `.alignmentGuide` — use sparingly |
| `overflow: auto` (short content) | `ScrollView` |
| `overflow: auto` (long lists) | `List` or `LazyVStack` inside `ScrollView` for perf |
| `flex: 1` | `.frame(maxWidth: .infinity)` or `Spacer()` depending on intent |
| `padding: 16px` | `.padding(16)` or `.padding(.md)` if using spacing tokens |
| `border-radius: 12px` | `.clipShape(RoundedRectangle(cornerRadius: 12))` |

## Step 4: Component mapping

| HTML/React | SwiftUI |
|---|---|
| `<button>Text</button>` | `Button("Text") { action }` |
| `<input type="text">` | `TextField("placeholder", text: $binding)` |
| `<textarea>` | `TextField(..., axis: .vertical)` or `TextEditor` |
| `<img src>` | `Image(...)` for bundled, `AsyncImage(url:)` for remote |
| `<a href>` | `Link("label", destination: url)` |
| `<select>` | `Picker(...)` (usually `.menu` style) |
| Custom card component | Custom SwiftUI view in `Components/` |
| Badge / chip | Custom view: padding + background + corner radius, reuse if it exists |

## Step 5: iOS-native adaptations

Web patterns that MUST be adapted, not copied:

- **Hover states** → tap gesture + `@State var isPressed`, OR omit entirely. iOS has no hover. Don't fake it.
- **Tooltips** → `.help()` (macOS/iPadOS only) or omit.
- **Modals / overlays** → `.sheet()`, `.fullScreenCover()`, or `.popover()`. Never recreate a modal with `ZStack` + opacity unless there's a strong design reason.
- **Page navigation** → `NavigationStack` + `NavigationLink`, not stacked views with transitions.
- **Dropdowns** → `Menu` or `Picker`, not custom HTML-style dropdown components.
- **Forms** → `Form` when semantics match; otherwise `ScrollView` with sections.
- **Loading states** → `ProgressView`, not custom spinners unless the design is clearly branded.
- **Toasts / snackbars** → `.alert()` for modal, or a custom toast via `.overlay` + animation. Never block the main thread with them.
- **Right-click / context menus** → `.contextMenu { }` (long-press on iOS).
- **Keyboard shortcuts shown in UI** → usually omit on iOS (keyboard is optional); keep on iPadOS/macOS via `.keyboardShortcut`.

## Step 6: State and interactivity

- Local view state → `@State`.
- Parent-child binding → `@Binding`.
- Shared / cross-view state → `@Observable` (iOS 17+) or `@StateObject` / `@EnvironmentObject` depending on repo convention.
- Don't invent state shapes the design doesn't imply. Mirror what the Claude Design prototype shows, nothing more.
- If interactivity is implied but not specified (e.g., a button with no clear action), stub with `// TODO:` and a comment, not a fabricated action.

## Step 7: Animation

- Default: `.animation(.default, value: state)` on the view or specific modifier.
- For the smooth transitions Claude Design exports often include, lean on `.matchedGeometryEffect` and `.transition(.opacity.combined(with: .move(edge: .bottom)))` for sheet-like behavior.
- Prefer `withAnimation { }` around state changes for user-triggered transitions.
- Don't port CSS keyframe animations literally. Pick the closest SwiftUI idiom.

## Step 8: Output conventions

- One view per file unless views are tightly coupled and small.
- File name matches the primary view type: `CaptureView.swift` contains `struct CaptureView`.
- Import only what's used.
- Add a `#Preview` block with representative state.
- If the view has sub-components used only here, define them in the same file below the main view, marked with `// MARK: - Subviews`.
- Match the repo's documentation-comment style if one exists.

## Step 9: Accessibility

The HTML won't tell you, but SwiftUI should have it. Add:

- `.accessibilityLabel(...)` for icon-only buttons.
- `.accessibilityHint(...)` where the action isn't obvious.
- `.accessibilityElement(children: .combine)` for grouped content.
- Dynamic Type support: use `Font` tokens, not fixed `.system(size:)` unless deliberately.
- Semantic colors from the asset catalog or color extensions, so dark mode works for free.

## Common failure modes to avoid

1. **Divitis** — one `VStack { VStack { VStack { ... } } }` tower per nested `<div>`. Collapse when possible.
2. **Hardcoded values** — every pixel value from the HTML should map to a token or be justified inline.
3. **Recreating existing components** — always check `Components/` (or equivalent) before writing a new `CardView`.
4. **Web-flavored layouts** — absolute positioning everywhere, custom modal implementations, hover-dependent UI. Replace with iOS-native.
5. **Missing accessibility** — iOS users expect VoiceOver to work. Add labels as you write the view, not later.
6. **Ignoring dark mode** — if the repo supports dark mode, use semantic / asset-catalog colors, not hex values.
7. **Ignoring safe areas** — scroll views and full-screen content should respect `.safeAreaInset` or use `.ignoresSafeArea()` deliberately.

## When to push back on the user

Before writing the view, stop and ask if:

- The HTML uses an interaction pattern that doesn't make sense on iOS (right-click menus, hover tooltips as primary UI, keyboard-only flows).
- The design requires data flow the current app architecture doesn't support. Don't invent state machines.
- The design uses a font or color not in the design system. Ask: add to the system, or swap to the nearest existing token?
- The design export is clearly a web page (sticky header, full-bleed hero, horizontal nav bar). iOS apps rarely use these patterns as-is.

When in doubt, propose the iOS-native equivalent and explain the trade-off in one sentence. Don't lecture.
