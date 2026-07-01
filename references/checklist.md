# Editorial Deck — self-review checklist

Run this after writing the deck, before emitting. **Every P0 must pass.**

## P0 — must pass (blockers)

- [ ] A register from `references/registers.md` is fully installed: SWAP 1 (fonts
      `<link>`), SWAP 2 (whole `:root` block), SWAP 3 (JS accent fallback) all done
      and consistent. No mixed-register leftovers (e.g. old font name in `:root`).
- [ ] Every `.slide` has a theme class (`light`/`dark`/`hero light`/`hero dark`).
      `grep -o 'class="slide[^"]*"' index.html` — no bare `class="slide"`.
- [ ] No 3+ of the same theme in a row.
- [ ] At 8+ slides: at least one `hero light` AND one `hero dark`.
- [ ] Every slide has a unique `data-screen-label="0X Name"` and a `data-section`.
- [ ] Speaker notes (`data-notes`) on every slide if the brief wants notes.
- [ ] `:root` is the only place raw hex appears, EXCEPT the single SWAP-3 JS
      fallback. Check: `grep -nE '#[0-9a-fA-F]{3,8}' index.html` should only hit
      the `:root` block and that one JS line, and that line must match `--accent`.
- [ ] No `scrollIntoView(` calls (breaks the iframe). The only hit allowed is the
      comment in the nav script.
- [ ] The `<script>` block is the seed's verbatim — nav/reveal/decode/field/notes
      modules unmodified. (You only edit slide markup, `:root`, and the 3 swaps.)
- [ ] `data-scramble` appears on the cover/closing headlines only — AND the chosen
      register's flourish notes permit it (some say skip the decode).
- [ ] `<canvas class="field">` appears only on `hero ... center` breath slides —
      AND the register permits the dot-field.
- [ ] `#deck-counter` static fallback matches the real slide count.

## P1 — strongly should

- [ ] Exactly ONE `<em>` serif-italic emphasis word per headline (never two).
- [ ] One accent colour, used at most twice per slide.
- [ ] Every `[REPLACE]` is gone. No lorem, no "Feature One", no invented metrics —
      if you lack a real number, use an honest placeholder, not a fake stat.
- [ ] `--d:` stagger indices ascend 0,1,2,3 within each slide.
- [ ] Headlines use `.h-hero`/`.h-xl`/`.h-md`; body uses `.lead`. No ad-hoc sizes.
- [ ] Card counts that fit the grid: cols-2 → 2/4, cols-3 → 3/6, cols-4 → 4.

## P2 — polish

- [ ] Section names in the folio (`data-section`) read as a clean narrative arc.
- [ ] Breath slides genuinely give the eye a rest (one idea, lots of space).
- [ ] Dark and light slides alternate with intent, not randomly.
- [ ] Tested at a narrow width — grids collapse cleanly (responsive rules in seed).

## The anti-AI gate (the whole point of this skill)

Score 1–5, **fix anything < 4**. If it could pass for a default template, it fails.

1. **Register integrity** — does it read as ONE installed register, or did colours
   / fonts drift into an unconsidered mix? Could you name the register on sight?
2. **No generated-look tells** — zero purple→blue gradients, glassmorphism, emoji
   icons, system fonts, drop-shadows-everywhere, or all-centred slides.
3. **Hierarchy** — one obvious landing point per slide; oversized display + air.
4. **Specificity** — every word/number specific to THIS brief, not filler.
5. **Restraint** — one accent twice max, one italic word per headline, one
   flourish per breath slide. Taste = what you left out.

## Theme-rhythm spot-check

```bash
grep -o 'class="slide[^"]*"' index.html
```

Read the list top to bottom. If you see the same theme 3× in a row, swap one.
If an 8+ deck has no `hero dark` or no `hero light`, promote a slide.
