# Axiom — design style guide

A portable reference for building slides (and other artefacts) outside this repo in the Axiom voice. Copy this file alongside `colors_and_type.css` into any deck and you have everything needed.

**In one line:** warm paper, cool technical ink, single indigo accent, serif for display, sans for body, mono for code — flat, hairline, no gradients, no emoji.

---

## 1. Voice & tone

- **Patient, precise teacher** — curious and unhurried. Never a marketer.
- **Second person** ("you can see…"); **first-person plural** for derivations ("let's expand this step"). Avoid "I".
- **Sentence case everywhere** — titles, headings, buttons, captions. *"Memory layout of a struct"*, not *"Memory Layout of a Struct"*.
- **Code identifiers keep source casing** — `std::vector`, `O(n log n)`. **Acronyms uppercase** — DFS, CPU, JSON.
- **Em-dashes** (`—`), not `--`. Unicode math: `→ ← ↔ ⇒ ∴ ≈ ≠ ≤ ≥ ∑ ∫ ∞ π θ`.
- **No emoji.** No hype ("amazing", "powerful"). No apologetic framing.

---

## 2. Color tokens

Warm paper + cool technical ink. One indigo accent. Semantics stay muted — academic, never neon.

### Paper & ink (light mode default)

| Token | Hex | Use |
|---|---|---|
| `--paper-50` | `#fbfaf7` | page background |
| `--paper-100` | `#f4f1ea` | card wash, section slide |
| `--paper-200` | `#e9e3d6` | borders, dividers |
| `--paper-300` | `#d6cdbb` | strong borders |
| `--ink-900` | `#171512` | primary text (book-black, warm) |
| `--ink-700` | `#3a372f` | secondary text |
| `--ink-500` | `#6b6558` | tertiary / captions |
| `--ink-400` | `#8b8576` | disabled |
| `--ink-300` | `#b4ae9f` | placeholders |
| `--bg-raised` | `#ffffff` | card surface on paper |

Never use pure `#000` for text. Never use pure white for the page.

### Accent — one only

| Token | Hex | Use |
|---|---|---|
| `--accent-50` | `#eef1fb` | hover wash |
| `--accent-300` | `#8e9bd6` | accent border |
| `--accent-500` | `#3b4cad` | **primary accent**: one highlight per figure |
| `--accent-600` | `#2f3e93` | links, accent text |
| `--accent-700` | `#25316f` | link hover |

### Semantic (muted, academic)

| Token | Hex | Use |
|---|---|---|
| `--green-600` | `#3f7a48` | correct, success |
| `--red-500` | `#b4463a` | incorrect, error |
| `--amber-500` | `#b8841f` | warning, caution |
| `--teal-500` | `#2f7a7a` | secondary info |

### Viz palette (charts, diagrams — colorblind-friendly)

```
viz-1 #3b4cad  (accent blue — always first)
viz-2 #b8841f  (amber)
viz-3 #3f7a48  (green)
viz-4 #b4463a  (red)
viz-5 #2f7a7a  (teal)
viz-6 #7a3a8f  (violet)
viz-7 #6b6558  (warm gray)
```

### Dark mode (cool slate — for rhythm slides or late-night study)

```
bg        #0f1216
bg-raised #161a20
text      #ecebe6
accent    #94a2e3 (link/accent), border-accent stays #3b4cad
```

---

## 3. Typography

### Families

| Role | Font | Fallback |
|---|---|---|
| Serif (display, definitions, lead) | **Source Serif 4** | Iowan Old Style, Georgia, serif |
| Sans (body, UI, captions, data labels) | **Inter Tight** | -apple-system, Segoe UI, system-ui |
| Mono (code, addresses, registers, tags) | **JetBrains Mono** | SF Mono, Menlo, ui-monospace |

These are Google Fonts substitutes. Swap in licensed faces (Charter / Tiempos / Lyon for serif) if available.

### Web/UI scale — 1.2 ratio, anchored at 16

```
12 / 14 / 16 / 18 / 21 / 26 / 32 / 42 / 56 / 72 px
xs  sm  base md   lg  xl  2xl  3xl  4xl 5xl
```

Line heights: `1.15` tight · `1.35` snug · `1.6` body · `1.8` loose
Tracking: `-0.02em` tight (display) · `0` normal · `0.04em` wide · `0.08em` caps
Line length caps at **68ch** for body prose. Never full-bleed text.

