---
version: 1
slug: "static-index-html"
primary_target: "static/index.html"
related_targets: []
---

## Direction contract

THESIS: Preserve the familiar original AQD as the default. Offer one optional Indoor Weather Brief that makes the same readings more compact without hiding sensor detail.

OWN-WORLD: Keep the original view's established palette and composition unchanged. The optional weather view uses a cool blue palette with readable contrast in both themes, fine rules, and restrained grouped measurements.

STORY: Preserve the original AQI, pollutant, room-condition, Thom Discomfort Index, and dust sensor presentation as the default. In Settings > Display, offer only Original view and Indoor Weather Brief. Keep units, category badges, sensor-health flags, notifications, language, theme, and dust visibility intact. Refresh readings in place without changing sensor data or account settings.

FIRST VIEWPORT: Original view must match the pre-redesign dashboard. The Weather Brief uses a content-sized desktop layout capped at 600px: dust tiles fit their labels and readings, the AQI gauge stays centered between balanced 144px sensor columns with aligned values, and the Thom DI scale is capped at 420px while keeping its value and all tick labels visible. Use cool blue light and dark palettes with sufficient foreground and muted-text contrast. At 768px and below, retain the mobile stacking and keep all readings accessible without horizontal scrolling.

FORM: Two browser-persistent presentation choices: Original view (default) and Indoor Weather Brief. Both reuse the same data and controls; existing sensor settings are unaffected.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
