---
name: editorial-deck
description: Build award-grade, single-file HTML slide decks that always read high-class and editorial — never generic or "AI-ish." Ships a proven horizontal-swipe engine (scroll-snap nav, staggered reveals, optional character-decode headlines + cursor-reactive dot-field, speaker notes via N, print-to-PDF) plus a curated library of complete art-direction "registers" (Warm Ink, Graphite/Cobalt, Bone & Oxblood, Gallery Noir, Newsprint, Botanic). You install one whole register, never improvise colours, so output is always considered. Use when the user wants a striking, modern, "wow" / award-winning pitch, company, research, or product deck, asks for an editorial / high-craft / non-template slide design, or to reuse this engine in a new palette. Generalized from the Signal/YITEC deck. Not for plain corporate templates — this is the expressive, high-craft option.
---

# Editorial Deck

A single-file, horizontal-swipe HTML deck with a proven engine and a **curated
set of complete art-direction registers**. The anti-"AI-ish" guarantee is
structural: you never pick colours or fonts à la carte — you **install one whole
register** (palette + type pairing + accent + flourish rules), then fill
opinionated layouts. Every register is engineered against the generated-deck
failure modes (gradients, glassmorphism, system fonts, emoji, all-centred slides).

## Resource map

```
editorial-deck/
├── SKILL.md                ← you're reading this
├── assets/
│   └── template.html       ← seed: engine + all classes + 3 marked SWAP points (READ + COPY FIRST)
└── references/
    ├── registers.md        ← 6 complete art-direction systems + the anti-AI contract (READ EARLY)
    ├── layouts.md          ← 8 paste-ready slide layouts + theme-rhythm rules
    └── checklist.md        ← P0/P1/P2 + the anti-AI gate (gate before emit)
```

## Workflow

### 0 — Pre-flight (before any other tool)
Read `assets/template.html` end-to-end (the `<style>` AND the `<script>`), then
`references/registers.md` (especially the anti-AI contract), then
`references/layouts.md`, then `references/checklist.md`.

### 1 — Choose a register
Pick ONE register from `registers.md` by the brief's *mood* (or the default Warm
Ink). If the user gave brand colours, use the brand-override rule — nearest
register, rebind only `--accent` + ink tones, keep its type pairing. State which
register you chose and why in one line; the user redirects cheaply here.

### 2 — Copy the seed & install the register
Copy `assets/template.html` to the project root as `index.html` (fresh name if
`index.html` exists and must be preserved). Set the `<title>` and the `.brand`
wordmark. Then do the three swaps from the register: **SWAP 1** fonts `<link>`,
**SWAP 2** the whole `:root` block, **SWAP 3** the JS accent fallback. (Default
Warm Ink needs no swap.) Never add raw hex outside `:root` + the SWAP-3 line.

### 3 — Plan rhythm BEFORE writing slides
Pick the slide count (6 lightning / 8–10 pitch / 12–18 longer) and write the
theme rhythm as a list (see `layouts.md`). Show it to the user. Enforce: no 3+
same theme in a row; ≥1 `hero light` and ≥1 `hero dark` at 8+ slides; a breath
slide every 3–4.

### 4 — Paste & fill
For each planned slide, paste the matching layout from `layouts.md`, set
`data-screen-label` / `data-section` / `data-notes`, and replace every
`[REPLACE]` with real, specific copy. Reserve `data-scramble` for cover & close
(and only if the register permits the decode); `<canvas class="field">` for
hero-center breath slides only (and only if the register permits the dot-field);
exactly one `<em>` italic word per headline.

### 5 — Self-check
Run `references/checklist.md`. Every P0 passes or you fix it. Then the anti-AI
gate — fix anything under 4/5. Spot-check rhythm:
`grep -o 'class="slide[^"]*"' index.html`.

### 6 — Emit
Emit one `<artifact>` wrapping `index.html` only if you wrote it this turn (skip
on edit-only turns). One sentence before it, stop after `</artifact>`.

## Hard rules

- **Install ONE register wholesale.** Never invent colours/fonts. That single
  rule is what keeps every deck high-class instead of generic.
- **Theme class on every slide** (`light`|`dark`|`hero light`|`hero dark`). No bare `class="slide"`.
- **Don't rewrite the `<script>`.** The five modules (nav, reveal, decode, field, notes) are proven against the iframe preview. Edit only slide markup, `:root`, and the 3 swaps.
- **No `scrollIntoView()`** — it breaks the embedded preview.
- **One `<em>` italic word per headline; one accent, twice max per slide.**
- **Content slides are left-aligned** (rail + ghost numeral); only breath slides centre. A deck where everything is centred reads as a template.
- **No gradients-as-fill, glassmorphism, emoji icons, system fonts, or shadow-everywhere.** See the anti-AI contract in `registers.md`.
- **No filler / no invented metrics.** Honest placeholder beats a fake stat.
- **Speaker notes** in `data-notes` on every slide; press **N** to view.
