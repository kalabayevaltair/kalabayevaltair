### Hi, I'm Kalabayev Altair or/или Калабаев Альтаир (`@kalabayevaltair`)

FPV pilot and tinkerer from Kazakhstan focused on native C tooling for **DJI Goggles 3** (`tinkerglass`), embedded RF tools, and **Arch Linux**.

**[Personal site → kalabayevaltair.github.io](https://kalabayevaltair.github.io/)** · **[WebUSB Mod Installer → kalabayevaltair.github.io/tinkerglass-mods](https://kalabayevaltair.github.io/tinkerglass-mods/)**

#### Open-source contributions
- **[tinkerglass-org/tinkerglass-mod-analog](https://github.com/tinkerglass-org/tinkerglass-mod-analog)** — added the **Live spectrum** mode directly inside `Search` ([PR #20](https://github.com/tinkerglass-org/tinkerglass-mod-analog/pull/20), released in `v0.6.0` stable): frequency-sorted repeat sweep, zero eMMC writes via abstract `AF_UNIX` socket, `GAIN_STRONG` frame filtering with video-hit detection, and EMA + `±20 MHz` + `3 dB` hysteresis for cleanest-channel selection.
- **[tinkerglass-org/tinkerglass](https://github.com/tinkerglass-org/tinkerglass)** — exclusive `TG_HUB_TOPIC_USB_HOST` USB-C OTG lease provider in `core.hub` ([PR #204](https://github.com/tinkerglass-org/tinkerglass/pull/204), open).
- **[tinkerglass-org/tinkerglass-mods](https://github.com/tinkerglass-org/tinkerglass-mods)** — zero-UI `repository_dispatch` `mod-watch` & `/ready` author gate with ELF64/SDK checks ([PR #36](https://github.com/tinkerglass-org/tinkerglass-mods/pull/36), open).

#### Projects
- **[tinkerglass-mod-flightdeck](https://github.com/kalabayevaltair/tinkerglass-mod-flightdeck)** — all-in-one field mod for DJI Goggles 3: top `gfx0` Health Bar, 1-click Pre-Flight Checklist, DVR Quick Tag sidecar, and `REC → IDLE` Post-Flight Stats Card (`gfx0.zones` coexistence, `0 libm.so`, `v0.2.0`, CI + Sigstore provenance).
- **[tinkerglass-mod-analog (Field Toolkit fork)](https://github.com/kalabayevaltair/tinkerglass-mod-analog)** — Analog FPV fork adding a 5.8 GHz spectrum analyzer, Auto-Find VTX, Drone Finder (direction arrows, `Set 1m` calibration & VTX power presets, buzzer alerts), Pack Counter, RSSI distance estimate, RSSI Low Alert, and HUD history (`v0.5.0`, CI + Sigstore provenance).
- **[tinkerglass-mod-bfconfig](https://github.com/kalabayevaltair/tinkerglass-mod-bfconfig)** — native `MSP v1` Betaflight configurator mod for DJI Goggles 3 over USB-C (`tg_ui`, no browser): 6 tabs (Status with live auto-refresh, VTX, Rates, PID, Battery, Actions) and a fail-closed `ARMED` write-lock (`v0.2.1`, CI + Sigstore provenance).
- **[tinkerglass-mod-snow](https://github.com/kalabayevaltair/tinkerglass-mod-snow)** — 30 fps Snow / Xmas / Rain / Confetti direct-scanout overlay with 100 Hz `core.hub` IMU head-tracking, `gfx0.zones` avoidance, 0 Embedded Wizard redraws, and 0 eMMC flash writes (`v2.0.1`, CI + Sigstore provenance).
- **[tinkerglass-mod-lookup](https://github.com/kalabayevaltair/tinkerglass-mod-lookup)** — ultra-lightweight posture reminder overlay with top-edge amber glow and center-point pitch/roll reticle via 100 Hz `core.hub` IMU (~+0.12% UI thread CPU, `gfx0.zones` coexistence, `v1.0.1`, CI + Sigstore provenance).
- **[tinkerglass-mods](https://github.com/kalabayevaltair/tinkerglass-mods)** — static catalog and safe WebUSB overlay installer (RAM try & persistent `/vendor` preserving existing mods): [kalabayevaltair.github.io/tinkerglass-mods](https://kalabayevaltair.github.io/tinkerglass-mods/).

#### Stack & setup
- **Languages & tools:** C (Android NDK / `aarch64`), TypeScript, Bash, ASan/UBSan
- **Hardware:** DJI Goggles 3 (`01.00.1600`), Betaflight / ExpressLRS FPV quads
- **OS:** Arch Linux (CachyOS)

#### How I build
- **Field-first, zero-bloat:** If a tool needs a laptop or a browser at the flying spot, it's already too heavy. Everything should run natively on the goggles and work offline.
- **Hardware-respectful C:** Embedded flash isn't free — avoid eMMC wear with in-memory/abstract-socket IPC, test in RAM before persisting, and fail closed when safety matters (like locking out config writes while `ARMED`).
- **Deterministic verification:** Sanitizer-backed host tests (`ASan`/`UBSan`), clean upstream PRs, and signed CI releases with Sigstore provenance.
