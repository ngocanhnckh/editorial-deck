# Editorial Deck — register library

A **register** is a complete, pre-considered art-direction system: a font
pairing, a full palette, an accent, and flourish guidance. You do **not** invent
colours or pick fonts à la carte — that is exactly how decks drift into generic
AI-slop. You **install one register wholesale** via the three swaps in
`assets/template.html`, then never touch hex downstream.

Pick the register from the brief's *mood*, not at random. If the user named
brand colours, start from the closest register and rebind only `--accent` +
the two ink tones to their brand — keep the register's type pairing and rhythm.

---

## The anti-AI contract (why these decks don't look generated)

A deck fails the moment it could have come from any template generator. Every
register below is engineered against these failure modes — keep them dead:

- **No purple→blue gradients, no glassmorphism, no neon-on-dark "SaaS hero."**
  One flat accent on a considered paper/ink ground. Gradients only ever appear
  as the dot-field, never as a fill.
- **Never ship system/default fonts.** Always load the register's four faces.
  A deck in Arial/Helvetica/“Inter everywhere” reads as a draft.
- **No emoji as icons. No clip-art. No drop-shadow on everything.** Shadow is
  reserved for the notes panel only.
- **Asymmetry by default.** Content slides are *left-aligned* with a ghost
  numeral and index rail. Only *breath* slides centre. A deck where every slide
  is centred reads as a template.
- **One accent, twice max per slide. One `<em>` serif-italic word per headline.**
  Restraint is the whole signal of taste.
- **Oversized display type + generous negative space.** Editorial decks are
  confident: big headline, lots of air, one idea per slide.
- **Real, specific copy.** No lorem, no "Feature One / Feature Two", no invented
  metrics. An honest placeholder beats a fake stat.
- **Hairline borders, not boxes everywhere.** 1px rules in the register's border
  tone. Rounded-pill-everything is banned; corners are `--radius-md` at most.

If a slide would look at home in a default Google-Slides theme, it is wrong.

---

## How to install a register

1. Choose one register below by mood.
2. **SWAP 1** — replace the `<link>` in the seed `<head>` with this register's
   font line.
3. **SWAP 2** — replace the entire `:root { … }` block with this register's
   token block.
4. **SWAP 3** — set the dot-field JS fallback string to this register's accent
   hex (the `|| '#…'` line).
5. Honour the register's **flourish notes** (which kinetic moves fit its mood).

The `--radius-*` and `--motion/--ease` lines are identical in every block —
geometry and timing are constant across registers; only colour and type change.

---

## 1 — Warm Ink (Ember)   ·  *default*

**Mood:** confident editorial-tech, "frontier lab" polish. Research, AI, thesis
decks, founder pitches that want warmth without softness. *This is the seed's
built-in register — no swap needed if you want this one.*

**SWAP 1**
```html
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400..800&family=Inter+Tight:ital,wght@0,400;0,500;0,600;1,400&family=Instrument+Serif:ital@0;1&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

**SWAP 2**
```css
:root {
  --bg:          #efe6d6;  --surface:     #f7f0e3;
  --paper-dk:    #16130d;  --surface-dk:  #221d15;
  --fg:          #1b1712;  --fg-on-dk:    #f3ebda;
  --muted:       #847866;  --muted-on-dk: #a1957f;
  --border:      #ddd1ba;  --border-dk:   #3a3326;
  --accent:      #fb4d1a;
  --accent-soft: color-mix(in oklab, var(--accent), transparent 80%);
  --accent-hover:color-mix(in oklab, var(--accent), black 10%);
  --font-display: "Bricolage Grotesque", "Segoe UI", system-ui, sans-serif;
  --font-serif:   "Instrument Serif", "Iowan Old Style", Georgia, serif;
  --font-body:    "Inter Tight", -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
  --font-mono:    "JetBrains Mono", ui-monospace, Menlo, monospace;
  --radius-sm: 8px; --radius-md: 14px; --radius-pill: 9999px;
  --motion-base: 240ms; --ease: cubic-bezier(.2,.7,0,1); --ease-std: cubic-bezier(.2,0,0,1);
}
```

**SWAP 3** → `|| '#fb4d1a'`
**Flourishes:** decode headline + dot-field both fit (the "resolving" metaphor is
native here). Use freely per the layout rules.

---

## 2 — Graphite (Cobalt)

**Mood:** cool, precise, modern-engineering. Developer tools, infra, fintech,
data products. Reads as crisp and exact — the antidote to a generic SaaS pitch.

**SWAP 1**
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&family=Newsreader:ital@0;1&family=Space+Grotesk:wght@400..700&display=swap" rel="stylesheet">
```

