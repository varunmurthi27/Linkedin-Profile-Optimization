# Design System — Purely Personal Brand Tokens

## Primary Brand Colors

```css
:root {
  /* ── PURELY PERSONAL BRAND ─────────────────────── */
  --primary:        #E8294C;   /* Purely Personal Red/Pink — primary CTAs, headings, badges */
  --primary-dark:   #C4203D;   /* Darker red — hover states */
  --primary-light:  #F5607A;   /* Lighter red — tints, soft accents */

  --black:          #0A0A0A;   /* Near-black — dark backgrounds, strong text */
  --white:          #FFFFFF;   /* Pure white — card backgrounds, text on dark */
  --off-white:      #F8F7F5;   /* Warm off-white — page background */
  --gray:           #E4E3E0;   /* Light gray — dividers, borders */
  --gray-text:      #555555;   /* Medium gray — secondary copy */
  --gray-light:     #F2F1EE;   /* Very light gray — alt section backgrounds */

  /* ── SCORE INDICATORS (neutral — not brand) ────── */
  --score-high:     #16A34A;   /* Green — strong scores (8–10) */
  --score-mid:      #D97706;   /* Amber — mid scores (5–7) */
  --score-low:      #DC2626;   /* Red — weak scores (1–4) */

  /* ── TYPOGRAPHY ─────────────────────────────────── */
  --font-heading:   'Poppins', sans-serif;   /* Bold weight = display */
  --font-body:      'Poppins', sans-serif;

  /* ── RADIUS ─────────────────────────────────────── */
  --radius-sm:      8px;
  --radius-md:      16px;
  --radius-lg:      28px;
  --radius-pill:    9999px;

  /* ── SHADOWS ─────────────────────────────────────── */
  --shadow-primary: 0 8px 32px rgba(232,41,76,0.22);
  --shadow-card:    0 4px 24px rgba(0,0,0,0.07);
  --shadow-lift:    0 12px 48px rgba(0,0,0,0.13);
}
```

## Color Usage Guide

| Token | Hex | Use For |
|-------|-----|---------|
| `--primary` | `#E8294C` | CTA buttons, score badges, section accents, cover ring |
| `--primary-dark` | `#C4203D` | Hover states on buttons |
| `--primary-light` | `#F5607A` | Tinted backgrounds, soft highlights |
| `--black` | `#0A0A0A` | Cover page bg, audit card headers, strong headings |
| `--white` | `#FFFFFF` | Card backgrounds, text on dark surfaces |
| `--off-white` | `#F8F7F5` | Page background, alternating sections |
| `--gray` | `#E4E3E0` | Dividers, card borders, track bars |
| `--score-high` | `#16A34A` | Scores 8–10 (green) |
| `--score-mid` | `#D97706` | Scores 5–7 (amber) |
| `--score-low` | `#DC2626` | Scores 1–4 (red) |

## Score Color Mapping

```
Score 8–10  →  score-high  (#16A34A)  · CSS class: score-card--green
Score 5–7   →  score-mid   (#D97706)  · CSS class: score-card--orange
Score 1–4   →  score-low   (#DC2626)  · CSS class: score-card--red
```

## Typography System (Purely Personal Style)

```css
/* Heading style — bold, tight tracking, impactful */
.heading {
  font-family: 'Poppins', sans-serif;
  font-weight: 800;
  letter-spacing: -0.02em;
  line-height: 1.1;
}

/* Labels — uppercase, wide tracking */
.label {
  font-family: 'Poppins', sans-serif;
  font-weight: 700;
  font-size: 11px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--primary);
}

/* Body — readable, medium weight */
.body {
  font-family: 'Poppins', sans-serif;
  font-weight: 400;
  font-size: 15px;
  line-height: 1.75;
}
```

## Purely Personal Visual Style Rules

```
DO:
✓ Red (#E8294C) as the dominant accent — bold and confident
✓ Black backgrounds on cover, section headers, and CTA pages
✓ White cards with subtle shadow on off-white background
✓ Bold uppercase labels in red before section titles
✓ Clean sans-serif typography — high weight contrast (800 vs 400)
✓ Strong geometric shapes — rectangles, pill badges
✓ Minimal decoration — let the copy and colour do the work

DO NOT:
✗ Purple, blue, or generic tech gradients
✗ Decorative flourishes or illustration
✗ Rounded "friendly" UI — keep it sharp and authoritative
✗ Multiple competing accent colours
✗ Orange (that's not the Purely Personal brand palette)
```

## Grade Scale

