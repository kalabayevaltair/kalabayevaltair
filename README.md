### Hi, I'm Altair (`@kalabayevaltair`)

FPV pilot and tinkerer from Kazakhstan focused on native C tooling for **DJI Goggles 3** (`tinkerglass`), embedded RF tools, and **Arch Linux**.

#### Open-source contributions
- **[tinkerglass-org/tinkerglass-mod-analog](https://github.com/tinkerglass-org/tinkerglass-mod-analog)** — added the **Live spectrum** mode directly inside `Search` ([PR #20](https://github.com/tinkerglass-org/tinkerglass-mod-analog/pull/20), released in `v0.6.0` stable): frequency-sorted repeat sweep, zero eMMC writes via abstract `AF_UNIX` socket, `GAIN_STRONG` frame filtering with video-hit detection, and EMA + `±20 MHz` + `3 dB` hysteresis for cleanest-channel selection.

#### Projects
- **[tinkerglass-mod-analog (Field Toolkit fork)](https://github.com/kalabayevaltair/tinkerglass-mod-analog)** — Analog FPV fork adding a 5.8 GHz spectrum analyzer, Auto-Find VTX, Drone Finder (direction arrows, `Set 1m` calibration & VTX power presets, buzzer alerts), Pack Counter, RSSI distance estimate, RSSI Low Alert, and HUD history (`v0.5.0`, CI + Sigstore provenance).
- **[tinkerglass-mod-bfconfig](https://github.com/kalabayevaltair/tinkerglass-mod-bfconfig)** — native `MSP v1` Betaflight configurator mod for DJI Goggles 3 over USB-C (`tg_ui`, no browser): Status, VTX, Rates, PID, Actions, and a fail-closed `ARMED` write-lock (`v0.1.0`, CI + Sigstore provenance).

#### Stack & setup
- **Languages & tools:** C (Android NDK / `aarch64`), TypeScript, Bash, ASan/UBSan
- **Hardware:** DJI Goggles 3 (`01.00.1600`), Betaflight / ExpressLRS FPV quads
- **OS:** Arch Linux (CachyOS)

#### How I build
- **Field-first, zero-bloat:** If a tool needs a laptop or a browser at the flying spot, it's already too heavy. Everything should run natively on the goggles and work offline.
- **Hardware-respectful C:** Embedded flash isn't free — avoid eMMC wear with in-memory/abstract-socket IPC, test in RAM before persisting, and fail closed when safety matters (like locking out config writes while `ARMED`).
- **Deterministic verification:** Sanitizer-backed host tests (`ASan`/`UBSan`), clean upstream PRs, and signed CI releases with Sigstore provenance.
