# WalkieTalkie — Website · Handoff

**Last updated:** 2026-07-25
**Location:** `~/Documents/DEX/walkietalkie-case-study/`
**Preview:** Node static server on port **4599** (see §2)

> **Read this first.** The original case-study handoff (`HANDOFF.md`) was **moved to `../_archive-case-study/` on
> 2026-07-17** to keep the deployable folder clean. It is frozen at
> **2026-07-14** — it predates the light theme, both home variants, the shared nav frame, video autoplay,
> the Dex links and the new footer. It's still useful for the *original* design-system rationale
> (why `#151515`, why 3 type sizes, the round-1/2/3 restyle history). Where the two disagree, **this file wins.**

The site is a dark, Apple-inspired marketing + case-study site for **WalkieTalkie**
(*"Wispr Flow meets Strava for building a tour"* — walk a route, talk naturally, AI turns it into an
immersive audio tour).

---

## 1. Status at a glance

**Two pages, sharing one design system.** The trials are over — 2026-07-17 resolved both open decisions.

| Page | Route | What it is | State |
|---|---|---|---|
| `index.html` | `/` | The home page (**this is the former `home-trial-2`**, Vision Pro-inspired) | ✅ Live |
| `product-story.html` | `/product-story` | The 7-section case study | ✅ Done — user calls this "perfect" |

**Decided 2026-07-17**
- ✅ **Home page = the old `home-trial-2`**, renamed to `index.html` and now served at `/`. The old "coming soon"
  `index.html` is gone. All cross-page download links are now **`/#download`**.
- ✅ **Dark wins** for the product story. The light option is retired.
- 🗄 `home-trial.html`, `trial-light.html` and the old coming-soon `index.html` were **archived, not deleted**, to
  `~/Documents/DEX/_archive-case-study/`. This folder is not a git repo, so that archive is the only copy —
  `trial-light.html` in particular is a full session's work on the light theme. Don't clear it casually.

**Open TODO**
- ⏳ **Real assets** — the 3 walk/talk/capture clips. (Hero film DONE; the download files are DONE — see below.)
- ✅ **Get-the-app buttons are LIVE** (2026-07-23). Each platform has **two side-by-side** buttons — `Download APK`
  / `Download ZIP` (the app file) + `Android Setup Guide` / `iOS Setup Guide` (the install PDF). All four are
  `download`-attributed, served from `assets/downloads/`. No unlinked buttons remain. See §6 for the layout details.
- ⏳ Accent yellow is **baked into the videos/promos**; a future accent change needs a re-export.

---

## 2. How to run

Static, no build step. Tiny Node server (Node builtins only).

- **Claude Code preview:** launch config **`case-study`** in `../.claude/launch.json`.
- **Manually:** `node server.js` → http://localhost:4599

**Routes:** `/` → `index.html` · `/product-story` → `product-story.html`. Everything else is served by filename.
`server.js` also does HTTP range requests so video seeking works.

> ⚠️ Don't use `python -m http.server` — the sandboxed python3 can't read under `~/Documents`. Node works.

---

## 3. File structure

```
walkietalkie-case-study/
├── index.html            # THE home page, ex-home-trial-2 (served at /)
├── product-story.html    # the case study (served at /product-story)
├── css/styles.css        # THE shared design system — both pages link it
├── js/main.js            # reveal, scrollspy, timebar, video autoplay + controls,
│                         #   footer wordmark glide-in
├── server.js             # static server + /product-story route + video range support
├── fonts/inter-var.woff2
├── handoff-website.md    # this file
└── assets/
    ├── og-image.png  ← the Open Graph / Twitter share card (1200×630), both pages
    ├── logos/  combination.svg (nav) · left-aligned.svg (product-story hero)
    │            oneliner_yellow.svg (footer + home hero) · favicon.svg
    ├── video/  trailer.mp4(+jpg) · tour-preview.mp4(+jpg) · admin-tool.mp4(+jpg)
    │            hero-home.mp4(+jpg)  ← the real home hero film
    ├── img/    promo_2.png · 4 chart SVGs (02-challenge, 04a+04b-strategy, 07a-impact)
    │            05-sketch-app.png · 05-sketch-admin.png  ← Execution wireframe sketches
    └── downloads/  WalkieTalkie-Android.apk (56 MB) · WalkieTalkie-iOS.zip (1.7 MB)
                 Install-WalkieTalkie-{Android,iOS}.pdf  ← behind the Get-the-app buttons
```

> ⚠️ **The `assets/downloads/` files are ~58 MB (mostly the APK) and push the folder to ~144 MB.** They were
> **copied in** from `~/Documents/DEX/website apps/` (Android/ and iOS/) — the server refuses paths outside its
> root, so they had to live inside the site to be served/deployed. If those source files are updated, re-copy.
> The iOS "download" is the **project source zip** (build-it-yourself via Xcode), not an installable app — Apple
> doesn't allow sideload-by-link. That's why its steps and PDF are Mac + Xcode instructions.

**Every file above is referenced by the live site** — verified 2026-07-17 by scanning each asset against both
HTML files + `styles.css` + `main.js`, then curling each one for a 200. If you add an asset, keep that true.

```
~/Documents/DEX/_archive-case-study/     # retired 2026-07-17, NOT under version control
├── home-trial.html                # home trial 1 (Grindset-inspired)
├── trial-light.html               # light-theme twin of product-story
├── index.html                     # the old "coming soon" home
├── product-story-prev.html        # the product story BEFORE the 2026-07-21 rewrite (see §5)
├── product-story-trial.html       # palette-reduction trial, PROMOTED to styles.css 2026-07-23
├── index-trial.html               # palette-reduction trial, PROMOTED 2026-07-23
├── HANDOFF.md                     # the ORIGINAL 2026-07-14 handoff (design-system rationale)
├── assets/logos/
│   ├── combo_yellow.svg           # unused (996K, part-raster 3.2:1 lockup)
│   ├── walkie_talkie_oneline.svg  # the old footer mark, superseded by oneliner_yellow.svg
│   ├── walkie-talkie_text.svg     # orphaned 2026-07-17 when the #contact CTA box was removed
│   ├── walkie-talkie_icon.svg     # favicon until 2026-07-22
│   └── icon_tilt_yellow.svg       # favicon for ONE day (276K raster), replaced by favicon.svg
├── assets/video/
│   └── hero-placeholder.mp4       # the Apple Vision Pro trailer — third-party, never ship it
└── assets/img/
    ├── workflow-timeline.png      # first cut of the 02 Challenge Gantt (PNG), superseded
    ├── workflow-timeline.svg      # 2nd cut, superseded by 02-challenge-production-gantt.svg
    ├── 04c-strategy-impact-vs-effort.svg  # placed then removed 2026-07-20
    └── 02-challenge-production-gantt_updated.svg  # superseded by the _final cut 2026-07-22
```

