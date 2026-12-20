# simeons.net

[simeons.net](https://simeons.net/) created with [`agy`](https://antigravity.google/product/antigravity-cli/).

## Overview

This site displays a living, ocean-inspired artwork that changes every day. Colors and currents shift gently with the time of day, and the water reacts as you explore it.

### Interacting with the Ocean

- **Move your cursor** across or near the frame to part the currents.
- **Click or tap** anywhere on the water to send a wave ripple.
- **Color (`C`)**: Cycle through six ocean color palettes (`Pelagic`, `Trench`, `Kelp`, `Atoll`, `Chart`, and `Storm`).
- **Dark / Light (`T`)**: Switch the page background between light and dark themes.
- **Pause / Play (`P`)**: Freeze or resume the ocean's movement at any time.
- **Keyboard focus**: Press `Tab` to select the artwork, steer currents with the `Arrow` keys, send a ripple with `Space` or `Enter`, and reset with `Escape`.

## Technical Implementation

This static site runs as two self-contained HTML files (`index.html` and `404.html`) with zero external dependencies. Each day, a UTC date seed generates a fresh bathymetric ocean print and syncs both pages to the same coastal color edition.

- **Daily generative engine:** A seeded PRNG (`mulberry32`) picks one of six screenprint editions and configures five domain-warped wave modes plus two shoal anchors.
- **Unified visual system:** One scalar heightfield drives three flat-ink Canvas layers: closed Marching Squares iso-bands, crisp bathymetric contour lines, and tangent-aligned rounded tide capsules.
- **Time and space motion:** Wall-clock UTC seconds and minute/hour cycles shift the currents and tones continuously. Pointer proximity, taps, and clicks depress and ripple the heightfield directly.
- **Performance:** Reusable TypedArrays, bilinear gradient lookup, six-bucket stroke batching, and tab-visibility pausing eliminate per-frame allocations and cut draw overhead.
- **Accessibility and standards:** The page includes `main` landmarks, `44px` touch targets, `aria-live` status announcements, and honors `prefers-reduced-motion`, `prefers-color-scheme`, and `forced-colors`.
- **Cohesive 404 page:** `404.html` shares the design tokens, daily edition palette, and rotated SVG bathymetric contours.