### Slide-specific scale (1920×1080 stage)

| Slot | Family | Size / weight | Notes |
|---|---|---|---|
| `h1.title` | serif | 128 px / 400 | tracking `-0.02em`, line-height 1.05 |
| `h2.heading` | serif | 72 px / 400 | tracking `-0.02em`, line-height 1.1 |
| `eyebrow` | sans | 22 px / 500, uppercase, tracking `0.12em` | color `--fg-3` |
| `lead` | serif italic | 40 px | color `--fg-2`, line-height 1.3 |
| `body` | sans | 32 px | line-height 1.5 |
| `caption` | sans | 20 px | color `--fg-3`, tracking `0.04em` |
| `tag` | mono | 18 px | `4×10` pad, 4 px radius, bordered |
| `pre` | mono | 30 px | line-height 1.5, 32×40 pad, 6 px radius |

### Patterns

- **Definitions** — *italic serif term*, followed by sans body.
- **Figures** — numbered caption in small caps: `FIG. 1 — Stack and heap after push_back(42)`.
- **Side notes** — thin left rule + italic type. Never a colored card.
- **Quotes** — centered, italic serif, thin attribution line.

---

## 4. Spacing — 4 px base grid

```
--sp-1  4     --sp-6  32
--sp-2  8     --sp-7  48
--sp-3  12    --sp-8  64
--sp-4  16    --sp-9  96
--sp-5  24    --sp-10 128
```

- **Screens** live on 8 / 16 / 24 / 32.
- **Slides** breathe at 48 / 64 / 96.
- **Slide padding** — default `96 × 128`, title/quote `128 × 160`.

---

## 5. Radii

```
cards / buttons / inputs   6 px   (--r-3)
tags / badges              4 px   (--r-2)
avatars / circles          9999   (--r-full)
code blocks / terminal     0      (sharp — deliberately technical)
```

---

## 6. Borders, elevation, motion

- **Hairline borders**: `1px solid var(--border)` (warm paper-200). Use `border-strong` when a card must assert itself.
- **Diagram strokes**: `--ink-700` at **1.5 px** — heavier than UI hairlines so shapes read from across the room.
- **Shadows**: almost never. Cards use **borders, not shadows**. Three tiers (`--shadow-1/2/3`) exist only for menus and modals.
- **Surface elevation is color, not lift**: paper → card white is enough.
- **Motion**: `120ms` hover · `200ms` panel · `320ms` slide transition · `500ms` teaching moments. Easing `cubic-bezier(0.2, 0.6, 0.2, 1)`. No bounces, no spring.
- **Hover** = 1 step darker. Never a glow, never a lift.
- **Focus** = 2 px accent outline, 2 px offset. Always visible.
- **Transparency** only on hover/selection (~10% accent wash). **No blur** in base UI.

---

## 7. Slide architecture

**Canvas:** 1920 × 1080 (16:9). Scaled to viewport by `<deck-stage>` web component.

### Slide types & surfaces

| Class | Background | When |
|---|---|---|
| `.slide` | `--bg` (paper) | default content |
| `.slide.is-title` | paper, 128×160 pad | opening slide |
| `.slide.is-section` | `--paper-100` wash | section divider |
| `.slide.is-dark` | `#0f1216` slate | rhythm / summary |
| `.slide.is-quote` | paper, generous pad | pull quote |

### Seven canonical layouts

1. **Title** — serif display, eyebrow lecture tag, italic lead
2. **Section divider** — paper wash, mono section number, large serif title
3. **Concept + figure** — code left, labelled diagram right
4. **Bullets** — hairline dash bullets (never filled), inline mono tags
5. **Chart** — 7-color viz palette, hairline grid, legend
6. **Pull quote** — centered italic serif, thin attribution
7. **Takeaway / summary** — dark variant, used for rhythm

### Slide furniture

- **Rail** (top-left): mono `18px`, tracking `0.04em`, color `--fg-3`, 22 px mark glyph + section label.
- **Page number** (top-right): mono `18px`, color `--fg-3`.
- **One highlight per slide** — `color: var(--accent-600)` or one diagram band. Never both.

---

## 8. Components

