---
name: Oscuro técnico — Dark Technical with Retro Pixel Accents
description: Personal landing page for Jesús Briceño — a readable, dark technical one-pager with amber signal color, system typography for reading, and retro/pixel details kept as an accent.
colors:
  bg: "#0e0f12"
  surface: "#16181d"
  surface-2: "#1d2027"
  line: "#2a2e37"
  line-strong: "#3d4350"
  ink: "#eceae4"
  muted: "#a6a49d"
  card-body: "#cfccc4"
  accent: "#e8a33d"
  accent-hover: "#f0b456"
  accent-deep: "#8a5f1c"
  accent-ink: "#1a1206"
  ok: "#6fcf8a"
  info: "#8fb4ff"
typography:
  display:
    fontFamily: '"Silkscreen", ui-monospace, monospace'
    fontSize: "clamp(1.9rem, 5.5vw, 3.4rem)"
    fontWeight: 700
    letterSpacing: "0.01em"
  heading:
    fontFamily: '"Silkscreen", ui-monospace, monospace'
    fontSize: "clamp(1.25rem, 2.6vw, 1.65rem)"
    fontWeight: 700
    letterSpacing: "0.01em"
  label:
    fontFamily: '"Silkscreen", ui-monospace, monospace'
    fontSize: "0.82rem"
    fontWeight: 700
    letterSpacing: "0.01em"
  text:
    fontFamily: 'system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif'
    fontSize: "1rem"
    fontWeight: 400
  mono:
    fontFamily: 'ui-monospace, "SF Mono", "Cascadia Code", "JetBrains Mono", Menlo, Consolas, monospace'
    fontSize: "0.8rem"
    fontWeight: 500
components:
  header:
    backgroundColor: "{colors.bg}"
    borderBottom: "1px solid {colors.line}"
    minHeight: "3.75rem"
  mark:
    fontFamily: "{typography.display.fontFamily}"
    fontSize: "0.95rem"
    fontWeight: 700
    textColor: "{colors.ink}"
    accentTextColor: "{colors.accent}"
  nav-link:
    typography: "{typography.text}"
    textColor: "{colors.muted}"
    minHeight: "2.75rem"
  nav-link-hover:
    textColor: "{colors.ink}"
  lang-switch:
    typography: "{typography.mono}"
    backgroundColor: "{colors.surface}"
    border: "1px solid {colors.line}"
    borderRadius: "2px"
    minHeight: "2.75rem"
  lang-switch-active:
    textColor: "{colors.accent}"
  hero-avatar:
    backgroundColor: "linear-gradient(140deg, {colors.line}, {colors.surface-2})"
    border: "2px solid {colors.accent}"
    boxShadow: "4px 4px 0 {colors.accent-deep}"
    cornerRadius: "0"
  hero-kicker:
    typography: "{typography.mono}"
    textColor: "{colors.accent}"
  hero-lead:
    typography: "{typography.text}"
    textColor: "{colors.muted}"
  hero-caret:
    backgroundColor: "{colors.accent}"
    width: "0.5em"
    height: "0.82em"
    animation: "caret-blink 1.1s steps(1) infinite"
  area-tag:
    typography: "{typography.label}"
    fontWeight: 400
    backgroundColor: "{colors.surface-2}"
    border: "1px solid {colors.line}"
    borderRadius: "2px"
  button:
    typography: "{typography.text}"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    border: "1px solid {colors.line}"
    borderRadius: "2px"
    minHeight: "2.75rem"
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
    boxShadowOnHover: "3px 3px 0 {colors.accent-deep}"
  section-title:
    typography: "{typography.heading}"
    textColor: "{colors.ink}"
  section-number:
    fontFamily: "{typography.heading.fontFamily}"
    fontSize: "0.9rem"
    fontWeight: 400
    textColor: "{colors.accent}"
  project-card:
    backgroundColor: "{colors.surface}"
    border: "1px solid {colors.line}"
    borderRadius: "2px"
    boxShadowOnHover: "4px 4px 0 {colors.line-strong}"
  project-card-pending:
    border: "1px dashed {colors.line}"
    backgroundColor: "transparent"
  project-card-body:
    typography: "{typography.text}"
    textColor: "{colors.card-body}"
  project-stack:
    typography: "{typography.mono}"
    textColor: "{colors.muted}"
  project-link:
    typography: "{typography.text}"
    backgroundColor: "{colors.surface-2}"
    border: "1px solid {colors.line}"
    borderRadius: "2px"
    minHeight: "2.5rem"
  status-chip:
    typography: "{typography.label}"
    border: "1px solid currentColor"
    borderRadius: "2px"
  status-chip-live:
    textColor: "{colors.ok}"
  status-chip-soon:
    textColor: "{colors.accent}"
  status-chip-dev:
    textColor: "{colors.info}"
  form-input:
    typography: "{typography.text}"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    border: "1px solid {colors.line}"
    borderRadius: "2px"
  form-status:
    typography: "{typography.text}"
    textColor: "{colors.muted}"
  form-status-ok:
    textColor: "{colors.ok}"
  form-status-error:
    textColor: "{colors.accent}"
  footer:
    typography: "{typography.mono}"
    textColor: "{colors.muted}"
    borderTop: "1px solid {colors.line}"
