---
version: 1
slug: "static-index-html"
primary_target: "static/index.html"
related_targets: []
---

## Direction contract

THESIS: Keep Original view as the default and add an optional Reading Board that gives the live AQI, Thom Discomfort Index, pollutant readings, and room conditions a compact desktop composition.

OWN-WORLD: Preserve the Original view's light and dark palettes, system typography, pollutant colors, status shapes, AQI arc, Thom bar, and familiar settings controls. Reading Board changes composition only.

STORY: A household member checks AQI and the Thom comfort reading first, scans pollutants and room conditions side by side, then compares both dust sensors. In Reading Board, show Sensor 1 and Sensor 2 once beside the concentration heading, with the concentration unit there rather than repeated per value. Settings > Display offers Original view, Indoor Weather Brief, and Reading Board; switching layouts keeps the same live readings and sensor settings. Keep notification, language, theme, unit, health, dust-visibility, and account behavior intact. The login screen remains unchanged. Signature interaction: choosing Reading Board in Display applies it immediately and remembers it in this browser. Motion grammar: readings refresh in place; only the existing comfort marker moves, with no page transition.

FIRST VIEWPORT: At desktop widths above 768px, center the Reading Board in a maximum-630px three-column layout, with 16px gaps and no spacer track. Keep the 240px AQI arc and horizontal Thom comfort bar beneath it on the same center axis, while preserving the current side-column widths. Center the full dust-sensor group below in content-fitting tiles, with Sensor 1 and Sensor 2 labels alongside the concentration heading, `µg/m³` shown in its correct case once, and both sensor values centered within each tile. Settings overlays the dashboard graph region and stays within the viewport. At 768px and below, stack AQI, comfort, pollutant readings, room conditions, and dust without horizontal scrolling. Preserve current light and dark theme behavior.

FORM: Reading Board, ranked first among seven grounded layout structures and selected from the dealt set; seed:3b42191ea98723e2.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
