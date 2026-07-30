# Design System — Zijian Zhang Site

This document is the **source of truth** for visual design across this site.  
All new pages (including `sf6.html` and future subpages) **must** follow these rules. Reference implementation: [`index.html`](index.html).

---

## Design intent

- Literary, quiet, editorial — not tech-dashboard, not neon gaming.
- Warm paper + ink + vermillion seal accents.
- Generous whitespace, soft hierarchy, bilingual serif tone (English primary).
- Restraint over decoration: one accent color, few motion effects.

---

## Color palette

Use CSS custom properties. Do not invent new brand colors without updating this file.

| Token | Hex | Role |
|-------|-----|------|
| `--paper` | `#f6f1e7` | Page background |
| `--paper-2` | `#efe8d9` | Optional secondary paper |
| `--ink` | `#2a2521` | Primary text / titles |
| `--ink-soft` | `#5b5249` | Body text |
| `--ink-light` | `#8c8275` | Muted / meta / captions |
| `--seal` | `#b5482a` | Accent (links, seals, markers) |
| `--sage` | `#7c8a72` | Soft secondary accent (sparingly) |
| `--rule` | `#e2d8c5` | Borders / rules |
| `--rule-soft` | `#ece4d3` | Section dividers |

### Background atmosphere

- Body base: `--paper`.
- Soft radial washes: faint vermillion top-left, faint sage bottom-right.
- Optional fixed SVG noise overlay (`body::after`, ~0.4 opacity) for paper grain.
- Prefer fixed attachment so the wash stays calm while scrolling.

### Do / don’t

- Do keep contrast calm; body text uses `--ink-soft`, not pure black.
- Don’t use dark mode, neon accents, purple-indigo gradients, or heavy multi-layer shadows.
- Don’t introduce Inter / Roboto / system UI stacks as primary type.

---

## Typography

### Font stack

Load from Google Fonts:

```
Cormorant Garamond (400–700, italic)
Tangerine (400, 700)
Petit Formal Script
```

| Token | Family | Use |
|-------|--------|-----|
| `--serif` / `--cn` | Cormorant Garamond | Body, nav, section titles, cards |
| `--brush` | Tangerine | Hero / page titles, brand mark |
| `--hand` | Petit Formal Script | Footer quotes (optional) |

### Type rules

- Body `line-height`: ~`1.95`.
- Body weight: `300` for paragraphs; `500` for section titles / strong.
- Brand / hero titles: Tangerine `700`, large clamp sizes (e.g. `clamp(3.4rem, 9vw, 6rem)`).
- Italic Cormorant for subtitles, meta, section descriptors (`sec-en`), and soft labels.
- Letter-spacing: slightly open on nav / section titles (`.08em`–`.15em`); tight on large display titles.

### Copy tone

- Prefer English for UI chrome and headings.
- Soft literary voice: short, calm sentences; avoid hype, emoji clusters, and dashboard jargon.
- Section titles: roman numeral + title + italic descriptor, e.g. `i. About` / `a brief introduction`.

---

## Layout

### Container

- Max width: **`980px`**.
- Horizontal padding: **`40px`** desktop, **`22px`** below `760px`.
- Centered `.wrap` with `position: relative; z-index: 1` above background effects.

### Top bar

- Centered brand: brush name + italic tagline (`letters · light`).
- Centered nav links with wide letter-spacing; hover → `--seal`.

### Hero / page header

- Prefer **left–right composition** when there is imagery: text | media.
- Hero photo ~`240px` wide, **4:5** framed rectangle (not tiny circle).
- Offset text slightly toward center (`padding-left` ~`7%`); photo slightly inward (`margin-right` ~`5%`).
- Vermillion **seal stamp** (rotated ~`-4deg`) above titles is a brand signature.

### Sections

- Top border: `1px solid var(--rule-soft)`.
- Prefer **editorial two-column grid**:
  - Left `~220px`: section head (numeral + title + italic descriptor)
  - Right `1fr`: content
- Stack to one column under `760px`.

### Responsive breakpoint

- Primary: **`760px`**.
- Mobile: stack hero, center text/photo, single-column section grid and project cards.

---

## Motion system

The site uses motion as editorial punctuation, not spectacle.

### Runtime

- **GSAP 3 + ScrollTrigger** for staged entrances, section reveals, progress indicators, and tab transitions.
- **Lenis** for restrained smooth scrolling, synchronized with ScrollTrigger through GSAP's ticker.
- Load both from jsDelivr in each self-contained page; all content must remain visible and usable if the CDN scripts fail.

### Signature effects

- A staged masthead entrance: an ink-bloom seal stamp, brush title, word-by-word supporting copy, then media.
- Portraits develop from blurred monochrome/sepia into their final paper-toned treatment.
- Thin vermillion scroll-progress line fixed at the top edge.
- Section rules draw from left to right when entering the viewport.
- Faint oversized Roman numerals sit behind editorial section headings and drift gently with scroll.
- Content rises by roughly `22–24px` with a short opacity transition; stagger closely and animate once.
- Portraits may use subtle pointer parallax on fine-pointer desktop devices.
- Important links may use a very small magnetic offset; ordinary paragraph links remain still.
- Tabbed pages use a short fade/slide transition and refresh ScrollTrigger after content changes.
- Footers use a clipped handwritten signature reveal followed by an SVG flourish drawing.
- Command or sequence notation may illuminate token-by-token when it first enters the viewport.

