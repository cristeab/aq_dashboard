---
name: Air Quality Dashboard
description: A compact live indoor-air instrument panel with calm light and dark modes
colors:
  page-light: "#f4f4f4"
  page-light-end: "#e2e2ea"
  surface-light: "#ffffff"
  text-light: "#000000"
  muted-light: "#595e63"
  border-light: "#e2e2e8"
  focus-light: "#0b57d0"
  accent-light: "#0b6fa4"
  page-dark: "#121212"
  page-dark-end: "#1c1c22"
  surface-dark: "rgba(30, 30, 30, 0.65)"
  text-dark: "#ffffff"
  muted-dark: "#a8adb2"
  border-dark: "rgba(255, 255, 255, 0.08)"
  focus-dark: "#8ab4f8"
  accent-dark: "#7cc7ee"
  weather-page: "#eaf3f7"
  weather-surface: "#f8fcfd"
  weather-text: "#18374a"
  weather-muted: "#526b7c"
  weather-border: "#b8cbd4"
  weather-accent: "#278ead"
  weather-focus: "#0b6f59"
  weather-dark-page: "#102b46"
  weather-dark-surface: "#183750"
  weather-dark-text: "#eff5f8"
  weather-dark-muted: "#b7c8d4"
  weather-dark-border: "#365168"
  weather-dark-accent: "#43a7c6"
  warning: "#8a6d00"
  alarm: "#c42b1c"
typography:
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  title:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: "1.8rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    letterSpacing: "0.05em"
  measurement:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: "1.15rem"
    fontWeight: 700
    lineHeight: 1.2
  supporting:
    fontSize: "0.9rem"
  compact:
    fontSize: "0.85rem"
  micro:
    fontSize: "0.8rem"
rounded:
  micro: "3px"
  xs: "4px"
  sm: "6px"
  control: "8px"
  md: "12px"
  lg: "16px"
  pill: "999px"
  circle: "50%"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "24px"
  control: "6px"
  compact: "10px"
  page: "16px"
components:
  icon-button:
    backgroundColor: "transparent"
    textColor: "{colors.text-light}"
    rounded: "{rounded.circle}"
    padding: "8px"
  icon-button-hover:
    backgroundColor: "rgba(128, 128, 128, 0.15)"
    textColor: "{colors.text-light}"
    rounded: "{rounded.circle}"
  dust-tile:
    backgroundColor: "{colors.surface-light}"
    textColor: "{colors.text-light}"
    rounded: "{rounded.md}"
    padding: "12px 8px"
  settings-button:
    backgroundColor: "{colors.surface-light}"
    textColor: "{colors.text-light}"
    rounded: "{rounded.control}"
    padding: "7px 14px"
---

# Design System: Air Quality Dashboard

## Overview

**Creative North Star: "The Indoor Weather Brief"**

The interface is a quietly precise instrument panel: current conditions remain primary, detailed measurements stay close by, and controls recede unless needed. Calm neutral surfaces, direct values, gauge shapes, and status symbols make it easy to scan without decorative dashboard scaffolding.

The default Overview keeps the familiar dashboard composition; Weather Brief uses cool blue surfaces and compact reading groups. Horizontal separators are omitted in Weather Brief. The login UI is outside this design scope.

**Key Characteristics:**
- Live readings are denser than a marketing interface but still scan at a glance.
- Measurements use direct labels and tabular values rather than explanatory prose.
- Light and dark themes share hierarchy while changing surface and contrast values.
- Status is communicated with both color and shape.

## Colors

The Overview uses a neutral palette with restrained blue accents and pollutant-specific labels. Weather Brief uses a cool blue atmosphere with green focus state and amber-aligned warnings.

### Neutral
- **Light page** (`#f4f4f4` to `#e2e2ea`): soft diagonal page background.
- **Light surface** (`#ffffff`): cards, tiles, menus, and dialog surfaces.
- **Light text** (`#000000`): primary values and controls.
- **Light muted text** (`#595e63`): timestamps, labels, units, and footers.
- **Dark page** (`#121212` to `#1c1c22`): low-light background.
- **Dark surface** (`rgba(30, 30, 30, 0.65)`): translucent cards and overlays.
- **Dark text** (`#ffffff`) and **dark muted text** (`#a8adb2`): primary and secondary copy.

### Accent and Status
- **Reading blue** (`#0b6fa4` light / `#7cc7ee` dark): active accent and links.
- **Weather blue** (`#278ead` light / `#43a7c6` dark): the optional layout accent.
- **Focus blue** (`#0b57d0` light / `#8ab4f8` dark): keyboard focus and selected states.
- **Warning amber** (`#8a6d00` light / `#f2d04b` dark): sensor validation warnings.
- **Alarm red** (`#c42b1c` light / `#ff8a80` dark): alarms and critical notices.
- **Profile categories** and sensor-specific alarm tints remain data-driven semantic colors rather than global palette tokens.

**The Status Is Shape Rule.** Status never relies on hue alone: category badges use circle, minus, triangle, or octagonal silhouettes with matching glyphs.

## Typography

**Body Font:** System sans-serif stack (`-apple-system`, `BlinkMacSystemFont`, `Segoe UI`, `Roboto`, `Helvetica`, `Arial`)

**Character:** Functional, compact, and platform-native. Type is used for fast measurement scanning, not decorative editorial hierarchy.