**Architecture rule that matters:** `index.html` links `css/styles.css` and then adds a **page-scoped
`<style>` block** for its own layout only. Colours, type, radius, spacing all come from the shared tokens —
never hardcoded. That's why a token change propagates everywhere.

---

## 4. Shared design system (`css/styles.css`)

Unchanged from the original: **bg `#151515`**, **accent `#f4f211`**, grey `#97968f`, but text is now `#f1eee5` (warmed),
**3 type sizes (12 / 17 / 24)**, 3 weights, radius 10/16/16/20/999, reveal `0.9s cubic-bezier(.16,1,.3,1)`.
See `../_archive-case-study/HANDOFF.md` §4 for the *why* behind those.

### What's new / changed since 2026-07-14

| Thing | Value | Note |
|---|---|---|
| `--frame` | **1300px** | Shared content frame the **top nav aligns to** |
| `--frame-pad` | **30px** | Inner gutter inside that frame |
| `--content` | 950px | Still the product-story reading width (unchanged) |
| `.btn` padding | **11px 22px** | reduced |
| `.sitebar__cta` padding | **7px 17px** | nav button ~43px tall. A 4px trim was tried 2026-07-17 and **reverted** — 7 is the settled value |
| `::selection` | **removed** | Back to browser-default blue — see §6 |
| `.footer` padding + gap | **both `--s7` (48px)** | 2026-07-17: all THREE vertical gaps are the same 48px — see §6. `--gutter` on the sides because the footer is full-bleed on both pages |
| `.footer__oneline` | `width: min(100%, 876px)` | → **~73px tall**, identical on every page |
| `.footer` stacking | `position: relative; z-index: 55; background: var(--bg)` | 2026-07-17: lets the footer **cover** the fixed sidebar — see §6 |
| `--ease-glide` | **`cubic-bezier(0.37, 0, 0.63, 1)`** | 2026-07-17: gentle symmetric sine-in-out for long, slow moves. `--ease` (expo-out) is for snappy ones |
| `.card:hover` border | **`var(--accent-line)`** | 2026-07-20: was a neutral `--line`, so cards were the only boxes that didn't glow. Now matches `.flow__chip` / `.arch__node` |
| `.card__title` | **`var(--accent)`** | 2026-07-20: ALL five card titles are yellow (started scoped to 03, then extended to 02) |
| `--figure-gap` | **`calc(var(--rhythm) * 1.5)` = 33px** | 2026-07-22: ONE gap for every figure that illustrates the text above it (`.diagram` · `.promo` · `.sketches`). History: 59px -> 22px -> 33px |
| **palette reduced 9 → 6** | see below | 2026-07-23: trialled on `*-trial` pages, then promoted site-wide |
| `--text` | **`#f1eee5`** | 2026-07-22: warmed from `#f3f2ee`, which read too bright *and* was actually **cooler** than `--grey`. R-B warmth 5 → 12, a shade dimmer. Still 15.7:1 on the bg |
| `--r-md` | **16px** (was 14) | 2026-07-22: folded into `--r-lg`, so the two now hold the same value. No 14px radius remains anywhere |
| **image/video corner** | **`--r-sm` (10px)** | 2026-07-22: every media frame — `.media` `.promo` `.sketch img` `.placeholder` `.embed`, and on `/` also `.step__media` `.poster-frame`. **Cards, chips and UI tiles stay 16px** — the 10px rule is media only |
| `.media--flush` | `margin: 0` | 2026-07-20: opt-in kill of the `<figure>` UA margin so a media frame fills its column. NEVER move to bare `.media` -- the Validation bento relies on that inset. **Now UNUSED (2026-07-25):** the product-story hero it was built for was restructured into a captioned `.figure` (see §5), so nothing carries this class today. Kept as the documented handling if a bare-`.media` figure needs to go flush again |

> ⚠️ **`.reveal` silently eats component transitions.** It's declared late (~line 1730) at the same specificity as
> the components, so its `transition: opacity, transform` **replaces** theirs outright — any `.card.reveal` lost
> `.card`'s `border-color`/`background` transition and its hover snapped. Fixed by re-declaring both on
> `.card.reveal`. **If you add a hover effect to anything that also carries `.reveal`, check it actually animates.**

**Palette — reduced 9 colours → 6 (2026-07-23).** Retired tokens are kept as **aliases** (same name, folded
value) so no `var()` call broke:

| Token | Value | Role |
|---|---|---|
| `--bg` | `#151515` | page |
| `--surface` | `#1F1F1F` | cards **and** nested panels (no longer distinguished) |
| `--surface-2` | `#272727` | **hover / pressed only** |
| `--surface-hi` | ~~#2f2f2f~~ → `#1F1F1F` | **RETIRED** (alias of Surface) |
| `--text` | `#f1eee5` | headings / near-white |
| `--grey` | `#97968F` | **body text (100%)** |
| `--grey-light` | ~~#c4c3bc~~ → `#97968F` | **RETIRED** (alias of Grey) |
| `--grey-dim` | ~~#757570~~ → `rgba(151,150,143,0.68)` | footnotes / metadata / disabled = **Grey @ 68%** |
| `--accent` | `#f4f211` | accent |
| `--accent-ink` | ~~#0a0a05~~ → `#151515` | text on the accent = Page (still 15.3:1 on yellow, AAA) |

- **The dim role is now opacity, not a second hex.** `--grey` at 100% = body; `--grey-dim` (68%) = metadata.
  The classes pointed at `--grey-dim`: `.eyebrow`, `.label--grey`, `.caption`, `.footnote` (shared), plus
  `.step__soon`, `.poster-cap .muted`, `.proofbar__sep` (home page-scoped). Everything else on `--grey` stays 100%.
- **Static Surface-2 fills dropped to Surface** (`.placeholder__dot`, `.table__head`, home's `.step__dot` /
  `.dl2__img`). The three `:hover` uses of `--surface-2` are correct and untouched.
