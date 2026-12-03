---
name: "إشارة (Ishara) — Egyptian Sign Language Design System"
description: "Soft, warm, calm, and accessible Arabic-first RTL design system for real-time Egyptian Sign Language recognition."
---

## Overview

**إشارة (Ishara)** is a real-time Egyptian Sign Language (ESL) recognition mobile web app designed for Deaf users, their families, students, and public service desks. The visual language is **soft, warm, elegant, and calm**, rooted in a modern Egyptian identity.

- **Directionality:** Strict Arabic-first right-to-left (`dir="rtl"`) layout, with compact English subtitles for bilingual clarity.
- **Clarity & Accessibility:** Generous breathing room, large touch targets (minimum 48px), and high-contrast navy typography on blush-white surfaces so recognized words remain legible from one meter away.
- **Atmospheric Craft:** Gentle powder-blue to soft-pink gradients, 24px rounded corners, extra-diffused ambient shadows, and subtle low-opacity calligraphic curves in the background that never obscure the camera preview or text.

## Colors

The palette pairs a trustworthy **Primary Blue** (`#2F5BD3`) and warm **Deep Pink** (`#B83272`) on a calm **Blush-White** (`#FFF8FB`) canvas, anchored by **Deep Navy** (`#1E2150`) typography. Gentle gradients bridge **Powder Blue** (`#BFD7FF`) and **Soft Pink** (`#F6A5C6`).

- **Primary Blue (`primary`):** Used for primary buttons, active states, and the start of confidence/border gradients.
- **Deep Pink (`deep-pink`):** Used for warm accents, highlight labels, and the end of confidence/border gradients.
- **Powder Blue & Soft Pink (`powder-blue`, `soft-pink`):** Used for soft gradient borders, progress bars, and calm background accents.
- **Surface & Text (`surface`, `on-surface`):** `#FFF8FB` blush-white background with `#FFFFFF` elevated cards and `#1E2150` deep navy ink for maximum legibility.

```yaml
colors:
  primary: "#2F5BD3"
  on-primary: "#FFFFFF"
  deep-pink: "#B83272"
  on-deep-pink: "#FFFFFF"
  soft-pink: "#F6A5C6"
  on-soft-pink: "#1E2150"
  powder-blue: "#BFD7FF"
  on-powder-blue: "#1E2150"
  surface: "#FFF8FB"
  surface-container-low: "#FEFBFF"
  surface-container: "#EFF0FF"
  surface-container-pink: "#FFECF0"
  surface-card: "#FFFFFF"
  on-surface: "#1E2150"
  on-surface-variant: "#3F4273"
  outline: "#7073A7"
  outline-variant: "#E0E1F2"
  success: "#1B7A4B"
  on-success: "#FFFFFF"
  success-container: "#E6F5ED"
  on-success-container: "#0E4D2E"
```

## Typography

A dual-font Arabic pairing balances expressive cultural warmth with effortless scanning:

- **Aref Ruqaa (`font-display`):** Soft, flowing Arabic calligraphy reserved **strictly** for the app title ("إشارة") and the large recognized word ("صباح الخير") so the focal word stands out immediately from one meter away.
- **Tajawal (`font-body`):** Clean, rounded Arabic sans-serif used for all UI controls, status lines, confidence metrics, emotion chips, word history chips, and English subtitles.

```yaml
typography:
  display-lg:
    fontFamily: "Aref Ruqaa"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 64px
    letterSpacing: 0px
  display-lg-mobile:
    fontFamily: "Aref Ruqaa"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Aref Ruqaa"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Aref Ruqaa"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: 0px
  title-md:
    fontFamily: "Tajawal"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Tajawal"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Tajawal"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Tajawal"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Tajawal"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

A single-column **Fluid Grid** tailored for mobile-first (`390px`) portrait viewports, centered cleanly with generous vertical rhythm and comfortable 20px horizontal page padding.

- **Vertical Flow:** Header → 4:3 Camera Preview → Recognized Word & Confidence Card → Emotion Chip → Recognized Words History Card.
- **Touch Targets:** Interactive buttons and clear actions maintain at least `44px–48px` height for effortless one-handed use at service desks or on the go.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  page-margin: 20px
```

## Elevation & Depth

Hierarchy is expressed through **soft, diffused ambient shadows** tinted subtly with deep navy (`rgba(30, 33, 80, 0.06)`) and soft blush-pink (`rgba(184, 50, 114, 0.05)`) rather than harsh borders. Cards sit cleanly on `#FFFFFF` above the `#FFF8FB` blush-white background. Avoid heavy dark shadows and avoid backdrop-blur glassmorphism so text stays razor-sharp.

## Shapes

Generous, welcoming curvature throughout: primary cards use `24px` (`rounded-xl`) corners, nested media frames step down to `20px` (`rounded-lg`), and status pills, chips, and action buttons use full pill rounding (`rounded-full`).

```yaml
rounded:
  sm: 8px
  DEFAULT: 16px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are gentle and reassuring, matching the calm pace of sign language conversation. State changes on chips and buttons respond within `150ms`, while new recognized words fade in smoothly over `220ms` without layout shifts.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  word-reveal:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Warm, encouraging, and crystal clear in everyday Egyptian Arabic (e.g., "خلّي إيديك ووشك ظاهرين", "جاري التعرف…"), paired with concise English subtitles for bilingual accessibility.
- **Terminology:** Always use "إشارة" for the app name, "متصل" for live connection status, "الثقة" for recognition confidence, "المشاعر" for emotion state, and "الكلمات" for the recognized word stream.
- **Numbers:** Use `tabular-nums` for percentages (`92%`) so confidence updates never jitter.

## Brand Logo & Identity

The official **إشارة (Ishara)** logo pairs a continuous single-line **open five-finger calligraphic hand** mark with the Arabic wordmark **"إشارة"** (`Aref Ruqaa`) and subtitle **"لغة الإشارة المصرية"** (`Tajawal`):

- **Primary Gradient:** `#2F5BD3` (Primary Blue) to `#B83272` (Deep Pink) on `#FFF8FB` blush-white surfaces.
- **Horizontal Lockup:** Hand symbol alongside `"إشارة"` and `"لغة الإشارة المصرية"`, used in the app header across all recognition and state screens.
- **Square App Icon:** Standalone calligraphic hand symbol, engineered to remain crisp and recognizable down to `48px`.
- **Monochrome & Reversed Variants:** Deep Navy (`#1E2150`) for single-color light usage, and pure white (`#FFFFFF`) over the `#2F5BD3` → `#B83272` gradient.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