**SWAP 2**
```css
:root {
  --bg:          #eceef1;  --surface:     #f6f7f9;
  --paper-dk:    #0e1116;  --surface-dk:  #161b22;
  --fg:          #11151b;  --fg-on-dk:    #e6eaf0;
  --muted:       #5d6b7a;  --muted-on-dk: #8a97a6;
  --border:      #d6dbe2;  --border-dk:   #232b35;
  --accent:      #2f6bff;
  --accent-soft: color-mix(in oklab, var(--accent), transparent 80%);
  --accent-hover:color-mix(in oklab, var(--accent), black 10%);
  --font-display: "Space Grotesk", "Segoe UI", system-ui, sans-serif;
  --font-serif:   "Newsreader", Georgia, serif;
  --font-body:    "Inter", -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
  --font-mono:    "JetBrains Mono", ui-monospace, Menlo, monospace;
  --radius-sm: 8px; --radius-md: 14px; --radius-pill: 9999px;
  --motion-base: 240ms; --ease: cubic-bezier(.2,.7,0,1); --ease-std: cubic-bezier(.2,0,0,1);
}
```

**SWAP 3** → `|| '#2f6bff'`
**Flourishes:** decode fits (technical). Dot-field reads as a data grid — good.
Keep the grid feeling rigorous; favour `cols-4` and `pipeline`.

---

## 3 — Bone & Oxblood

**Mood:** heritage luxury, editorial print, considered craft. Studios, wineries,
architecture, fashion, anything "old-money modern." High-contrast serif display.

**SWAP 1**
```html
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400..700;1,9..144,400..600&family=JetBrains+Mono:wght@400;500&family=Spectral:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet">
```

**SWAP 2**
```css
:root {
  --bg:          #f1ece2;  --surface:     #f7f3ea;
  --paper-dk:    #211613;  --surface-dk:  #2c1f1a;
  --fg:          #1c1714;  --fg-on-dk:    #efe6d9;
  --muted:       #7a6a5d;  --muted-on-dk: #ab9a8b;
  --border:      #ddd2c2;  --border-dk:   #41312a;
  --accent:      #8c2f23;
  --accent-soft: color-mix(in oklab, var(--accent), transparent 80%);
  --accent-hover:color-mix(in oklab, var(--accent), black 10%);
  --font-display: "Fraunces", "Iowan Old Style", Georgia, serif;
  --font-serif:   "Fraunces", Georgia, serif;
  --font-body:    "Spectral", Georgia, serif;
  --font-mono:    "JetBrains Mono", ui-monospace, Menlo, monospace;
  --radius-sm: 6px; --radius-md: 10px; --radius-pill: 9999px;
  --motion-base: 240ms; --ease: cubic-bezier(.2,.7,0,1); --ease-std: cubic-bezier(.2,0,0,1);
}
```

**SWAP 3** → `|| '#8c2f23'`
**Flourishes:** **skip the decode** (it reads techy, wrong for heritage) — leave
bookend headlines as plain `.h-hero` without `data-scramble`. Dot-field is OK but
sparse; consider dropping it for pure typographic breath slides. Tighter radii.

---

## 4 — Gallery Noir (Gold)

**Mood:** gallery / high-fashion, dark-leaning, restrained gold. Luxury brands,
events, premium hardware, film. Grotesque headline against a Garamond italic.

**SWAP 1**
```html
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400..800&family=Cormorant+Garamond:ital,wght@0,600;1,500&family=Inter+Tight:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

**SWAP 2**
```css
:root {
  --bg:          #e9e6df;  --surface:     #f2efe9;
  --paper-dk:    #0c0b08;  --surface-dk:  #161410;
  --fg:          #16140f;  --fg-on-dk:    #ece7db;
  --muted:       #6f685c;  --muted-on-dk: #9a9282;
  --border:      #d6d1c6;  --border-dk:   #2a261d;
  --accent:      #c9a24b;
  --accent-soft: color-mix(in oklab, var(--accent), transparent 80%);
  --accent-hover:color-mix(in oklab, var(--accent), black 10%);
  --font-display: "Archivo", "Segoe UI", system-ui, sans-serif;
  --font-serif:   "Cormorant Garamond", Georgia, serif;
  --font-body:    "Inter Tight", -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
  --font-mono:    "JetBrains Mono", ui-monospace, Menlo, monospace;
  --radius-sm: 6px; --radius-md: 10px; --radius-pill: 9999px;
  --motion-base: 240ms; --ease: cubic-bezier(.2,.7,0,1); --ease-std: cubic-bezier(.2,0,0,1);
}
```

**SWAP 3** → `|| '#c9a24b'`
**Flourishes:** lead with **dark** slides (open and close on `hero dark`). Gold is
delicate — use it once per slide, never twice. Decode is fine on dark bookends.

---

## 5 — Newsprint (Swiss Vermillion)

**Mood:** International Typographic Style, archival, near-monochrome + one red.
Journalism, research, manifestos, B2B that wants gravitas. Grid-disciplined.

**SWAP 1**
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500&family=JetBrains+Mono:wght@400;500&family=Libre+Franklin:wght@400;600;700;900&family=Newsreader:ital@0;1&display=swap" rel="stylesheet">
```

