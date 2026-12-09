---
name: "AM. Portfolio Design System"
description: "Low-contrast, eye-friendly Midnight Navy dark-mode design system with translucent slate glassmorphism, calm sky-blue accents, and bilingual EN/AR typography."
---

## Overview

The **AM. Portfolio Design System** embodies a calm, Silicon Valley senior software engineer aesthetic inspired by Linear, Vercel, and Raycast. Designed for Engineer Abdullah Mohammed (Web Developer & AI Enthusiast), it prioritizes eye comfort through deep midnight navy surfaces, translucent slate glass cards, generous breathing room, and strictly rounded geometry. Every surface and component supports seamless bilingual switching between English (`LTR`) and Arabic (`RTL`).

## Colors

The palette avoids harsh `#000000` or glaring neon hues. Deep Midnight Navy grounds the canvas, while Translucent Slate Glass surfaces (`rgba(30, 41, 59, 0.6)`) and Calm Sky Blue (`#38BDF8`) create quiet visual hierarchy and focal clarity.

- **Primary (`#38BDF8`):** Calm Sky Blue for primary calls to action, active states, and key highlights, paired with `#0B1120` text for crisp legibility.
- **Secondary (`#8083FF`) & Indigo Accent (`#6366F1`):** Soft Indigo for ambient radial depth, secondary accents, and AI-focused badges.
- **Surfaces (`#0B1120` / `#0F172A` / `#1E293B`):** Layered midnight navy and slate neutrals that step gently outward in elevation.

```yaml
colors:
  sky-accent: "#38BDF8"
  indigo-accent: "#6366F1"
  midnight-navy: "#0B1120"
  midnight-slate: "#0F172A"
  slate-glass: "#1E293B"
  primary: "#38BDF8"
  on-primary: "#0B1120"
  primary-container: "#004C69"
  on-primary-container: "#E3F3FF"
  secondary: "#8083FF"
  on-secondary: "#07006C"
  secondary-container: "#2F2EBE"
  on-secondary-container: "#E1E0FF"
  surface: "#0B1120"
  surface-container-low: "#0F172A"
  surface-container: "#1E293B"
  surface-container-high: "#2A364B"
  on-surface: "#EEF0FF"
  on-surface-variant: "#A5ABBF"
  outline: "#71778A"
  outline-variant: "#2A3040"
  success: "#34D399"
  on-success: "#052E22"
  error: "#FF897D"
  on-error: "#410002"
```

## Typography

A three-family typographic system pairs **Plus Jakarta Sans** for crisp geometric English display headings, **IBM Plex Sans Arabic** for seamless bilingual body copy across both English (`LTR`) and Arabic (`RTL`), and **JetBrains Mono** for code snippets, version tags, and technical metadata.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 56px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  body-lg:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.25px
```

## Layout & Spacing

The layout uses a **Fluid Grid** on mobile (`390px`) and a **Fixed-Max-Width 12-Column Grid** (`max-w-6xl`, `1152px`) on desktop (`1280px`). An 8px base spacing rhythm keeps cards, bento grids, and timelines balanced without crowding.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Depth is achieved through **Translucent Glassmorphism** and subtle tonal layering rather than heavy drop shadows. Primary cards use translucent slate (`rgba(30, 41, 59, 0.6)`) with `backdrop-filter: blur(12px)` and hairline borders (`rgba(148, 163, 184, 0.12)`). Ambient sky-blue and soft-indigo radial glows sit quietly behind the hero portrait and featured sections.

## Shapes

Every interactive element and container uses strictly rounded corners with zero sharp edges: `12px` (`DEFAULT` / `md`) for buttons, inputs, and filter tabs; `16px` (`lg`) for standard cards and skill tiles; `24px` (`xl`) for bento containers, project cards, and modals; and `9999px` (`full`) for status pills and avatar rings.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is calm, responsive, and understated. Button hovers and language toggles complete in `150ms`, while scroll-reveal transitions (`IntersectionObserver`) gently translate and fade cards into view over `400ms` using an ease-out deceleration curve. All animations respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  card-lift:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is direct, technical, and confident without hype or buzzwords. English uses sentence case for headings and verb-led CTAs ("Explore Projects", "Download CV", "Send Message"). Arabic copy uses modern, crisp technical phrasing ("استكشف المشاريع", "تحميل السيرة الذاتية", "إرسال الرسالة") with balanced RTL alignment.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