### Motion constraints

- Never hide content in the base CSS. GSAP applies initial states only after the library is confirmed available.
- Do not use WebGL, continuous marquees, loading counters, dramatic page wipes, or exaggerated 3D rotation.
- Keep motion durations around `0.2–1.15s`; prefer `power2.out` / `power3.out`.
- Disable Lenis, parallax, magnetic motion, progress animation, and elaborate reveals when `prefers-reduced-motion: reduce`.
- Disable pointer-reactive effects on touch/coarse-pointer devices.

---

## Photo journal

[`life.html`](life.html) is the reference for visual-journal and photography pages.

- It keeps the same paper, ink, seal, typography, masthead, signature, and motion language as the homepage.
- Each folder under `photos/life/` is treated as one album and may continue across several sheets.
- Each sheet contains at most three photographs. The album location and date repeat on every sheet so the grouping stays clear without crowding the page.
- Album sheets use an uneven scrapbook collage with small rotations, gentle overlaps, paper borders, and tape details rather than a rigid thumbnail grid.
- Images retain their original proportions. Clicking or pressing Enter on a photograph opens the uncropped original in a full-screen viewer; Escape closes it.
- Moving forward or backward rotates the current sheet around its left edge, revealing the next album beneath it.
- Navigation supports buttons, left/right arrow keys, swipe gestures, and clicking the page edges.
- A Contents list above the book jumps directly to any album by place and date.
- Reduced-motion mode keeps the same navigation but makes the page change effectively immediate.
- Every photograph has its own reflection field in `Ma Shan Zheng`, floated into leftover corners around the photographs rather than shrinking the image. Entries auto-save per photograph with `localStorage`.
- Add each future folder under `photos/life/`, then add one matching object with its folder path, title, date, and image list to the `albums` array near the bottom of `life.html`.
- Every photograph must have meaningful alt text. Keep album titles and reflections concise and personal.

---

## Components

### Seal stamp

- Square (~`42–46px`), radius `6px`, background `--seal`, text on paper color.
- Slight rotation (`-3deg` to `-4deg`).
- Use for brand identity (e.g. `Z`) and footer mark.

### Cards

- Border `1px solid var(--rule)`, radius **`4px`** (small, not pill-like).
- Background `rgba(255,255,255,.35)`.
- Hover: border → `--seal`, soft lift `translateY(-2px)` only.
- Meta line: italic Cormorant, `--ink-light`.

### Tags / pills

- Prefer quiet text tags with a vermillion `·` / mark, not heavy filled chips.
- Avoid rounded-full neon pills and icon rows.

### Timeline

- Thin vertical rule in `--rule`, vermillion dots.
- Period labels: italic serif, muted.

### Contact cells

- Same soft card language as project cards.
- Label italic muted; value in ink.

### Links

- Color `--seal`.
- Underline appears on hover via bottom border (not loud default underline).
- Always provide `:focus-visible` outline in `--seal`.

### Back-to-top

- Circular, paper fill, `--rule` border, `--seal` glyph.
- Show after ~`360px` scroll; fade + slight rise.
- Respect `prefers-reduced-motion`.

### Motion

- Follow the shared motion system above rather than adding one-off effects.
- Soft CSS transitions remain appropriate for color, border, and hover-state changes.

---

## Accessibility & SEO baseline

- Skip link to `#main`.
- Semantic landmarks (`nav`, `main`, `section`, `footer`).
- Descriptive `title` / `meta description` / Open Graph image when relevant.
- Sufficient contrast for ink-on-paper; don’t lighten `--ink-soft` further.
- Prefer `lang="en"` unless a page is intentionally bilingual UI.

---

## Implementation checklist for new pages

1. Copy CSS variables and font links from `index.html`.
2. Reuse paper background washes + optional noise.
3. Keep `.wrap` at 980px and the same spacing scale.
4. Use seal + brush title for page identity.
5. Prefer left/right section heads over pure vertical stacks.
6. Match card / link / totop patterns.
7. Reuse the GSAP/ScrollTrigger + Lenis foundation and its failure/reduced-motion fallbacks.
8. No dark themes, no Inter-first UI, no heavy dashboards.
9. Keep content real — no “edit me” placeholders in shipped pages.

---

## File map

| File | Role |
|------|------|
| `index.html` | Canonical design reference |
| `sf6.html` | Subpage example following this system |
| `life.html` | Page-turning visual journal |
| `photos/me.jpg` | Profile asset |
| `photos/life/` | Future visual-journal photographs |
| `README.md` | This design guide |

When in doubt, open `index.html` and match it first — then update this README if the system intentionally evolves.
