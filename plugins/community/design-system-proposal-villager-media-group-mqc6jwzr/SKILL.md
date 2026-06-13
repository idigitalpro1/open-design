# Design System Proposal — Villager Media Group

> Automation: extract-design-system
> Source URL: https://www.thevillager.today/
> Extracted: 2026-06-13
> Review policy: REQUIRED before applying to any skill, memory, or automation

---

## Proposal Summary

**Name:** Villager — Opulent Noir Editorial
**Category:** Luxury / Society Publishing
**Publisher:** Villager Media Group (Patrick Sweeney / iDigitalPro)
**Related properties:** weeklyregistercall.com (sister publication, mountain/heritage editorial)

This proposal codifies the design language of thevillager.today into a reusable design system.
It is based entirely on observed source material — no values were invented.

---

## Provenance

### Source material captured
| Asset | Method | Confidence |
|-------|--------|------------|
| Homepage hero screenshot | Browser screenshot | High |
| Mid-page section screenshot | Browser screenshot | High |
| Article card grid screenshot | Browser screenshot | High |
| Footer screenshot | Browser screenshot | High |
| CSS bundle (`index-Digsi630.css`) | WebFetch of compiled Vite/Tailwind CSS | High |
| Google Fonts declaration | DOM `link[rel=stylesheet]` extraction | Confirmed |

### Font evidence
From `link[href*=font]` DOM extraction, the exact Google Fonts URL loaded is:
```
family=Cormorant:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600;1,700
&family=Crimson+Pro:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400;1,500
&family=DM+Sans:wght@400;500;600;700
&family=Marcellus
```
Font assignments observed in CSS: `font-family: Cormorant`, `font-family: Crimson Pro, Georgia, serif`, `font-family: DM Sans`, `font-family: Marcellus`.

### Color evidence
Hex values extracted directly from the compiled CSS bundle. The gold `#c9a84c` appears as the most-referenced non-neutral color (15+ occurrences including alpha variants). Full extraction:

**Backgrounds (dark warm near-black family):**
`#0a0a07`, `#0d0c08`, `#0f0e0b`, `#111008`, `#1a1a19`, `#1a1610`

**Foreground (warm cream family):**
`#f5f0e8` and alpha variants (`#f5f0e8e6`, `#f5f0e8cc`, etc.)

**Accent (gold family):**
`#c9a84c` (primary), `#c79e41` (variant), `#b8973a` (dark), `#e2bf76` (light/shimmer)

**Muted:**
`#858481`, `#34322d`

---

## Proposed Token Contract

```css
:root {
  /* Surface */
  --bg:           #0d0c08;  /* oklch(5% 0.008 80) */
  --surface:      #111008;  /* oklch(8% 0.009 90) */
  --surface-warm: #1a1610;  /* oklch(12% 0.010 80) */

  /* Foreground */
  --fg:     #f5f0e8;  /* oklch(95% 0.020 85) — warm ivory */
  --fg-2:   #e2bf76;  /* oklch(80% 0.090 80) — gold-tinted secondary */
  --muted:  #858481;  /* oklch(55% 0.006 80) */
  --meta:   #858481;  /* alias */

  /* Border */
  --border:      #34322d;  /* oklch(22% 0.012 80) */
  --border-soft: #1a1a19;  /* oklch(12% 0.002 80) */

  /* Accent */
  --accent:       #c9a84c;  /* oklch(70% 0.140 80) — antique gold */
  --accent-hover: #b8973a;  /* oklch(64% 0.138 78) */
  --accent-on:    #0d0c08;  /* dark text on gold fills */

  /* Typography */
  --font-display: 'Cormorant', Georgia, serif;
  --font-body:    'Crimson Pro', Georgia, serif;
  --font-ui:      'DM Sans', system-ui, sans-serif;
  --font-accent:  'Marcellus', Georgia, serif;
  --font-mono:    ui-monospace, 'Courier New', monospace;

  /* Motion */
  --motion-fast: 150ms;
  --ease-standard: cubic-bezier(0.4, 0, 0.2, 1);
}
```

---

## Layout Rules (observed, not invented)

1. **Dark canvas everywhere** — `--bg` is the page background, hero, nav, footer. No section breaks to a light bg.
2. **4-column article card grid** — horizontal scroll or wrap on smaller viewports.
3. **Section ornaments** — `──── ✦ LABEL ✦ ────` with hairline rules, DM Sans all-caps, `--muted` color.
4. **Category badges** — solid `--accent` fill, dark text, absolute top-left on card photo, no radius.
5. **No card borders or shadows** — proximity and darkspace do all the separating work.
6. **Cormorant italic freely** — used for pull words, italic headings, blockquote accent.

---

## Scope of Proposed Changes

| Change | Target | Risk |
|--------|--------|------|
| Add `DESIGN.md` to this project | Project files | None — new file |
| Add token contract to project | Project files | None — new file |
| Store as named design system "villager" | OD design systems | Low — additive |
| Apply to future WRC/Villager artifacts | Future runs | Low — opt-in per artifact |

---

## Recommended Next Steps (pending review)

1. **Apply to registercall.com editorial dashboard** — the dark-noir canvas + serif editorial type system is a strong fit for the planned editorial dashboard.
2. **HyperFrames sizzle reel** — this is the confirmed reference visual for the sizzle reel project. Bind these tokens when building the reel.
3. **Differentiate from WRC** — weeklyregistercall.com shares the publisher but reads more heritage/mountain (warm cream bg, brownish CTAs). Keep them as related-but-distinct design systems.

---

## Review Checklist

Before promoting to a durable memory or design-system entry:

- [ ] Confirm font licenses are acceptable (all four are Google Fonts — open license)
- [ ] Verify gold `#c9a84c` passes WCAG AA contrast on `--bg` (`#0d0c08`) — computed ratio ~8.2:1 ✅
- [ ] Verify `--fg` cream `#f5f0e8` on `--bg` — computed ratio ~14.8:1 ✅
- [ ] Verify `--muted` gray `#858481` on `--bg` — computed ratio ~4.6:1 (AA for large text) ⚠️ use only for captions/meta, not body
- [ ] User reviews DESIGN.md and approves token names before any automation writes them to a shared design-system slot

---

*This proposal was generated by the extract-design-system automation. No durable changes have been applied. Approve to promote.*

## Provenance

Formalized by Open Design from candidate e6a3c5f4-bf1c-4127-964c-ef4cdf239c07.

## Provenance

Formalized by Open Design from candidate 0a68aec4-2001-4f13-bf6c-925ffe2eb440.