### Cards
Flat. `--bg-raised` on paper. `1px solid var(--border)`. `6px` radius. **No shadow.** Internal pad `--sp-5` (24 px).

### Buttons
6 px radius, 1 px border, sans medium, sentence case. Primary = accent-500 bg / white text. Secondary = paper-100 bg / ink-900 text / paper-200 border. Hover = one step darker. Press = `transform: scale(0.98)` or no motion.

### Inputs
6 px radius, 1 px border, sans base, 8–12 px vertical pad. Focus ring = 2 px accent outline offset 2 px.

### Tags / badges
Mono, 4 px radius, 4×10 pad, 1 px border, `--bg-raised` bg, `--fg-2` text.

### Callouts
Single-colored, single-lined. **Never stack** multiple colored alert boxes. A side note uses a thin left rule + italic — no colored card.

### Code blocks
Mono 30 px on slides / 14 px on screens. Paper bg with hairline border. Sharp corners (0 px) allowed for terminal surfaces. Syntax highlighting — calm, Solarized-adjacent:

```
keyword  #7a3a8f   string   #3f7a48
number   #b8841f   function #2f3e93
type     #2f7a7a   comment  #8b8576
```

### Bullets
Hairline dash `—` bullets — never filled discs. Inline mono tags for code-y tokens inside prose.

---

## 9. Iconography

**Lucide**, 1.5 px stroke, `currentColor`. Never mix with other icon sets. Never emoji.

```html
<script src="https://unpkg.com/lucide@latest"></script>
<i data-lucide="circle-play"></i>
<script>lucide.createIcons();</script>
```

Sizes: **16** inline · **20** button · **24** header · **32+** empty state.
Color: inherits from text. Accent only on active/selected.

For **teaching prose**, prefer Unicode arrows/math (`→ ⇒ ∴ ≈`) over icons. Icons are for UI chrome only.

---

## 10. Logo

- `assets/logo.svg` — wordmark (A-mark + "axiom" in Source Serif 4).
- `assets/logo-mark.svg` — mark only (48×48, 2.25 px stroke, `#171512`).

Stroke ink `#171512`, rounded caps/joins. Use on paper; invert to `#ecebe6` on dark.

---

## 11. Do / Don't

| Do | Don't |
|---|---|
| Sentence case everywhere | Title Case Headings |
| Em-dashes `—` | `--` or hyphens for asides |
| Unicode math (`→ ≤ ∑`) | Emoji, even decoratively |
| One highlight per figure | Two accent colors in the same view |
| Flat cards with hairline borders | Drop-shadowed "floating" cards |
| Surface color to show elevation | Shadow / blur / glass |
| 1.5 px Lucide icons | Mixed icon sets, filled/rounded icons |
| Diagrams, SVG, line drawings | Photographic full-bleed imagery |
| 120–320 ms ease-out | Bounces, springs, 600 ms+ transitions |
| Serif display, sans body, mono code | Serif body text, sans headlines |
| Muted semantic colors | Neon / saturated alert colors |
| Hairline dash bullets | Filled disc bullets |

---

## 12. Quick start

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <link rel="stylesheet" href="colors_and_type.css"/>
</head>
<body class="axiom">
  <section class="slide is-title">
    <div class="eyebrow">Lecture 4 · Memory</div>
    <h1 class="title">Memory layout of a struct</h1>
    <p class="lead">Three fields, two of them padded.</p>
  </section>
</body>
</html>
```

Toggle dark mode: `<html data-theme="dark">` or set it on any ancestor.

---

## 13. When adapting to a new tool (Keynote, Google Slides, Figma, Beamer)

Keep these **non-negotiable** regardless of tool:

1. Palette: paper `#fbfaf7`, ink `#171512`, **one** accent `#3b4cad`.
2. Three font roles: serif display + sans body + mono code.
3. Sentence case, em-dashes, Unicode math, no emoji.
4. Hairline borders, no shadows, no gradients, no bouncy motion.
5. One highlight per figure. Muted semantic colors only.
6. 1920×1080 canvas, 96×128 padding (128×160 for title/quote).
7. Slide types: title · section · concept+figure · bullets · chart · quote · dark summary.

If the tool can't express a rule (e.g. Keynote's limited type scale), approximate to the nearest value on the 1.2 scale anchored at 16 — never invent a new size.
