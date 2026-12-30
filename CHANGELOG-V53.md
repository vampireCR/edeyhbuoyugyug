# Apple Book v53 — Cursor Snowfall & Desktop Physics

- Added a pointer-driven snow wake across the full background: fast cursor movement emits fine powder with inertia and a short fade, while nearby falling flakes bend and swirl toward the cursor path.
- Snow wake particles can settle on the same snow ridge and contribute to accumulation.
- Preserved the deliberate drag-to-scoop interaction and the non-pressed mouse brush on the ridge.
- Reworked horizontal snowball wall response using CSS-pixel platform bounds and reflected overshoot, so high-speed throws bounce instead of tunneling through the edges on narrow and wide layouts.
- Added responsive physics checks for 360, 390, 768, 1440 and 1920 CSS-pixel platform widths.
- Bumped the HTML asset query and Service Worker cache to v53.

- Added timed background accumulation so a thin, natural snow layer keeps forming on the active section even during idle viewing.