### Hierarchy
- **Title** (`700`, `1.8rem`, `1.2`, `-0.02em`): dashboard heading.
- **Measurement** (`700`, `1.15rem`): dust and row values.
- **AQI value** (`700`, `2.8em` within the gauge): dominant live result.
- **Body** (`400`, `16px`, `1.5`): settings and notification copy.
- **Label** (`600`, `0.75rem`, `0.05em`, uppercase): dust titles and instrument annotations.
- **Supporting** (`0.9rem`), **compact** (`0.85rem`), and **micro** (`0.8rem`): hints, controls, and dense supporting copy.

**The Readable Value Rule.** Keep full units and precise values visible. Use glyphic abbreviations only where the instrument key already establishes them.

## Layout

The dashboard is centered in a maximum 1000px canvas with 24px vertical and 16px horizontal page padding. The Original main display uses a `1fr 240px 1fr` grid, placing pollutant readings, the AQI gauge, and environmental readings around the center.

The notification and settings controls align to the main sensor display in Weather Brief and Reading Board, and to the visible dust-matrix edges in Overview, falling back to the main display when dust tiles are hidden.

At 768px and below, Overview stacks the AQI arc and Thom DI bar above side-by-side pollutant and room-condition reading columns, followed by the dust readings. Those columns match the desktop's compact, unboxed, unheaded inline rows while retaining screen-reader headings. Below 320px, the reading columns stack for legibility. Dust tiles become a two-column grid at 480px and below. On desktop, Weather Brief narrows to 600px, uses 144px sensor columns beside the 240px gauge, omits horizontal separators, and caps the comfort display at 420px. On mobile, it orders the AQI gauge, comfort bar, two columns of pollutant and room-condition tiles, then dust readings, preserving the existing chip styling.

## Elevation & Depth

The system is flat for readings and dense instrument tracks. Soft shadows lift cards and transient panels; the highest elevation belongs to dialogs and notification surfaces. Translucency is reserved for cards and overlays in mobile and dark-theme compositions.

### Shadow Vocabulary
- **Mobile reading chip** (`0 4px 10px rgba(0, 0, 0, 0.05)`): lightly raised compact sensor group.
- **Dust tile** (`0 4px 12px rgba(0, 0, 0, 0.03)`): subtle card depth at rest.
- **Panel** (`0 8px 32px rgba(0, 0, 0, 0.15)`): notifications and menus.
- **Dialog** (`0 16px 48px rgba(0, 0, 0, 0.30)`): settings and protected overlays.

**The Flat-By-Default Rule.** Reading tracks, weather-layout dust tiles, and ruled sensor groups use borders instead of shadows.

## Shapes

Primary containers use 12px corners, with 16px corners reserved for large dialogs and mobile panels. Instrument bars use 6px pill-like ends. Icon actions and category badges are circular or badge-shaped. Settings tabs use full pills, while inputs and standard controls use 8px corners.

## Components

### Icon Buttons
- **Shape:** 50% circle; settings, notification, theme, language, and logout actions use 8px internal padding.
- **Default:** transparent background with the theme text color.
- **Hover:** neutral translucent wash (`rgba(128, 128, 128, 0.15)`); settings rotates 30 degrees.
- **Focus:** 3px visible focus ring with 2px offset.

### Dust Tiles
- **Shape:** 12px corners in the Original layout; 4px corners and no shadow in the Weather Brief.
- **Content:** uppercase 0.75rem title, then precise 1.15rem values.
- **Section headings:** concentration and particle-count labels share a mixed-case style beneath the uppercase sensor-group heading.
- **State:** hover translates upward 5px and scales 1.03 in the Original layout.
- **Accessibility:** each value includes a visually hidden, localized Sensor 1 or Sensor 2 label; visible tiles remain unchanged.

### Gauges
- **AQI:** 240px canvas with an open arc, category bands, tick labels, and the dominant value centered below the title.
- **Overview:** when available, the dial includes a compact, localized main-pollutant caption; the other layouts retain their existing gauge content.
- **Comfort:** 420px maximum in Weather Brief; segmented bar, 12px track, marker line, and visible boundary ticks.
- **Behavior:** gauge colors follow the selected profile and palette rather than fixed category meaning.

### Settings Dialog
- **Shape:** aligned to the dashboard display width, 16px corners, viewport-bounded height, fixed tab and footer areas, and independently scrollable body.
- **Tabs:** wrapped pill tabs with a 999px radius and an accent-filled selected state.
- **Controls:** 8px corners, muted borders, and compact 0.88rem action buttons.
- **Mobile:** fills the viewport with 12px inset and full-height scrolling; interactive controls have a minimum 44px hit area.

### Notifications
- **Shape:** 12px corners on desktop and 16px corners full-screen on phones.
- **Rows:** ruled by 1px borders, 0.9rem copy, timestamp in muted text.
- **Maintenance:** restrained tinted red background and a 3px alarm accent.
- **Unread arrival:** one brief expanding outline on the alert dot; it does not replay during refreshes and is omitted for reduced-motion preferences.

## Do's and Don'ts

### Do:
- **Do** preserve the full value, unit, category, and sensor-health meaning together.
- **Do** use both shape and color for category and alarm state.
- **Do** keep the 240px AQI gauge and compact side readings visually balanced.
- **Do** retain tabular numeric alignment when rows are compared.
- **Do** support light, dark, original, and Weather Brief combinations.

### Don't:
- **Don't** replace the AQI arc or Thom Discomfort Index bar with generic progress rings.
- **Don't** add a decorative card for every reading.
- **Don't** add one-sided accent bars to panels.
- **Don't** use shadows as grouping in the compact Weather Brief.
- **Don't** move the login UI into the dashboard redesign.
