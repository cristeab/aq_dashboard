# Dashboard Design

The dashboard is an Operate surface for household members checking live indoor-air readings. The login UI is outside this design scope.

## Presentation modes

- **Original view** is the default and preserves the pre-redesign AQD layout and colors.
- **Indoor Weather Brief** uses cool blue tones, compact ruled reading groups, and content-sized desktop columns that avoid unused tile and row width.

Both modes reuse the same readings, gauges, controls, and sensor settings. The selected mode is stored per browser under `dashboardLayout`; it defaults to `original` and can be changed in Settings → Display. Restoring defaults also clears this browser-specific choice.

## Responsive behavior

At desktop widths, the Weather Brief stays within a 600px dashboard. Dust tiles size to their labels and readings; equal 144px sensor columns keep the AQI gauge centered and use matching reading tracks, with values left-aligned and status icons at the right edge. The Thom DI bar is capped at 420px, where scale labels remain legible without suppressing nearby boundaries such as 15. Both modes keep mobile content within the viewport.

## Shared visual behavior

The dashboard supports light and dark themes. Georgia is used for display headings; a sans-serif face is used for labels and controls, with tabular measurement values where alignment helps comparison. Gauge colors and sensor-health flags remain consistent with the existing palette and status meanings.