- **The `/` hero no longer has an eyebrow** (2026-07-25) — its second line is now a normal-case descriptive
  paragraph (`.hero2__sub`, warm-white over the footage), so the old `.hero2 .eyebrow` bright-over-video override was
  removed. (Other `.eyebrow`s on `/` — How it works, See it in action, Get the app — are unaffected.)

**z-index map** (worth knowing before adding anything fixed/sticky):
`.mute` 5 · `.figure__cap--overlay` 4 · **`.sidebar` 50** · **`.footer` 55** · `.topbar` (mobile) 60 · `.sitebar` 100.

**The nav frame (important).** `.sitebar` no longer sits flat against the viewport:

```css
padding: 0 max(var(--frame-pad), calc((100% - var(--frame)) / 2 + var(--frame-pad)));
```

The logo/Download land on the **centred 1300px frame's edges** (e.g. **220px** in at a 1680px viewport),
collapsing to a flat 30px gutter below 1300px. To retune the gutter, change **`--frame` only** —
edge = `(viewport − frame) / 2 + 30`. Raising `--frame` pushes the logo toward the edge; lowering pulls it in.

> ⚠️ **Known trade-off:** on `product-story`, the header logo now sits at the frame edge (220px @1680) while its
> **left sidebar still starts at `--gutter` (~64px)** — so the header no longer lines up with the sidebar column
> beneath it. This was accepted to keep the header identical across pages. To undo, scope the frame padding to
> the sidebar-less pages only.

---

## 5. The pages

> **Rewritten 2026-07-21.** The current `product-story.html` is a substantially reworked version (new snapshot copy,
> `.display` section heads, a `.metagrid`, the two `05-sketch-*.png` Execution wireframes, `promo_2.png` now used
> here as well as on `/`). It was drafted as `working.html` and promoted in place — the `/product-story` route and
> every link to it (3 on `/`, plus the nav) were unchanged, so the swap was transparent. The **previous** version is
> archived at `_archive-case-study/product-story-prev.html`. `working.html` and its `/working` route are gone.

### `product-story.html` — the case study
7 sections (`#snapshot` `#the-challenge` `#the-opportunity` `#product-strategy` `#execution` `#validation` `#impact`), fixed top bar,
left scrollspy sidebar (≥1080px), mobile section chips. **Section IDs now match the sidebar labels** (renamed 2026-07-17 -- see the table below).

> **`#hero` copy (2026-07-25).** Order under the wordmark: `.hero__sub` **"Turn a simple walk…"** (17px, `--text`
> white, **`max-width: 50ch`** so it lands on **2 lines** — was 46ch/3 lines) on top, then a one-line-height gap
> (`.hero__lede` inline `margin-top: var(--s5)`), then `.hero__lede` **"Walk the route. Talk naturally. Publish the
> tour. All in minutes."** (yellow). The two were swapped and the lede's font-size dropped `--fs-lg` → `--fs-md`
> (17px, inline) so both lines are the **same size**, the yellow one a small tagline under the description. (The lede
> text was briefly "WALK. TALK. PUBLISH." before this longer line.)

> **Hero video now has a caption (2026-07-25).** The trailer between `#hero` and `#snapshot` was `<figure class="media
> media--16x9 media--flush">` (the `.media` *was* the figure). To hang a caption under it, it's now
> `<figure class="figure" style="margin:0"><div class="media media--16x9" data-video…>…</div><figcaption
> class="figure__cap">…</figcaption></figure>` — same wrapper pattern as the §06 Validation videos. The `.media` is a
> `<div>` now (no UA margin), and the outer `.figure` takes `margin:0` for the flush full-content-width look (that's
> why `.media--flush` is no longer used — see §4). Caption uses `.figure__cap`'s default **accent** (yellow), matching
> §06's video captions — the user chose accent over a grey (`.muted`) variant that was tried first.
>
> **Privacy one-liner (2026-07-25).** §04 Product Strategy has a `.banner` right under the 04a guardrail-pipeline
> diagram: *"Always local - <span accent>public only when you choose, and only after it clears review.</span>"* — it
> captions the diagram's "preview only, nothing public until approval" story. Same `.banner` component as §03's
> "Three metrics, one supply constraint..." line. (It was first drafted on the home page, then moved here.)

> **The `#contact` CTA box was removed 2026-07-17** (the bordered panel with the wordmark + Download + Get in
> touch). The whole `<section id="contact">` went with it — nothing linked to it. Knock-ons already handled:
> `walkie-talkie_text.svg` was orphaned (→ archived) and the `.cta` / `.cta__eyebrow` / `.cta__wordmark` /
> `.cta__actions` rules were dead (→ deleted from `styles.css`). The page now ends on `#impact` → footer.
> `main.js`'s scrollspy still filters out an id of `"contact"`; that's now vestigial but harmless. Full detail in `../_archive-case-study/HANDOFF.md` §5.

**Section IDs were renamed 2026-07-17 to match the sidebar labels** (they used to be legacy names):

| Sidebar label | ID |
|---|---|
| 01 Snapshot | `#snapshot` |
| 02 The Challenge | `#the-challenge` *(was `#problem`)* |
| 03 The Opportunity | `#the-opportunity` *(was `#why`)* |
| 04 Product Strategy | `#product-strategy` *(was `#wedge`)* |
| 05 Execution | `#execution` *(was `#building`)* |
| 06 Validation | `#validation` *(was `#proof`)* |
| 07 Impact | `#impact` |

Each ID appears in exactly **three** places — the section's `id`, the sidebar `href`, and the mobile topbar
`href`. Nothing in `styles.css` or `main.js` depends on them (the scrollspy reads IDs off the hrefs), so renaming
is a 3-line change per section. Verified afterwards that all 16 in-page anchors resolve.

**The data-visual set (2026-07-20).** Five hand-made SVG charts, one per argument the prose was making in text:

| File | Section | What it shows |
|---|---|---|
| `02-challenge-production-gantt.svg` | 02 The Challenge | "Current timeline" — nine production steps on one Week 1/Week 2 track (~2 weeks) with the yellow `≈ 1 hour` bar beneath at the same scale. **New cut 2026-07-25 (was Downloads `Group 24.svg`, copied over the same filename so no HTML change): 1058x327**, clean vector (0 `<text>`, 0 raster, fills `#97968F`/`#F4F211`). The 9th step is now "Fixes 1 day" (the alt text was updated to match). History: 941x463 → 958x307 (`_final`) → 1058x327 |
| `04a-strategy-guardrail-pipeline.svg` | 04 Product Strategy | capture → AI generate → preview, inside a "preview only" boundary with locked gates either side |
| `04b-strategy-turnaround-reduction.svg` | 04 Product Strategy | the hour broken into walk-and-talk / AI pipeline / human review |
| `07a-impact-target-vs-result.svg` | 07 Impact | target-vs-result bars, every result overshooting its target |

