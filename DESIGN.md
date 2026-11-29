# Dashboard Design

The dashboard is an Operate surface for household members checking live indoor-air readings. The login UI is outside this design scope.

## Presentation modes

- **Apartment Air Bulletin** is the default. Warm paper, evergreen ink, and brass accents frame the AQI as the primary reading, with pollutants and room conditions alongside it.
- **Indoor Weather Brief** uses a cool blue palette and ruled reading groups to present indoor conditions as a compact weather report.
- **Live Readings Board** uses a slate palette, denser measurement rows, and aligned comparison areas for quick scanning.

All modes reuse the same readings, gauges, controls, and sensor settings. The selected mode is stored per browser under `dashboardLayout`; it defaults to `bulletin` and can be changed in Settings → Display. Restoring defaults also clears this browser-specific choice.

## Responsive behavior

At desktop widths, each mode uses its distinct composition while keeping sensor measurements visible. The Live Readings Board stacks at tablet widths to preserve comfort-index readability; all modes use a single-column composition on narrow mobile screens. No mode hides readings or requires horizontal page scrolling.

## Shared visual behavior

The dashboard supports light and dark themes. Georgia is used for display headings; a sans-serif face is used for labels and controls, with tabular measurement values where alignment helps comparison. Gauge colors and sensor-health flags remain consistent with the existing palette and status meanings.