---

# Design System: Oscuro técnico — Dark Technical with Retro Pixel Accents

## Overview

**Creative North Star: "Readable dark technical, retro as an accent."**

The shipped site is the chosen artboard `design/web-redesign/02-oscuro-tecnico.html` ("Oscuro técnico"), adapted to the real stack (one static HTML page, one external stylesheet, two small external scripts). The base is a calm, readable dark one-pager: near-black ground, rounded-off (2px) surfaces defined by hairline borders, system sans for everything people read, and one amber signal color. On top of that base, the retro/pixel-art wish from the original brief survives **as an accent only** (user decision L6, S1 amendment "Retro como acento, legible de base"): a pixel display face on the name and section titles, a blinking amber caret, square pixel framing on the avatar, and hard, unblurred offset shadows as a hover/focus cue. Nothing that carries reading text is set in the pixel face.

The page is a single document with bilingual ES/EN copy switched without reload, a project section in two groups (published products, then in-development repositories), an About + Contact two-column block, and a footer. Styling lives entirely in `static/css/site.css`; the CSP (`style-src 'self'`, `script-src 'self'`) forbids inline styles, inline scripts and event-handler attributes.

**Key Characteristics:**

- Near-black ground (`#0e0f12`) with two raised surface steps, hairline `#2a2e37` borders, ivory ink and one amber signal color.
- Reading typography is the system sans stack; `ui-monospace` carries labels, stacks and footer. Self-hosted Silkscreen (OFL) is a *pixel accent* restricted to six display roles (see Retro accents).
- Cards, buttons, inputs and chips share a crisp 2px corner radius; the avatar is a square pixel frame.
- One motion in the whole system: the amber caret's `steps(1)` blink. It stops (stays lit) under `prefers-reduced-motion`.
- Fully bilingual ES/EN in one document through `[data-lang="es"|"en"]` sibling pairs toggled with `hidden`; no trackers, no cookies, no external requests.

## Colors

The palette is a dark technical stack: near-black ground, cool neutral surfaces, warm ivory text, one amber signal, and two status hues.

### Primary

