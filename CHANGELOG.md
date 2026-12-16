# Changelog

## Unreleased

- Settings → About: links to the GitHub page and to "Report an issue",
  the license, and the non-affiliation note on its own line.
- Settings → About: the links open in the browser again (they did nothing,
  because eframe is built without its `links` feature).

## 0.1.1 — 2026-10-21

- `wnvctl power`: prints only the GPU power draw, for overlays such as
  MangoHud/GOverlay (`exec=wnvctl power`). Works on cards where the overlay's
  own reading shows 0 W (driver samples fallback).
- Reset leaves fans driven by other tools (CoolerControl…) alone.

## 0.1.0 — 2026-10-21

First release.

- Monitoring (temperature, clocks, power, fans, load, VRAM, P-state, limiters) with charts;
  power draw from driver samples where the instant reading is unsupported.
- Power limit, core/memory offsets, clock limit (undervolt), target temperature.
- Fan control: automatic, fixed, curve editor with hysteresis and slow-down delay.
- Profiles in TOML, apply at boot, tray menu, CLI.
- Root service with group-based access (no password prompts), watchdog re-apply,
  fans back to automatic on stop.
- English and Italian.