**Each chart replaced the copy it duplicated (settled 2026-07-20).** The prose version of every one of these is
gone, because the artwork carried the same content verbatim:

| Removed | Was in | Replaced by |
|---|---|---|
| the `.flow` chip row + its `.footnote` | 02 | the Gantt (has all 9 step names + the "≈ 2 weeks" line) |
| the 4 `.bullets` guardrails | 04 | 04a (restricted users, human review, no auto-publish, preview-only are all gates in the diagram) |
| the animated before/after `.timebar` | 04 | the §02 Gantt already makes that comparison; its `>95% reduction` caption survives as a yellow `.body-lg accent` line above 04b |
| the 5-row metrics `.table` | 07 | 07a (its right column carries every metric, target and result) |

- **`04c-strategy-impact-vs-effort.svg` was placed and then removed** along with the "What made v1, and what didn't"
  label written for it. It's archived. `.diagram--narrow` was built for it and is now **unused but kept** — it's the
  only handling for a portrait chart, and documents the upscaling trap.
- **Now-unused but deliberately KEPT in `styles.css`:** `.timebar*` (~73 lines), `.table*` (~40), `.bullets` (~22),
  plus the `.timebar` observer in `main.js` (inert — it's guarded by `if (timebars.length)`). They're intact
  reusable components, not deleted, in case any of that content comes back. Strip them if you want the file lean.
- **It's an SVG, and a clean one** (swapped in from a first PNG cut on 2026-07-20). 48 `<path>`s and nothing else:
  **zero `<text>`** (all type is outlined, so there's no font dependency — important, because an SVG loaded via
  `<img>` cannot fetch external fonts and would otherwise fall back), zero embedded raster. `viewBox="0 0 941 463"`
  so it scales cleanly. **The archived PNG is the fallback if the SVG is ever a problem.**
- **It is drawn in the exact site tokens** — `#F3F2EE` text, `#97968F` grey, `#2F2F2F` bars (`--surface-hi`),
  `#F4F211` accent. The bars are *deliberately quiet* (1.36:1 against the page, the same subtlety as the site's
  surface cards) because the **yellow** bar is the payoff. **It's a dark-theme export — never put it on a light
  ground**, and don't "fix" the bar contrast.
- **Size trade-off:** 228 KB raw / ~81 KB gzipped, vs 34 KB for the PNG. The bulk is outlined glyph paths. Worth it
  for crisp type at any size, but don't add many more of these without checking the page weight.
**Figure spacing — `--figure-gap`, one token for every image that belongs to the text above it (2026-07-22).**
`.diagram`, `.promo` and `.sketches` all take `margin-top: var(--figure-gap)` (`calc(var(--rhythm) * 1.5)` = 33px).
**Tune it on the token, not the components**, or they drift apart. `.sketches` needs its rule *explicitly* — it
would otherwise pick up plain `--rhythm` from `.stack > * + *` and fall out of step.
History: `--rhythm-group` 59px (read as a section break) → `--rhythm` 22px → **33px**.

> When measuring these gaps in the preview pane, **neutralise `.reveal` first** — it starts at `translateY(26px)`
> and the pane never advances transitions, so every revealed figure sits 26px low and every gap measures ~26px too
> big. Inject `.reveal{transform:none !important}` before reading `getBoundingClientRect()`.

- **`.diagram` class** — no border, radius or background (unlike `.media`, which frames video).
  > ⚠️ **Its top margin is explicit (`var(--rhythm-group)`) and must stay that way.** `.stack` spaces children with
  > `> * + * { margin-top }` (declared ~line 523), and the blanket `margin: 0` that kills the `<figure>` UA margin
  > is declared later at the **same specificity**, so it silently cancelled that rhythm — charts sat flush against
  > whatever preceded them, the timebar one at a literal **0px**. If you ever reset a `.diagram` margin, set the
  > sides only.
- **`.diagram--narrow` exists for one reason:** four of the charts are drawn ~890-950px wide, so at the 888px
  content width they land at 0.93-1.00x, near 1:1. The impact/effort matrix is **545px** (portrait); plain
  `width: 100%` would **upscale it 1.63x** into an ~830px-tall block with type visibly larger than every other
  diagram. `--narrow` caps it at natural width and centres it. It also opts back out of the mobile 700px pin, or
  it would be upscaled there too.
- **Below 700px it scrolls instead of shrinking.** Scaled to fit a 390px phone the chart lands at 0.36x, i.e. ~5px
  type. So `.diagram` becomes an `overflow-x: auto` box with the image pinned to 700px (≈9.7px type) and a mask
  fade hinting at more to the right. `max-width: none` is required there — the base reset caps images at 100%.
  Only that box scrolls; the page never does.

**Sidebar spacing (tightened 2026-07-17).** Both gaps used to be `--s7` (48px) and were cut against that baseline:
- `padding-top: calc(var(--s7) * 0.75)` → **36px** — the gap from the top nav bar's bottom edge down to
  "WalkieTalkie". (`.sidebar` is `top: var(--sitebar-h)`, so its padding-top *is* that gap.)
- `gap: var(--s5)` → **24px** — the brand block ("WalkieTalkie" / "Product Story") down to "01 Snapshot".

> **The footer is deliberately OUTSIDE `<main class="content">`** (2026-07-17). `.content` carries
> `margin-left: var(--sidebar-w)` to clear the fixed sidebar, so a footer inside it rendered 264px off-centre.
> It's now a direct child of `.layout` → full page width, centred on the viewport, and it simply **covers** the
> sidebar where they overlap. See §6.

### `index.html` — the home page (Vision Pro-inspired) ← most iterated
*(This is the file previously called `home-trial-2.html`; renamed 2026-07-17. Its in-page `#download` anchors
still work unchanged now that it is served at `/`.)*
1. **Hero** — full-bleed **2:1** video below the nav, `oneliner_yellow` logo (560px) + **one** copy line
   **"Turn a simple walk into a rich, immersive tour…"** (`.hero2__sub`, warm-white) bottom-left; **"See how it
   works" + Download + volume + play-from-start** bottom-right, all on one line. `data-controls="#hero-controls"`
   puts volume + play-from-start in the CTA row.
   > **Hero copy history (2026-07-25, several passes):** "Wispr Flow meets Strava…" → briefly a "WALK. TALK. PUBLISH."
   > lede + descriptive `.hero2__sub` → **the lede was removed**, leaving only `.hero2__sub`. It was tried at `--fs-lg`
   > (24px) / `max-width: 720px` (2 lines, wider than the logo, needed `.hero2__copy` at 760px) and then **settled at
   > `--fs-md` (17px) / `max-width: 560px`** — a clean 2-line block matched to the logo width, so `.hero2__copy` is
   > back to its 600px cap.
2. **How it works** — heading **"Walk it. Talk it. Publish it."** (was "…Capture it.") over 3 horizontal step tiles
   (4:3, big faint number + pulsing dot; *arrows removed*). Steps: 01 Walk the route · 02 Talk naturally ·
   **03 Publish the tour** (was "Capture photos"). Intro line reads **"Three simple moves."** (was "Three moves
   on-site." — changed since publish isn't strictly on-site).
3. **Promo poster** — `promo_2.png` at **2:1** (`object-fit: cover`).
4. **The tour & the tool** — two static 16:9 posters + a **`.proofbar`**: stats (1,200+ / 40+ / 4.2·5) merged with
   "Curious how the pipeline works end to end? → Read the product story". *(A privacy one-liner briefly lived here
   2026-07-25, then moved to product-story §04 — see §5.)*
5. **Made for any place** — 18 pills in a **full-bleed auto-scroll marquee**.
6. **Get the app** — one 720px card split by a hairline; each half = icon + platform name, the setup steps, then
   **two side-by-side buttons** (app file + Setup Guide PDF). Real download links now — see §6.
7. Footer.

---

## 6. Shared behaviours (all pages)

**Video.** `js/main.js` takes every `.media[data-video]`, removes the poster `<img>` and the big `.play` button, and
injects a `<video muted loop playsinline>`. Behaviour is **opt-in per frame via data attributes** — set them in the
HTML, don't fork the JS:

| Attribute on `.media` | Effect |
|---|---|
| *(none)* | autoplays muted + looped, played/paused by IntersectionObserver (threshold 0.2). **Unmute** only. |
| **`data-autoplay="false"`** | **never plays on its own** (the `<video>`'s poster stays up until the user hits play). Gets a **play/pause** toggle + unmute. Still *pauses* when scrolled out of view. |
| **`data-restart`** | also gets a **play-from-the-start** button. |
| **`data-controls="<sel>"`** | hosts the controls in that element instead of the media's corner. **Implies `data-restart`.** |

**Who uses what (2026-07-17):**
- `/` hero → `data-controls="#hero-controls"` → autoplay; controls sit in the CTA row beside Download.
- product-story hero → `data-restart` → **autoplay + unmute + restart**, in the corner.
- product-story's 2 Validation videos → `data-autoplay="false"` → **manual: play/pause + unmute**, in the corner.

**`.media__controls` (the corner rail) is load-bearing.** A bare `.mute` is `position: absolute`, so two of them in
one corner would sit on top of each other. main.js builds this rail whenever there's no `data-controls` and drops
the buttons in as `.mute--inline` (a flex row). The overlay caption (`.figure__cap--overlay`) is pinned to the
**top** of the tile, deliberately clear of it.

- `.mute--inline` must stay **`position: relative`** or the tooltip (`content: attr(data-tip)`) anchors to the
  wrong ancestor.
- The play/pause icon syncs off the video's own **`play`/`pause` events**, not off the click — so it stays correct
  when the IntersectionObserver pauses a video on scroll-away.

**Mobile (added 2026-07-17). The desktop layout is settled — the user calls it perfect. Scope phone work to
media queries and leave the desktop rules alone.**

- **The home hero has a phone-only layout at `≤700px`** (`index.html`'s page-scoped `<style>`). The desktop hero is
  `aspect-ratio: 2/1` — a *landscape* shape. On a 375px phone that made the hero **188px tall while its content
  needed 363px**, and `overflow: hidden` silently **clipped the wordmark and tagline out of view entirely**, leaving
  just buttons floating on footage. The phone rules drop the ratio (`aspect-ratio: auto`, `min-height: 82svh`) for a
  tall portrait hero and stack the copy centred over the footage, apple.com-style. Measured: content stops fitting
  below ~600px, so 700px is the breakpoint with headroom. `svh` (not `vh`) so it's stable when mobile browser chrome
  hides.
- **Double top padding — fixed.** Below 1080px the shared `styles.css` pads `.layout` by `--sitebar-h` to clear the
  fixed nav, and `.lp2` was padding by the same 80px again → **an 80px band of dead black above the hero** (it was
  live on the deployed site). `.lp2 { padding-top: 0 }` below 1080px; `.layout`'s padding is the one that counts.
- **Footer CTAs at `≤700px`** (shared `styles.css`) become a 2-col grid: **Download spans the top row**, the two
  ghost buttons pair beneath it, wordmark below. Buttons drop to `--fs-sm` (12px) there because 17px can't fit
  "Read the product story" in half a phone width — 12px is the next size down the 3-size scale, so it stays
  on-system. That label still wraps to 2 lines; both row-2 buttons stretch to equal height, so it reads deliberate.

**The brand is spelled `WalkieTalkie` — one word, no space (locked 2026-07-17).** This applies to *everything*
written: `<title>`, `meta description`, body copy, `alt` text, `aria-label`s, iframe titles, and the sidebar brand
text. There is no spaced form left in `index.html`, `product-story.html`, `styles.css` or `main.js` — keep it that way.

> ⚠️ **The logo ARTWORK still reads "WALKIE TALKIE" as two words**, because that's baked into the SVG art
> (`combination.svg`, `oneliner_yellow.svg`, `left-aligned.svg`, `walkie-talkie_text.svg`). A find/replace cannot
> reach it — **fixing that needs the logos re-exported** from `~/Documents/Walkie Talkie/Assets/Logos/`. So today
> every *word* on the site says "WalkieTalkie" while every *logo* says "WALKIE TALKIE". Filenames and the source
> asset folder also still use the spaced/underscored form; those are invisible to visitors and were left alone.

**"Dex" is always a link.** Every prose mention → `https://dex.headout.com/` via `<a class="dexlink">`
(bold + underlined, accent on hover). Counts: product-story 6, index 1.
Two mentions sit in **code comments** and are deliberately unlinked — exclude comment lines from any find/replace.

**Footer (identical on both pages).** Order is **buttons above, wordmark below**:
`Download` (yellow) · `Read the product story` (ghost → `/product-story`) · `Get in touch` (ghost → LinkedIn),
then the `oneliner_yellow` wordmark (~73px) which **glides in** the first time it enters view. Spacing: rule→buttons
**Footer spacing — all three vertical gaps are the same `--s7` (48px)**, and are meant to stay that way:
rule→buttons (`padding-top`), buttons→wordmark (`gap`), wordmark→end (`padding-bottom`). They come from just two
declarations on `.footer` (`padding` + `gap`), so they move together. The gap *between* the buttons is `--s4`
(16px) and is deliberately different — don't "unify" it with the rest. (History: 96/64/64 → 64 all → 48 all.)

**The wordmark glide-in — tuned 2026-07-17, don't undo this by reaching for `--ease`.** It is
`blur(4px) → 0`, `translateY(16px) scale(.994) → none`, `opacity 0 → .92`, over **1s** on **`--ease-glide`**.
(Duration history: 2.1s → 2.8s → 1.7s → **1s**. The user converged down; don't lengthen it again.)

- **The rise is the effect** — the user calls the bottom-to-top movement "perfect". Leave `translateY` alone.
- **The blur has been dialled back twice: 32 → 12 → 4.** The user asked to reduce or remove it both times.
  It is now only a faint softening at the very start. **Don't grow it back.** If it's still too much, `filter`
  can come out entirely (drop it from the rule and from the `transition` list) — that was explicitly on the table.
- **Easing beats duration.** The original was blur 32px over 2.1s on `--ease`, and the user called it "too harsh,
  too fast" *despite* the long duration — because **`--ease` is an expo-out** that covers ~80% of the distance in
  the first ~20% of the time, so it reads as a rush then a hang. `--ease-glide` is a symmetric sine-in-out with no
  snap at either end. **Dials, in the order worth turning:** easing → blur radius → duration.

**The nav lockup always goes home.** `.sitebar__brand` is `href="/"` on **both** pages (product-story's used to be
`#hero`, which just jumped to its own top — changed 2026-07-17). Note product-story's *sidebar* brand is a separate
element and still points at `#hero`, which is correct: that one is the section nav's own header.

**Download links (settled 2026-07-17).** Only `/` has a `#download` section:
- `#download` → on `/` itself (in-page, smooth scroll via main.js)
- `/#download` → from product-story (the nav CTA and the footer -- both). A third one lived in the #contact CTA box until that box was removed 2026-07-17.

**The Get-the-app card (`.dl2`, home page, real downloads since 2026-07-23; restyled 2026-07-25 twice).** **Now TWO
separate cards**, not one card with a centre hairline. `.dl2` is a `max-width: 720px` grid,
`grid-template-columns: repeat(2, minmax(0, 1fr))` with `gap: var(--s4)` (16px — a normal card gap; was tried at
10px and felt odd/too tight). Each `.dl2__half` is its own card: its own `border` + `--r-xl` radius + the radial-glow
`var(--surface)` background (all moved off the old outer `.dl2` wrapper, which now carries no border/background).
Each half has three blocks — head (**enclosed logo tile** + platform name + a **devices line**), the setup steps,
then a `.dl2__actions` column of **two stacked buttons** (app-file on top, Setup-Guide below) — separated by ONE
shared gap `--s6` (32px), so the card is **naturally portrait (~1.1)** with a deliberate rhythm and NO forced height.
*(History: a `min-height: 440px` 5:4 was tried 2026-07-25 and dropped — it padded the card with an empty void; the
enclosure + subtitle + equal gaps give a better-structured portrait instead.)*

| | App-file button (primary, top) | Setup-Guide button (ghost, below) |
|---|---|---|
| Android | `Download APK` → `WalkieTalkie-Android.apk` | `Android Setup Guide` → `Install-WalkieTalkie-Android.pdf` |
| iPhone | `Download ZIP` → `WalkieTalkie-iOS.zip` | `iOS Setup Guide` → `Install-WalkieTalkie-iOS.pdf` |

All four are `<a … download>` pointing at `assets/downloads/`, so they **save immediately** (same-origin + the
`download` attr) rather than opening. **Both buttons match the Setup-Guide (ghost) button — `--fs-sm` (12px),
`--fw-med`** (the app-file button used to be `--fs-md`/17px). `.dl2__actions` is `flex-direction: column; gap: --s2`
with `margin-top: auto` — that keeps the two cards' buttons **level** even though Android has 3 steps and iOS has
star+2: the Android card lands an exact **32/32** head→steps→buttons rhythm, and the shorter iOS card takes its ~18px
step-count difference as a slightly larger gap above its buttons (**32/50**). iOS's steps carry a starred caveat
(`.dl2__req`, ★ in accent, rest grey): "You need a Mac...". **Bolded key phrases** (`<strong>` → `--fw-bold` +
`--text`): "Download the APK", "Install anyway", "need a Mac", "Terminal + Xcode".

**The logo enclosure + devices line (2026-07-25).** `.dl2__img` is a **64px rounded tile** (`--r-lg`, `--line`
border, radial top-glow over `--surface`) with the yellow mark centred — matching the card's own surface treatment.
*(This box was briefly removed 2026-07-24 then re-added per a wireframe.)* Under each platform name, a `.dl2__sub`
(`--fs-sm` grey) OS-requirement line sits in a `.dl2__headtext` column: Android **`Requires Android 7.0 or later`**,
iPhone **`Requires iOS 15.1 or later`**. **Android is the real robot head**
(inlined from `Android_robot_head.svg`, `class="st0"`/internal `<style>` stripped so `fill: currentColor` recolours it
yellow), Apple is unchanged. Each icon is tuned per platform inside the tile (both centred via the tile's
`place-items: center`): the apple is height-based (`.dl2__half--ios` 34px), the wider robot is **width**-based
(`.dl2__half--android` `width: 45px; height: auto`). The `--android` / `--ios` modifier classes on each `.dl2__half`
exist for this per-icon tuning.

**Step-row alignment.** The two cards' rows line up — Android **1** with iOS **★**, **2** with **1**, **3** with
**2** — verified all three row tops equal to the pixel. Two things make it work: (1) both `.dl2__img` tiles are the
same 64px size, so both heads are the same height and the step blocks below start at the same Y; (2) every row that
must line up is a **single line** — and the cards **can't be narrowed**, because the iOS caveat line ("You need a Mac
to run this on an iPhone.") is already at its single-line width limit (~283px in ~285px).

**iOS box spacing:** `.dl2__steps` got `margin: 0` (styles.css resets `ul` but NOT `ol`, so the `<ol>` kept a UA
`margin-top` that made the star→list gap ~20px vs the 8px between list items). With it zeroed, both the star→list gap
and the item→item gap are `--s2` (8px) — verified equal.

> ⚠️ **The buttons are STACKED now, so the old "keep two buttons on one line" gotcha is retired.** But keep the grid
> at `minmax(0,1fr)` (not `1fr 1fr`) so the two cards stay a true 50/50 split.

**The footer covers the sidebar** (product-story, ≥1081px) — **and the sidebar never moves.** `.sidebar` is
`position: fixed` at `z-index: 50`, so a full-width footer would render underneath it. The footer therefore takes
`position: relative; z-index: 55; background: var(--bg)` and simply **paints on top** where the two overlap. The
sidebar keeps rendering exactly as it always does; it is just occluded in the footer's band.

> ⚠️ **This was tried the other way first and rejected.** An earlier pass slid the sidebar out
> (`.sidebar.is-away`, opacity 0 + `translateX(-100%)`, driven by an IntersectionObserver on `.footer`). The user
> explicitly did not want the sidebar to react at all — *"it should just sit over the side nav bar, and the view of
> the side nav bar doesn't change at all"*. **Don't reintroduce a moving sidebar.** The occlusion approach also has
> no JS at all, which is why 55 must stay between `.sidebar` (50) and `.topbar` (60) / `.sitebar` (100) — the two
> navs must still win over the footer.

**Text selection** is intentionally the **browser default (blue)**. A custom `::selection` was removed because it
rendered near-white text on the yellow buttons — unreadable. Don't re-add one.

---

## 7. Assets

**Videos** (transcoded with Swift + AVFoundation — no ffmpeg here; see the `extract-video-frames-macos` memory):
`trailer.mp4`, `tour-preview.mp4` (portrait phone capture), `admin-tool.mp4` (screen-share w/ presenter webcam).

> ⚠️ **`trailer.mp4` has letterbox bars baked in.** The file is 1280×720, but the actual footage is **~2.12:1 with
> ~59px black bars top and bottom**. So any 16:9 frame (product-story's hero) shows those bars — it is *not* a CSS
> fit bug. Fixing it needs a re-export, or a ~1.2× zoom-crop in CSS.

**`hero-home.mp4` is the real home hero film (landed 2026-07-17).** 1280×720, 33.1s, audio kept (the hero has an
unmute button), poster `hero-home.jpg`. It **replaced `hero-placeholder.mp4`, which was the Apple Vision Pro reveal
trailer** — someone else's footage, full-bleed above the fold. That was the last third-party asset on the site and
the one true blocker to going public; it's now archived, not deleted.

> **Transcoding it — read this before adding the next video.** The master is `~/Downloads/HeroHome.mp4` at
> **223 MB** (1920×1080, ~54 Mbps). There is still no ffmpeg on this machine, so it went through Swift +
> AVFoundation (see the `extract-video-frames-macos` memory). **`AVAssetExportPreset1280x720` alone landed at
> 44.6 MB** — far too heavy for a hero that autoplays on load. Adding **`export.fileLengthLimit = 15 * 1_048_576`**
> brought it to **14.4 MB**, in line with the site's other videos. Also set
> `shouldOptimizeForNetworkUse = true` so the moov atom leads and playback can start before the file finishes.
> The poster came from `AVAssetImageGenerator` at t=1s (skips any black lead-in).

**Logos.** `oneliner_yellow.svg` (footer + home hero) is a **~11.8:1** one-line lockup — it needs a *wide*
box to read at any height (560px → only ~47px tall).

> ⚠️ **Logo SVG gotcha:** `oneliner_yellow.svg` and `combo_yellow.svg` carry an intrinsic **`width="1560"`**. Inside a
> shrink-to-fit flex column that blows the column out to full width (it wrapped home-trial-2's hero CTA row). Always
> give the container an explicit `max-width` and the `<img>` a **fixed px width** (not a %) + `max-width: 100%`.

**Source folders for anything new:** `~/Documents/WalkieTalkie/Assets/` (Promo_1/2, Tour_*.mp4, Trailer.mp4,
Website.mp4) and `Assets/Logos/` (combo/oneliner/icon/words × yellow/black). More screenshots in `~/Documents/DEX/DEX SS/`.

---

## 8. Gotchas — the ones that actually cost time

1. **`<figure>` carries a UA `margin: 1em 40px`.** Any `<figure class="media">` silently renders **inset 40px/side +
   17px top-bottom** and smaller than its box. This bit us four separate times (home-trial hero, home-trial feature
   rows, home-trial-2's full-bleed hero — where it looked like *false letterbox bars*). **Always add `margin: 0`**
   when a `.media` figure must fill its container.
2. **`overflow-x: clip`, never `hidden`** on html/body — `hidden` makes body the scroll container, `window.scrollY`
   stays ~0 and the scrollspy breaks.
3. **`scroll-behavior: smooth`** is on — programmatic scrolls need `behavior:'instant'` or reads land mid-animation.
3b. **A lazy image with NO reserved height breaks anchor-scroll (fixed 2026-07-25).** The sidebar-nav click handler
    computes the target's y *once* (`getBoundingClientRect().top + scrollY`) then smooth-scrolls. `.diagram img` was
    `width:100%; height:auto` with no `width`/`height` attrs, so the lazy charts were **0px tall until they loaded**;
    on the first click the intervening charts loaded mid-scroll, grew ~290px each, and pushed the target down — so
    the first click landed **above** the section (later clicks were fine, images now cached). Fix: every lazy `<img>`
    must **reserve its box** — the 4 `.diagram` charts and 2 `.sketch` PNGs now carry intrinsic `width`/`height`
    attrs (browser derives `aspect-ratio`, so height is held before load; CSS `width:100%` keeps them responsive).
    `.promo` was already safe (its container has `aspect-ratio: 2/1`). **Any new lazy image needs width+height attrs
    or an aspect-ratio container**, or this bug comes back.
4. **Buttons need `font-family: inherit`** or they fall back to the system font.
5. **`styles.css` resets `ul` but not `ol`** — so `<ol>` keeps its decimal markers (the home page's download steps rely on this).
6. **Plain hyphens only** — all em/en dashes were replaced per user preference. Keep it that way in new copy.
7. **Reveal-on-scroll**: elements start at `opacity:0`. To screenshot, force
   `document.querySelectorAll('.reveal').forEach(e=>e.classList.add('in'))`.
8. **The in-app preview pane does not paint frames — nothing scroll-driven can be verified in it.**
   Measured 2026-07-17, and this explains every "quirk" previously blamed on separate causes:
   - `IntersectionObserver` callbacks **never fire** (a fresh IO on a visibly in-viewport element: no callback).
     So `.reveal` elements stay at `opacity: 0` and the footer wordmark never glides in.
   - **`scroll` events never fire** and `window.scrollTo` **doesn't move the page** — so the scrollspy never activates.
   - **CSS transitions never advance** — computed styles stay pinned at their start values.
   - It **won't sustain video playback** (decodes ~1 frame then pauses).

   None of these are page bugs; all of it works in a real browser. To verify anything scroll-triggered you need a
   real Chrome (`claude-in-chrome`), or the user's own eyes. **To inspect an end state in the pane:** inject
   `*{transition:none !important; animation:none !important}`, add the classes the observers *would* have added
   (`.in`, `.is-away`), force a reflow, then measure. **To screenshot:** `display:none` the preceding
   `.content`/`.lp` children so the target rises to the top, then shoot at `scrollY 0`.

---

## 9. What is public once hosted (audited 2026-07-17, refreshed 2026-07-23)

**This is a static folder — a static host serves EVERY file in it at the web root.** Nothing is private by default.

### Per-page `<head>` (this is the whole of it)

| | `/` (index.html) | `/product-story` |
|---|---|---|
| `<html lang>` | `en` | `en` |
| `<title>` | WalkieTalkie \| Walk, Talk, Publish | WalkieTalkie \| Product Story |
| `meta description` | "Walk the route. Talk naturally. Publish the tour. All in minutes." | **identical** (both set to this line 2026-07-25) |
| `link canonical` | `https://walkietalkie-app.netlify.app/` | `https://walkietalkie-app.netlify.app/product-story` |
| `favicon` | `assets/logos/favicon.svg` | same |
| other | viewport, charset, font preload, stylesheet | same |

Titles + descriptions + canonical links (title separator is a pipe `|`) **plus a full Open Graph + Twitter block
(2026-07-25)** — `og:type/site_name/title/description/url/image(+width/height/alt)` and
`twitter:card=summary_large_image` (+ title/description/image), 13 tags per page. Per-page `og:title`/`og:url` match
the `<title>`/canonical; `og:image` is the shared **`assets/og-image.png`** at an absolute netlify URL. Still **no
theme-color, no apple-touch-icon, no manifest, no robots/sitemap.**

**The share image: `assets/og-image.png`** (**1200×630 — the exact 1.91:1 OG spec**, ~0.8 MB; full-bleed, no rounded
corners). Branded card, yellow-on-dark: "Turn your favourite place into a rich tour, and publish it in minutes with
**WalkieTalkie**" + the URL. (Replaced an earlier 1243×673/1.85:1 cut on 2026-07-25.) `og:image` **must stay an
absolute `https://…` URL** or scrapers won't fetch it; the filename was kept the same on the swap, so if the old card
was ever scraped, re-scrape to refresh the cache. Re-test after deploy: LinkedIn Post Inspector / opengraph.xyz
(scrapers can't reach localhost).

### Known gaps / snags (none are blocking, all are cheap)
- ✅ **Open Graph / Twitter tags are now LIVE (2026-07-25)** — shares (Slack, iMessage, LinkedIn, WhatsApp, X) render
  the `og-image.png` card + title + description instead of a bare grey link. Was the highest-value gap; done.
  *(Optional: a 1:1 square crop would look tighter in WhatsApp/some messengers that square-crop; the 1.91:1 card
  works everywhere as the primary.)*
- ✅ **The favicon is now `assets/logos/favicon.svg` — a clean 2.6 KB vector** (3 `<path>`s, no raster, no font
  dependency, `#F4F211` throughout). It replaced a 276 KB raster export that was live for a day; that's a ~99%
  cut, and it's visibly crisper at 32px because it's real vector rather than a scaled bitmap.
  > It is **portrait (665×1026, 0.65:1)**, not square. Browsers fit-to-square, so at 32px it draws 21×32 with
  > ~35% empty space left and right. That's fine — the handset mark is naturally tall, and its measured ink
  > coverage (28.9%) actually matches the old square icon's (28.6%), so it reads just as strongly.
- **Still SVG-only, and there's no `/favicon.ico`**, so older Safari and many crawlers/scrapers get nothing, and
  hosts will log 404s for `/favicon.ico`. A 32×32 `.ico` is the one remaining gap.
- **`handoff-website.md` (this file) would be served at `/handoff-website.md`.** It is internal: it names the
  placeholder-footage problem, the archive paths, and the LinkedIn. **Exclude it at deploy** (`.vercelignore` /
  build step / move the docs out of the served root). `server.js` and `js/main.js` are likewise readable, which
  is normal and harmless, but the markdown is not.
- ✅ **The Apple Vision Pro placeholder is GONE** (replaced 2026-07-17 with the real `hero-home.mp4`). This was the
  one true blocker for going public; there is no longer any third-party footage on the site.
- ⚠️ **The iOS download zip (`assets/downloads/WalkieTalkie-iOS.zip`) is the app's full source** — it ships
  `.env.example`, `eas.json`, and `src/services/*` (supabase, ai/credentials, etc.). It's the user's own
  deliberately-prepared distribution artifact (you build it in Xcode), but **confirm no real keys are baked in**
  before this goes fully public. `.env.example` is an example, not live secrets — but worth a glance.
- **`assets/downloads/` is ~58 MB** (the APK alone is 56 MB) and ships with every deploy — the whole folder is
  ~144 MB now. Fine for Netlify, but if a host caps asset size or you want a lean bundle, host the APK/ZIP off-site
  (Releases, a bucket) and point the buttons there instead.

---

## 10. Related

- **Memory:** `~/.claude/projects/-Users-ipsitachoudhury-Documents-DEX/memory/` →
  `walkietalkie-case-study-site.md` (the detailed running log for this site), plus the app build, admin tool, iOS notes.
- **Siblings in `DEX/`:** `walkietalkie-app/` (RN/Expo + iOS), `admin-review-tool/` (the /admin site, on Vercel).
- **Spec:** `~/Downloads/WalkieTalkie.pdf`. **Design reference:** grindsetapp.netlify.app, apple.com/apple-vision-pro.
