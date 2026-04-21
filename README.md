# claude-design-swiftui

> Turn [Claude Design](https://claude.ai/design) HTML exports into idiomatic SwiftUI that fits your existing iOS codebase.

Claude Design reads your codebase, iterates on mockups in real time, and exports beautiful prototypes. What it doesn't do is output SwiftUI — every finished design hands off as HTML/CSS/React. For iOS-native teams, that leaves a manual port step between "looks right" and "ships."

This repo is the port step, in a prompt.

## What this is

A [Claude Code](https://claude.ai/code) skill file (`SKILL.md`) that translates Claude Design HTML exports into idiomatic SwiftUI while respecting your existing app's conventions — design tokens, view modifiers, naming, and iOS-native patterns (scroll, sheet, navigation).

Drop it into any iOS repo, reference it from your `CLAUDE.md`, and run Claude Code against a Claude Design export. You get SwiftUI that matches your codebase, not a literal transpile of web primitives.

## Why this exists

- Claude Design outputs React/HTML. Native iOS teams ship SwiftUI.
- Naive HTML → SwiftUI translation produces web-flavored iOS apps: absolute positioning, div-soup view hierarchies, hover states that don't exist on touch.
- A good translation is 80% convention-matching and 20% platform adaptation. Both belong in a prompt, not in your head every time.

## How to use

**1. Copy `SKILL.md` into your iOS repo.** Typical location: `docs/skills/claude-design-swiftui.md`.

**2. Reference it from your project's `CLAUDE.md`:**

```md
## Translating Claude Design exports

When asked to translate a Claude Design HTML export to SwiftUI,
follow the guidance in `docs/skills/claude-design-swiftui.md`.
Always do the reconnaissance step before writing code.
```

**3. Export your design from Claude Design** as HTML. Save it somewhere in the repo, e.g. `design-exports/capture-screen.html`.

**4. Run Claude Code:**

```
Translate design-exports/capture-screen.html to SwiftUI.
The resulting view should live at Sources/App/Views/CaptureView.swift
and reuse existing design tokens in Sources/App/DesignSystem/.
```

**5. Review and iterate** in chat: "use LazyVStack instead of VStack here, the list is long", "swap the custom modal for a .sheet", etc.

## What's in the box

| File | What it does |
|---|---|
| `SKILL.md` | The actual translation logic — design token extraction, layout mapping, iOS-native adaptations, convention-matching, common failure modes. |
| `examples/` | Placeholder for worked examples. Each will have the HTML input, SwiftUI output, and the prompt that produced it. First example (Brain capture screen) coming soon. |

## Example

Working on Brain (my personal iOS AI OS, currently private) as the reference redesign. Landing soon in `examples/brain-capture-screen/`.

## Roadmap

- [x] Core translation skill
- [ ] Worked example: Brain capture screen
- [ ] Worked example: list/detail pattern
- [ ] Worked example: onboarding flow with animations
- [ ] Jetpack Compose variant (`claude-design-compose`)
- [ ] CLI wrapper for one-shot conversion (maybe, if there's pull)

## Contributing

PRs welcome — especially additional worked examples. If you translate a Claude Design export using this skill and the output is good, drop the before/after in `examples/` and open a PR.

If the skill produces bad output for your case, open an issue with the HTML export and the generated SwiftUI. That's the fastest way to harden the prompt.

## Credits

Built by [@JanicsJophles](https://github.com/JanicsJophles) while redesigning Brain with Claude Design + Claude Code.

## License

MIT