**SWAP 2**
```css
:root {
  --bg:          #f4f2ec;  --surface:     #faf8f3;
  --paper-dk:    #14110d;  --surface-dk:  #201b15;
  --fg:          #161514;  --fg-on-dk:    #f0ece2;
  --muted:       #6b6660;  --muted-on-dk: #9a948a;
  --border:      #ddd8cc;  --border-dk:   #322b22;
  --accent:      #e1361d;
  --accent-soft: color-mix(in oklab, var(--accent), transparent 80%);
  --accent-hover:color-mix(in oklab, var(--accent), black 10%);
  --font-display: "Libre Franklin", "Helvetica Neue", Arial, sans-serif;
  --font-serif:   "Newsreader", Georgia, serif;
  --font-body:    "Inter", -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
  --font-mono:    "JetBrains Mono", ui-monospace, Menlo, monospace;
  --radius-sm: 4px; --radius-md: 6px; --radius-pill: 9999px;
  --motion-base: 240ms; --ease: cubic-bezier(.2,.7,0,1); --ease-std: cubic-bezier(.2,0,0,1);
}
```

**SWAP 3** → `|| '#e1361d'`
**Flourishes:** **minimal** — Swiss design distrusts decoration. Drop the
dot-field; keep the decode on the cover only (not the close). Lean on the rail,
the ghost numeral, and rules. Near-flat radii. Heavy display weight (900).

---

## 6 — Botanic (Forest)

**Mood:** calm-premium, organic, unhurried. Wellness, sustainability, climate,
food, healthcare. Pale sage ground, deep forest ink, a single green signal.

**SWAP 1**
```html
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz@1,9..144&family=Hanken+Grotesk:wght@400..800&family=Inter+Tight:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

**SWAP 2**
```css
:root {
  --bg:          #eef0e9;  --surface:     #f5f6f0;
  --paper-dk:    #11150c;  --surface-dk:  #1a1f12;
  --fg:          #15190f;  --fg-on-dk:    #e8ecdd;
  --muted:       #6a7060;  --muted-on-dk: #939c84;
  --border:      #d8dccf;  --border-dk:   #2a3020;
  --accent:      #2f6b3f;
  --accent-soft: color-mix(in oklab, var(--accent), transparent 80%);
  --accent-hover:color-mix(in oklab, var(--accent), black 10%);
  --font-display: "Hanken Grotesk", "Segoe UI", system-ui, sans-serif;
  --font-serif:   "Fraunces", Georgia, serif;
  --font-body:    "Inter Tight", -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
  --font-mono:    "JetBrains Mono", ui-monospace, Menlo, monospace;
  --radius-sm: 10px; --radius-md: 16px; --radius-pill: 9999px;
  --motion-base: 240ms; --ease: cubic-bezier(.2,.7,0,1); --ease-std: cubic-bezier(.2,0,0,1);
}
```

**SWAP 3** → `|| '#2f6b3f'`
**Flourishes:** dot-field fits (organic, breathing). Skip the decode — too
mechanical for this mood; use plain bookend headlines. Slightly rounder radii.

---

## Brand-colour override (when the user gives you hex)

Don't abandon the system. Start from the nearest register by mood, then rebind
**only**: `--accent` (their primary), and if needed `--paper-dk` / `--bg` to
their darkest / lightest brand neutrals. Keep the register's font pairing, the
border tones, and the muted tones — those are what hold the editorial quality.
Recompute the SWAP 3 fallback to match the new `--accent`. Never let a brand
colour leak outside `:root`.
