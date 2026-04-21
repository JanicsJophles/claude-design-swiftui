# Examples

Worked examples of Claude Design HTML → SwiftUI translations using the skill in `../SKILL.md`.

Each example directory contains:

```
example-name/
├── README.md              # Context, prompt used, notes on the output
├── input.html             # Claude Design export
├── Output.swift           # Final SwiftUI view
└── screenshots/           # Canvas view, Claude Code session, on-device
```

## Coming soon

- [ ] `brain-capture-screen/` — voice-first capture view redesign for Brain
- [ ] `brain-insights-timeline/` — structured intelligence panel
- [ ] `list-detail-pattern/` — generic pattern most apps need

## Contributing an example

If you translate a Claude Design export using this skill and the output is clean, PR a new directory here. Include:

1. The HTML export (sanitize any sensitive content).
2. The prompt you gave Claude Code.
3. The resulting `.swift` file.
4. A short README explaining what made this case interesting (what the skill got right, what needed follow-up prompts, any iOS-native adaptations worth calling out).

This is how the skill gets better — real examples expose gaps faster than speculation.