```
90–100  →  S  (Exceptional — Top 1%)
80–89   →  A  (Strong — Top 10%)
65–79   →  B  (Good — needs refinement)
50–64   →  C  (Average — leaving leads on table)
35–49   →  D  (Below average — urgent attention needed)
0–34    →  F  (Starting from scratch)
```

## Typography

```
Font family:  Poppins (Google Fonts)
Weights used: 300 · 400 · 500 · 600 · 700 · 800 · 900

Scale:
--text-xs:    11px  (labels, metadata)
--text-sm:    13px  (secondary, tips)
--text-base:  15px  (body copy)
--text-lg:    18px  (lead paragraphs)
--text-xl:    24px  (section headings)
--text-2xl:   32px  (page titles)
--text-3xl:   40px  (hero headings)
--text-4xl:   52px  (cover score)
```

## Radius System

```
--radius-sm:    8px
--radius-md:   16px
--radius-lg:   28px
--radius-pill: 9999px
```

## Shadow System

```
--shadow-card:    0 4px 24px rgba(0,0,0,0.08)
--shadow-lift:    0 12px 48px rgba(0,0,0,0.14)
--shadow-primary: 0 8px 32px rgba(244,134,63,0.25)
```

---

# Scoring Rubric — Full Methodology

## How to Calculate the Final Score

```
Each of the 9 sections is scored out of 10.
Maximum raw score = 90.
Formula: (raw score / 90) × 100 = final score out of 100

Example:
Section scores: 7 + 3 + 6 + 4 + 2 + 5 + 7 + 4 + 5 = 43
Final score: (43 / 90) × 100 = 47.8 → rounded to 48/100 → Grade: D
```

## Section Weight Rationale

Sections are not weighted equally in importance, but they are scored equally out of 10 to keep the system simple.

Priority order (most impact on leads):
```
1st  Headline         — first thing ICP sees in search/feed
2nd  About Section    — where decisions to connect are made
3rd  Niche Density    — overall coherence of the profile
4th  Featured Section — conversion asset visibility
5th  Profile Photo    — first impression, trust signal
6th  Banner           — brand authority signal
7th  Experience       — credibility depth
8th  Skills           — search discoverability
9th  Content Activity — social proof and consistency
```

---

# Banner Brief Templates — By Niche

## Template 1 — Service Provider / Consultant
```
VISUAL DIRECTION:
Dark background (#0A0A0A or brand colour)
Large white headline text left-aligned
Subtle geometric or gradient pattern on right side
Small headshot or logo bottom right

HEADLINE ON BANNER (under 8 words):
"[Outcome] for [ICP] · [Brand]"
Example: "5 Inbound Leads a Week · Purely Personal"

SUBTEXT (under 12 words):
"[Method/system name] · [Social proof signal]"
Example: "The LinkedIn Content System · Used by 200+ Founders"

CTA ELEMENT:
"Book a Free Call → [website]"
OR
"DM me '[KEYWORD]' to get started"

CANVA TEMPLATE:
Size: 1584 × 396 px (LinkedIn Banner)
Search: "LinkedIn Banner" in Canva
Recommended style: Dark/Professional
```

## Template 2 — Coach / Creator
```
VISUAL DIRECTION:
Brand colour background (warm, approachable)
Headshot on right side (professional, smiling)
Bold white headline on left

HEADLINE ON BANNER:
"I Help [ICP] [Outcome]"
Example: "I Help Health Coaches Hit $10K Months"

SUBTEXT:
"[Your method] · [Result or community size]"
Example: "Content-First Strategy · 200+ Clients"

CTA ELEMENT:
"Follow for [content type] →"
OR
"Free [Resource] → [link]"
```

## Template 3 — Founder / Executive
```
VISUAL DIRECTION:
Clean white or off-white background
Orange or brand colour accent stripe (left side)
Name + title in dark type
Company logo top right

HEADLINE ON BANNER:
"[Company name] · [What it does in 5 words]"
Example: "Purely Personal · AI Personal Branding for Founders"

SUBTEXT:
"[Key metric or social proof]"
Example: "Helping 500+ Founders Build Authority on LinkedIn"

CTA ELEMENT:
Keep minimal — let the profile photo do the work
```

## Canva Instructions (for all banners)
```
1. Go to canva.com → search "LinkedIn Banner"
2. Select a dark or brand-coloured template
3. Upload your professional headshot
4. Replace placeholder text with the exact copy from the brief above
5. Download as PNG (highest quality)
6. Upload to LinkedIn: Profile → Edit → Background photo
7. Check how it looks on mobile — LinkedIn crops banners differently

Standard size: 1584 × 396 px
Safe zone: Keep important content in centre 1200 × 300 px
```
