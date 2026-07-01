# Editorial Deck — layout library

Eight paste-ready `<section class="slide">` blocks. Copy the one you need into
the seed body, set its `data-screen-label`, `data-section`, and `data-notes`,
then replace every `[REPLACE]`. The seed already ships 01–06 as working
examples — these are the full menu. They are **register-agnostic**: the same
markup looks right in every register because all colour/type comes from `:root`.

**Every slide MUST carry a theme class** (`light` | `dark` | `hero light` |
`hero dark`). Bare `class="slide"` is a regression.

---

## The signature moves (what makes this editorial, not a recolour)

1. **Serif-italic emphasis word.** Wrap exactly ONE word per headline in `<em>` —
   it switches to the register's serif italic in the accent colour. This
   display-meets-serif tension is the core identity. One per headline, never two.
2. **Decode headline** (`data-scramble`) — reserve for the **cover and closing**
   headlines only, and only in registers whose flourish notes allow it (some
   registers say skip it). Overusing it kills the effect.
3. **Dot-field** (`<canvas class="field">`) — only on **hero center / breath
   slides** (cover, big-stat, quote, close), and only where the register allows.
   Never on a content slide with a grid.
4. **Index rail + ghost numeral** — only on **content slides** (not center ones).
   The `.ghost` numeral and `.rail-num` must match the slide number.
5. **One accent, twice max.** Eyebrow tick + one card rule, or the italic word +
   the stat number. Never three accent hits on one slide.

---

## A — Cover (hero light center)

```html
<section class="slide hero light center" data-section="Intro" data-screen-label="01 Cover"
  data-notes="...">
  <canvas class="field" aria-hidden="true"></canvas>
  <p class="eyebrow reveal" style="--d:0">[REPLACE] Kicker</p>
  <h1 class="h-hero reveal" style="--d:1" data-scramble>[REPLACE] The promise.</h1>
  <p class="lead reveal" style="--d:2">[REPLACE] One framing sentence.</p>
  <div class="covermeta reveal" style="--d:3">
    <div class="cm"><span class="cm-k">[REPLACE]</span><span class="cm-v">[REPLACE]</span></div>
    <div class="cm"><span class="cm-k">[REPLACE]</span><span class="cm-v">[REPLACE]</span></div>
    <div class="cm"><span class="cm-k">[REPLACE]</span><span class="cm-v">[REPLACE]</span></div>
  </div>
</section>
```

## B — Card grid (light or dark)

`cols-2` | `cols-3` | `cols-4`; add `tight` for 6 cards. `.c-nb` label is optional.

```html
<section class="slide light" data-section="[REPLACE]" data-screen-label="0X Title" data-notes="...">
  <span class="ghost">0X</span>
  <div class="rail reveal" style="--d:0"><span class="rail-num">0X</span><span class="rail-line"></span></div>
  <p class="eyebrow reveal" style="--d:0">[REPLACE]</p>
  <h2 class="h-xl reveal" style="--d:1">[REPLACE] Headline with one <em>italic</em> word.</h2>
  <div class="grid cols-3 reveal" style="--d:2">
    <div class="card"><span class="c-nb">[REPLACE]</span><h3>[REPLACE]</h3><p>[REPLACE]</p></div>
    <div class="card"><span class="c-nb">[REPLACE]</span><h3>[REPLACE]</h3><p>[REPLACE]</p></div>
    <div class="card"><span class="c-nb">[REPLACE]</span><h3>[REPLACE]</h3><p>[REPLACE]</p></div>
  </div>
</section>
```

## C — Big stat (hero dark center, breath slide)

```html
<section class="slide hero dark center" data-section="Proof" data-screen-label="0X Big stat" data-notes="...">
  <canvas class="field" aria-hidden="true"></canvas>
  <p class="eyebrow reveal" style="--d:0">[REPLACE]</p>
  <div class="stat-num reveal" style="--d:1">[REPLACE]<span class="unit">+</span></div>
  <p class="stat-caption reveal" style="--d:2">[REPLACE] What the number means.</p>
</section>
```

## D — Pipeline / process (light or dark)