- **Signal Amber** (`--accent`, #e8a33d): the only accent in the system, reserved for signal. It colors the caret, the active language option, section numbers, the kicker, the avatar frame and initials, the soon-status chip, the primary button, the error status text, hover/focus borders on links, and the `:focus-visible` ring. Its hover step is **Amber Hover** (`--accent-hover`, #f0b456); `--accent-ink` (#1a1206) is the text color placed on amber fills; **Amber Deep** (`--accent-deep`, #8a5f1c) is the hard pixel shadow cast by the avatar frame and the primary button on hover/focus.
- **Live Green** (`--ok`, #6fcf8a): the "Publicado / Live" status chip and the success form status.
- **Info Blue** (`--info`, #8fb4ff): the "En desarrollo / In dev" and "Experimental" status chips.

### Neutral

- **Ground** (`--bg`, #0e0f12): body background, sticky header (at 90% with a blur), favicon field.
- **Surface** (`--surface`, #16181d): cards, form inputs, secondary buttons, language switch.
- **Surface 2** (`--surface-2`, #1d2027): area tags, project links, the avatar gradient's dark end.
- **Line** (`--line`, #2a2e37): every resting hairline border and section divider; also the avatar gradient's light end.
- **Line Strong** (`--line-strong`, #3d4350): the hover/focus border step and the hard pixel shadow under cards on hover/focus; the inactive separator in the language switch.
- **Ink** (`--ink`, #eceae4): default text, card titles, button labels, tag text.
- **Muted** (`--muted`, #a6a49d): lead paragraph, section subtitles, nav links at rest, kicker-adjacent metadata, tech stacks, footer, input borders' hover step.
- **Card Body** (`--card-body`, #cfccc4): project descriptions and the About paragraph — slightly dimmer than ink so card titles stay dominant.

### Named Rules

**The One Signal Rule.** Amber means "alive or actionable": caret, active language, hover/focus answer, section number, primary action, soon-status chip, validation error. It is never used for resting body text or large decorative fills (selection inversion is the single sanctioned fill).

**The Border-Not-Shadow Rule.** At rest, separation is carried by a 1px `--line` border on a `--surface` step, never by a blurred shadow. Blurred shadows do not exist in this system; the only shadows are hard, unblurred pixel offsets that appear on hover/focus.

## Typography

**Display / Pixel Accent Font:** Silkscreen (self-hosted woff2, `font-display: swap`, with `ui-monospace` fallback) — used only where listed in Retro accents.
**Body Font:** system sans (`system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`)
**Mono Font:** `ui-monospace, "SF Mono", "Cascadia Code", "JetBrains Mono", Menlo, Consolas, monospace`

**Character:** a technical, unfussy reading voice with a retro machine voice layered on top. The sans stack carries every sentence a visitor came to read; the pixel face is a poster accent on the name, section titles and small uppercase labels. The two voices never swap roles.

### Hierarchy

- **Display / name** (`--pixel`, 700, `clamp(1.9rem, 5.5vw, 3.4rem)`, uppercase, line-height 1.15): the H1 only, followed by the amber caret. On narrow screens the H1 sheds to `clamp(1.7rem, 8vw, 2.2rem)`.
- **Heading** (`--pixel`, 700, `clamp(1.25rem, 2.6vw, 1.65rem)`, uppercase): the three H2 section titles. Each is prefixed by a small **section number** (`--pixel`, 400, 0.9rem, amber).
- **Hero name kicker** (`--mono`, 500, 0.85rem, amber): the `// desarrollador, siempre aprendiendo` line.
- **Lead** (sans, 400, 1.2rem / 1.05rem mobile, `--muted`): the hero introduction, capped at 40rem.
- **Card title** (sans, 650, 1.2rem, `--ink`): project names.
- **Card body** (sans, 400, 0.95rem, `--card-body`): project descriptions.
- **Tech stack line** (`--mono`, 400, 0.78rem, `--muted`): what each project is built with.
- **Labels** (`--pixel`, 700 at 0.82rem for status chips; 400 at 0.85rem for area tags): uppercase, never below 0.8rem.
- **UI text** (sans, 0.9–0.95rem): nav links, buttons, form labels, form status.
- **Footer** (`--mono`, 0.8rem, `--muted`): the single legal/cookies line.

## Layout

One centered column, `max-width: 72rem`, horizontal padding `1.5rem` (`1.15rem` below 640px). Document order: sticky header → hero → Projects section (`#proyectos`) → About + Contact section (`#sobre-mi`, `#contacto`) → footer. Stretching flex column (`min-height: 100dvh`) so the footer sits at the bottom on short viewports. Sections that are anchor targets carry `scroll-margin-top` (5rem desktop, 7rem mobile header) so the sticky header never covers a heading.

- **Header:** sticky top bar, `min-height: 3.75rem`, mark on the left (pushed by `margin-right: auto`), nav links, language switch on the right. From 720px down the bar wraps into two rows: mark + language switch on the first row, the three section links spread across a compact second row (nav is never hidden).
- **Hero:** two-column grid (`auto 1fr`, 2rem gap, vertically centered), avatar on the left, kicker → H1 → lead → area tags → actions on the right. Padding `5.5rem 0 4.5rem`; below 640px it stacks into one column with `2.75rem 0 2.5rem` padding and a 5rem avatar.
- **Projects:** section head (H2 + one-line subtitle, `space-between`, wrapping), then a 3-column card grid (2 columns ≤960px, 1 column ≤640px), then the mono group subhead `// en desarrollo — código en GitHub`, then the second 3-column grid.
- **About + Contact:** two-column grid (1fr 1fr, 3rem gap; one column ≤960px). About is a heading + one short paragraph; Contact is a heading + lead line + the form.
- **Cards:** flex column so the stack line sits at the bottom (`margin-top: auto`) and links align across a row. Card top row is a wrapping `space-between` row of title + status chip.
- **Touch targets:** every interactive control is at least 44px tall on mobile (`min-height: 2.75rem` on nav links, buttons, language switch, project links, mark).

## Elevation & Depth

Flat by default; depth is border + surface step. There are **no blurred shadows** in this system. Two hard, unblurred pixel offsets exist as a retro interaction cue:

1. **Avatar frame** — always visible: 2px amber border on square corners plus `4px 4px 0 var(--accent-deep)` (`3px 3px 0` on mobile).
2. **Hover/focus pixel cue** — cards get `4px 4px 0 var(--line-strong)` and a matching border step on hover or `:focus-within`; the primary button gets `3px 3px 0 var(--accent-deep)` on hover/focus. The pending (dashed) card does not raise on hover — it is not interactive.

The sticky header sits above content at `z-index: 10` with a translucent ground and `backdrop-filter: blur(8px)`.

## Shapes

- **Radius:** 2px on cards, buttons, inputs, chips, tags, links and the language switch — crisp and slightly squared to read technical/pixel. **0px on the avatar** (a square pixel frame). Nothing is a full pill or a circle.
- **Borders:** 1px `--line` at rest, `--line-strong` on hover/focus, 1px `currentColor` for status chips, 2px amber for the avatar. The pending card uses a **dashed** border with a transparent fill to signal "not yet a live link".
- **Divider:** 1px `--line` between sections, above the footer and under the header.
- **Caret:** a solid amber block (`0.5em × 0.82em`) after the name in the H1, no rounding.
- **Favicon:** 32×32 dark rounded-off square with a 2px amber border and an amber caret block — the system in miniature.

## Retro accents

Retro/pixel art is an **accent over a readable base** (S1 amendment, L6). These are the hard rules for where it may appear:

**Where the pixel font (Silkscreen) is allowed — and nowhere else:**

1. The header mark (`jesusjbriceno.dev`, 0.95rem desktop / 0.8rem mobile, 700).
2. The name H1 (the large display clamp, 700).
3. The three section H2 titles (`Proyectos`, `Sobre mí`, `Contacto` — heading clamp, 700).
4. The section numbers `01 / 02 / 03` (0.9rem, 400, amber).
5. The avatar initials `JB` inside the avatar frame (2rem desktop / 1.5rem mobile, 700, amber).
6. Status chips (`Publicado/Live`, `Pronto/Soon`, `En desarrollo/In dev`, `Experimental` — 0.82rem, 700) and area tags (0.85rem, 400).

**Minimum size:** chips and tags never go below ~0.8rem (13px); the shipped values are 0.82rem and 0.85rem. If a chip label grows, give it room by wrapping the card top row — never shrink the label.

**Never pixel:** lead paragraph, card titles, card descriptions, tech stack lines, buttons, nav links, form labels/inputs/status, footer — all stay system sans or `ui-monospace`.

**Caret:** a solid amber block placed after the name inside the H1, `aria-hidden`. It blinks with `steps(1)` at 1.1s (hard cut, no fade). Under `prefers-reduced-motion: reduce` the animation is removed and the caret stays lit.

**Hard shadows (pixel cue):** unblurred offset shadows only, never blurred: avatar frame (always), cards on hover/`:focus-within`, primary button on hover/focus. Shadows never move or animate.

**Not used:** no scanlines, no CRT flicker, no glitch effects, no dust/parallax animation, no pixel-art raster images, no marquee.

**Reduced motion:** all transitions collapse and the caret animation is disabled while staying visible; smooth scrolling is turned off.

## Components

### Header

Sticky top bar with the mark, three section links and the language switch. Mark is `jesusjbriceno` + amber `.dev`, uppercase pixel font, min-height 44px, linking to `#top`. Nav links are sans, `--muted` at rest, `--ink` on hover, 44px tall. Mobile (≤720px) wraps: mark + switch on row one, nav links spread on row two above a hairline.

### Language Switch

`ES · EN`, always both visible, 44px tall, mono 600 0.8rem, surface fill, 1px line border, 2px radius. The **active** language is highlighted in amber by CSS alone: `html[lang="es"] .lang__opt--es` / `html[lang="en"] .lang__opt--en`; the separator dot is `--line-strong`. Shipped as `<button id="lang-switch" role="switch" aria-checked>`; `static/js/lang.js` flips visibility of every `[data-lang]` node via `hidden`, updates `html[lang]` and `aria-checked`, persists the choice in `localStorage` (`jbdev-lang`) and defaults to the browser language with Spanish fallback. Every visible string in the page exists as an ES/EN sibling pair (the switch pair itself and the avatar initials are language-neutral and intentionally outside `[data-lang]`).

### Hero, Avatar and Caret

Two-column hero. The avatar is a 7.5rem square pixel frame (5rem mobile): 2px amber border, no radius, dark gradient fill, hard amber-deep shadow, pixel "JB" initials, `role="img"` with a bilingual label. A future photo replaces the `<span class="avatar">` with a single `<img class="avatar" ...>` (CSP `img-src 'self'`); the class keeps the pixel frame, and `object-fit: cover` is already set. The H1 carries the name in pixel uppercase with the amber caret after it. Below it: lead paragraph, area tags, and the action row (amber primary "Ver proyectos" anchor + outline GitHub/LinkedIn buttons).

### Area Tags

Wrapping list of pixel uppercase labels on `--surface-2` with 1px `--line` border and 2px radius; 0.85rem, 400, `.35rem .6rem` padding.

### Buttons

44px tall, 2px radius, sans 600 0.95rem. Default: surface fill, line border, ink text; hover border steps to `--muted`. Primary: amber fill, `--accent-ink` text, hover `--accent-hover` + hard `3px 3px 0 var(--accent-deep)` shadow (also on `:focus-visible`). Disabled: 60% fill with progress cursor. Focus ring is the global 2px amber `:focus-visible` outline at 3px offset.

### Project Card

`--surface` fill, 1px `--line` border, 2px radius, 1.4rem padding, flex column. Top row: sans 650 1.2rem title + status chip (wrapping). Body: sans 0.95rem `--card-body`. Stack line: mono 0.78rem `--muted`, pushed to the bottom. Links row: wrapping row of 0.88rem 600 links on `--surface-2` with 1px line border; hover turns border and text amber; 2.5rem tall desktop / 2.75rem mobile. Hover or `:focus-within` raises a hard `4px 4px 0 var(--line-strong)` shadow and `--line-strong` border. The pending variant (`card--pending`) uses a dashed border, transparent fill, no links, and no hover shadow.

### Status Chips

Pixel uppercase labels, 0.82rem 700, `1px solid currentColor` border, 2px radius, `white-space: nowrap`: `chip--live` = `--ok`, `chip--soon` = `--accent`, `chip--dev` = `--info`. Text pairs: Publicado/Live, Pronto/Soon, En desarrollo/In dev, Experimental/Experimental.

### Section Head & Group Subhead

Section head is a wrapping `space-between` row: pixel H2 with amber section number, and a sans `--muted` one-line subtitle. The in-development group is introduced by a mono subhead (`// en desarrollo — código en GitHub`), not a second H2.

### About & Contact

About: pixel H2 + one sans 1.1rem `--card-body` paragraph capped at 34rem. Contact: pixel H2 + sans `--muted` lead + the form.

### Contact Form

`id="contact-form"`, fields `name` / `email` / `message` (sans labels 0.9rem 600; inputs and textarea on `--surface`, 1px line border, 2px radius, 0.7rem .85rem padding, amber 2px focus ring at 1px offset; textarea min-height 8rem). A visually hidden honeypot paragraph (`.hp`, clipped off-screen, `aria-hidden`, `tabindex="-1"`) carries `name="honeypot"`. Submit is the amber primary button (`id="contact-send"`); status is a separate `<p id="contact-status" role="status" aria-live="polite">` with `min-height: 1.5rem`, `--muted` at rest, `form-status--ok` in `--ok`, `form-status--err` in `--accent`. `static/js/contact.js` keeps the existing behaviour: POST `application/x-www-form-urlencoded` with fields `name`, `email`, `message`, `honeypot`, `_formLoadedAt` to the n8n webhook, `credentials: 'omit'`, 15s abort timer, client validation (name ≥ 2 chars, email regex, message ≥ 10 chars, empty honeypot), `403`-specific message, status text set via `textContent` only. Messages are sentence case in both languages.

### Footer

1px `--line` top border, mono 0.8rem `--muted` line: `© 2026 Jesús Briceño · sin cookies · sin rastreadores` / `… no cookies · no trackers`.

## Do's and Don'ts

### Do:

- **Do** keep every reading string in the system sans or mono stacks; reserve Silkscreen for the six roles listed in Retro accents.
- **Do** keep chips and tags at 0.8rem or larger (shipped: 0.82rem / 0.85rem) and let the card top row wrap instead of shrinking them.
- **Do** use the 2px radius token for cards, buttons, inputs, chips, tags and links, and keep the avatar square (0px).
- **Do** use hard, unblurred offset shadows only as the documented pixel cue (avatar always; cards/primary button on hover/focus); never blurred shadows.
- **Do** use the amber caret after the name with `steps(1)` at 1.1s, and keep it still and lit under `prefers-reduced-motion`.
- **Do** separate surfaces with 1px `--line` / `--line-strong` borders and the surface steps.
- **Do** keep every visible string as an ES/EN `[data-lang]` sibling pair; keep the language switch options out of `[data-lang]` so both stay visible, with the active one highlighted via `html[lang]`.
- **Do** keep all CSS in `static/css/site.css` and all JS in `static/js/*.js` — no inline styles, scripts, `<style>` blocks or event-handler attributes (CSP).
- **Do** keep the pixel font files self-hosted with `font-display: swap` and the `ui-monospace` fallback.

### Don't:

- **Don't** set body copy, card titles, descriptions, buttons, nav, form text or the footer in Silkscreen.
- **Don't** add scanlines, flicker, glitch, dust/parallax or any second animation; the caret blink is the only motion.
- **Don't** use radius above 2px on components or make the avatar a circle.
- **Don't** use blurred shadows, gradients as decoration, or amber as a resting text color or large fill.
- **Don't** hide the navigation on mobile; it must stay reachable in the header (wrapped second row).
- **Don't** show a link for a project that is not published (Universo Invisible is `Pronto/Soon`, dashed card, no link).
- **Don't** reintroduce inline `style`/`script`, external requests, fonts, trackers or cookies.

## Accessibility

- **Contrast:** ink on bg ≈ 15:1; `--card-body` on surface ≈ 11:1; muted on surface/bg ≥ 4.5:1; amber on bg ≈ 9:1; `--accent-ink` on amber ≈ 9:1; `--ok` and `--info` chips on surface ≥ 7:1.
- **Focus:** global `:focus-visible` is a 2px solid amber outline with 3px offset and 2px radius; inputs use a 2px amber outline at 1px offset. Focus is never removed.
- **Touch targets:** 44px minimum height on nav links, buttons, language switch, mark and (on mobile) project links.
- **Semantics:** one `<h1>` (the name), `<h2>` per section, `<h3>` per project card, `<article>` per card, `<nav>` with a bilingual `aria-label`, footer landmark, form labels bound with `for`, `role="status"` + `aria-live="polite"` on the form status, `aria-hidden` on the decorative caret and section numbers, `role="img"` + bilingual label on the initials avatar, `aria-checked` synced on the `role="switch"` language control, `<html lang>` updated by `lang.js`.
- **Honeypot:** hidden visually and from assistive tech (`clip`, `aria-hidden`, `tabindex="-1"`) while remaining in the form for bots.
- **Reduced motion:** `prefers-reduced-motion: reduce` removes the caret animation (caret stays lit), collapses transitions and disables smooth scrolling.
- **Zoom/reflow:** single column at 390px with no horizontal scrolling; text-based layout wraps rather than clips.

## CSP & Performance

- **CSP shipped by nginx:** `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src https://n8n.jesusjbriceno.dev; base-uri 'none'; form-action 'none'; frame-ancestors 'none'`. Therefore: no inline `<script>`, no `<style>`, no `style="…"` attributes, no `on*` handlers — all CSS in `static/css/site.css`, all JS in `static/js/lang.js` and `static/js/contact.js`. The favicon is an inline `data:image/svg+xml` URI, which `img-src data:` allows.
- **Assets:** one stylesheet, two small scripts, two woff2 files (only loaded on pages that use the pixel face — this one), one HTML page. No build step, no framework, no external requests at load time; the only network request is the contact form POST to the n8n webhook on submit.
- **Fonts:** self-hosted Silkscreen 400/700 with `font-display: swap` and `ui-monospace` fallback; system sans/mono stacks need no download.
- **Bilingual:** no reload, no extra requests; `lang.js` toggles `hidden` on `[data-lang]` pairs and persists the choice in `localStorage` (`jbdev-lang`), defaulting to the browser language with Spanish fallback.
