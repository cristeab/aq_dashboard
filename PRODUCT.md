# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Household members monitoring indoor air in an apartment. The primary user is non-technical and wants to understand the situation at a glance.

## Product Purpose

Show real-time air-quality and environmental measurements from multiple sensors so a household member can quickly understand the indoor air situation.

## Positioning

No distinct market positioning has been confirmed. Do not invent comparative or health claims.

## Operating Context

The dashboard is primarily viewed in a desktop browser for quick checks of indoor air in an apartment, and must remain usable in mobile browsers.

## Capabilities and Constraints

- Displays live readings from multiple sensors, including an air-quality index, pollutants, environmental measurements, comfort, and particulate measurements.
- Preserve the AQI arc gauge and the Thom Discomfort Index bar gauge.
- Prefer graphical representations when they make readings easier to understand; retain clear measurement values where precision matters.
- Keep the dashboard compact, minimal, and understandable to a non-technical household user.
- The login UI is outside the dashboard redesign scope.

## Evidence on Hand

- `README.md` documents the sensors, displayed measurements, and dashboard update behavior.
- `screenshots/aq_dashboard.png` shows the current dashboard.
- `static/index.html` and `static/styles.css` contain the current dashboard implementation.

## Product Principles

- Make overall air quality clear before asking users to interpret individual measurements.
- Use visual encodings to explain status, with labels and values available for clarity.
- Keep detailed readings accessible without overwhelming a quick check.