```html
<section class="slide light" data-section="[REPLACE]" data-screen-label="0X Process" data-notes="...">
  <span class="ghost">0X</span>
  <div class="rail reveal" style="--d:0"><span class="rail-num">0X</span><span class="rail-line"></span></div>
  <p class="eyebrow reveal" style="--d:0">[REPLACE]</p>
  <h2 class="h-md reveal" style="--d:1">[REPLACE] In <em>four</em> passes.</h2>
  <div class="pipeline reveal" style="--d:2">
    <div class="step"><span class="nb">01</span><h3>[REPLACE]</h3><p>[REPLACE]</p></div>
    <div class="step"><span class="nb">02</span><h3>[REPLACE]</h3><p>[REPLACE]</p></div>
    <div class="step"><span class="nb">03</span><h3>[REPLACE]</h3><p>[REPLACE]</p></div>
    <div class="step"><span class="nb">04</span><h3>[REPLACE]</h3><p>[REPLACE]</p></div>
  </div>
</section>
```

## E — Pull quote / principle (hero light center, breath slide)

```html
<section class="slide hero light center" data-section="Principle" data-screen-label="0X Principle" data-notes="...">
  <canvas class="field" aria-hidden="true"></canvas>
  <div class="quote-mark reveal" style="--d:0">&ldquo;</div>
  <p class="quote-text reveal" style="--d:1">[REPLACE] The positioning sentence.</p>
  <p class="quote-author reveal" style="--d:2">— [REPLACE]</p>
</section>
```

## F — Name grid (dark) — logos, stack, partners

```html
<section class="slide dark" data-section="[REPLACE]" data-screen-label="0X Stack" data-notes="...">
  <span class="ghost">0X</span>
  <div class="rail reveal" style="--d:0"><span class="rail-num">0X</span><span class="rail-line"></span></div>
  <p class="eyebrow reveal" style="--d:0">[REPLACE]</p>
  <h2 class="h-md reveal" style="--d:1">[REPLACE] One <em>italic</em> word.</h2>
  <div class="namegrid reveal" style="--d:2">
    <div class="name">[REPLACE]<span>[REPLACE] category</span></div>
    <!-- repeat 8–12 cells -->
  </div>
</section>
```

## G — Tag list (light or dark) — industries, topics, scope

```html
<section class="slide dark" data-section="[REPLACE]" data-screen-label="0X Tags" data-notes="...">
  <span class="ghost">0X</span>
  <div class="rail reveal" style="--d:0"><span class="rail-num">0X</span><span class="rail-line"></span></div>
  <p class="eyebrow reveal" style="--d:0">[REPLACE]</p>
  <h2 class="h-md reveal" style="--d:1">[REPLACE] Across <em>seven</em> things.</h2>
  <div class="taglist reveal" style="--d:2">
    <span class="tag">[REPLACE]</span><span class="tag">[REPLACE]</span><!-- ... -->
  </div>
</section>
```

## H — Close / CTA (hero dark center, breath slide)

```html
<section class="slide hero dark center" data-section="Start" data-screen-label="0X Close" data-notes="...">
  <canvas class="field" aria-hidden="true"></canvas>
  <p class="eyebrow reveal" style="--d:0">[REPLACE]</p>
  <h2 class="h-hero reveal" style="--d:1" data-scramble>[REPLACE] The ask.</h2>
  <p class="lead reveal" style="--d:2">[REPLACE] What happens next.</p>
  <div class="contact reveal" style="--d:3">
    <span class="accentlink">[REPLACE] url</span><span>[REPLACE] phone/email</span>
  </div>
</section>
```

---

## Theme rhythm — decide BEFORE writing slides

Write the rhythm out first, e.g. a 12-slide deck:

```
01 hero light center  Cover        (decode + field)
02 light              Who          (grid)
03 dark               Why now      (grid)
04 light              What we do    (grid cols-4)
05 hero dark center   Big stat     (field)
06 light              Selected work (grid cols-3 tight)
07 dark               Quotes       (grid)
08 light              Capabilities  (grid cols-3 tight)
09 dark               Stack        (namegrid)
10 light              Process      (pipeline)
11 hero light center  Principle    (field)
12 hero dark center   Close        (decode + field)
```

Rules:
- **No 3+ of the same theme in a row.**
- At 8+ slides, include **≥1 `hero light`** AND **≥1 `hero dark`**.
- A breath slide (hero center) every 3–4 content slides.
- `data-scramble` only on slides 1 and last (and only if the register allows).
  `field` only on hero-center slides (and only if the register allows).

Slide numbers are 1-indexed. Tag every slide with `data-screen-label="0X Name"`
and `data-section="..."` (the folio reads `data-section`).
