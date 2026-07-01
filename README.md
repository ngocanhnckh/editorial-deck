# Editorial Deck

An [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) for building award-grade, single-file HTML slide decks that read high-class and editorial, never generic or "AI-ish."

It ships a proven horizontal-swipe engine (scroll-snap nav, staggered reveals, optional character-decode headlines and a cursor-reactive dot-field, speaker notes via `N`, print-to-PDF) plus a curated library of complete art-direction "registers." You install one whole register (palette + type pairing + accent + flourish rules), never improvising colours, so the output is always considered.

## What is in here

```
editorial-deck/
├── SKILL.md                 the skill: workflow + hard rules (start here)
├── assets/
│   └── template.html        the seed engine: all CSS classes + JS + 3 marked SWAP points
└── references/
    ├── registers.md         6 complete art-direction systems + the anti-AI contract
    ├── layouts.md           8 paste-ready slide layouts + theme-rhythm rules
    └── checklist.md         P0/P1/P2 self-check + the anti-AI gate
```

## The six registers

Warm Ink (default), Graphite / Cobalt, Bone & Oxblood, Gallery Noir, Newsprint, Botanic. Each is engineered against the usual generated-deck failure modes (gradients-as-fill, glassmorphism, system fonts, emoji icons, all-centred slides).

## Install

This is a Claude Code / Claude Agent skill. Drop the folder into your skills directory:

```bash
git clone https://github.com/ngocanhnckh/editorial-deck.git ~/.claude/skills/editorial-deck
```

Then start a Claude Code session and ask for an "editorial" or "award-winning" deck. The skill activates automatically from its `description`, or invoke it by name.

You can also use `assets/template.html` directly as a standalone starting point: open it in a browser, swap the `:root` block for a register from `references/registers.md`, and fill in slides using `references/layouts.md`.

## Usage summary

1. Read `assets/template.html` end to end, then the three reference files.
2. Pick ONE register by the brief's mood.
3. Copy the template to `index.html`, do the three SWAPs to install the register.
4. Plan the theme rhythm, then paste and fill layouts.
5. Run `references/checklist.md` and the anti-AI gate before shipping.

See `SKILL.md` for the full workflow and hard rules.

## License

MIT. See [LICENSE](LICENSE).
