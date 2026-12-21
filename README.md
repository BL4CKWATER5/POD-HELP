# POD HELP (v1.0) — Point of Dispensing Throughput Calculator

**POD HELP** is a self-contained, offline **TI-BASIC** planning and field-operations tool for the **TI-84 Plus CE** (`PODHELP`). Built for public health emergency preparedness (PHEP), mass vaccination clinics, drive-thru PODs, and Strategic National Stockpile (SNS) dispensing operations.

Created by **BL4CKWATER5**.

---

## Key Features

- **Fast Color Intro Screen:** Centered black biohazard emblem on a crisp white screen (~0.8s draw time) with `[ANY KEY]` launch.
- **Interactive Input Wizard (`RUN / CALC`):** Validates inputs and supports `-1` at any prompt to step backward without losing your saved parameters.
- **Two-Screen Throughput & Gap Analysis:** Displays per-station rate, max vs. realistic sustained hourly throughput, shift capacity, clearance hours, surplus/shortfall, minimum stations needed, and a 20-segment capacity status bar.
- **Station Sensitivity Table (`SENSITIVITY +-2`):** Compares `S-2` through `S+2` active stations side-by-side (`OPS/HR`, shift `CAP`, and hours to clear).
- **4 Ready-to-Run Presets (`PRESETS`):** Small, Medium, Drive-Thru, and Mass Vaccination scenarios.
- **Built-In 10-Page Field Guide (`FIELD GUIDE`):** `[ANY KEY]` walkthrough covering input definitions, throughput formulas, layout/flow, lane splitting, HOH/ADA, bottleneck detection, queue checks, sustained `OPS%`, staffing/resupply, and drive-thru safety.
- **Zero Memory Conflicts:** Uses no Lists (`L1–L6`) or Matrices—only numeric variables (`S, T, H, P, U, R, Q, W, M, C, D, X, N, F, I, J, A`).
- **Clean Exit (`QUIT`):** Restores standard graph settings (`AxesOn`, `FnOn`, `GridOff`, `BackgroundOff`, `ZStandard`) before closing.

---

## Quick Start

### Option A: Send the `.8xp` File (Fastest)
1. Download `bin/PODHELP.8xp` (or from the [Releases](../../releases) page).
2. Connect your **TI-84 Plus CE** via USB and open **TI Connect CE**.
3. Drag `PODHELP.8xp` onto your calculator in the **Calculator Explorer** tab.
4. On the calculator, press `PRGM` → select `PODHELP` → press `ENTER`.

### Option B: Paste from Source (`src/PODHELP.tibasic`)
See [`docs/INSTALL_TI_CONNECT.md`](docs/INSTALL_TI_CONNECT.md) for step-by-step instructions on pasting the plain-text source into TI Connect CE and exporting `PODHELP.8xp`.

---

## Menu & Controls

| Menu Item | Action |
|---|---|
| `RUN / CALC` | Enter custom `S`, `T`, `H`, `P`, `U` values (`-1` steps back) and view results |
| `SENSITIVITY +-2` | Compare `S-2`, `S-1`, `S (*)`, `S+1`, `S+2` stations side-by-side |
| `PRESETS` | Load Small (`4S`), Med (`8S`), Drive-Thru (`6S`), or Mass Vax (`12S`) |
| `FIELD GUIDE` | Read the 10-page guide (`[ANY KEY]` advances `1/10` → `10/10` → Menu) |
| `HELP / RESET` | View variable legend and optionally reset defaults (`6, 1.5, 8, 2500, 85`) |
| `QUIT` | Restore graph screen settings and exit cleanly |

---

## Inputs Reference

| Var | Prompt | Range | Meaning |
|---|---|---|---|
| `S` | `STATIONS(1-99):` | `1–99` | Simultaneous active dispensing/screening/vax lanes |
| `T` | `MIN/UNIT (>0):` | `> 0` | Minutes per person (or per car). Use the **slowest bottleneck step** |
| `H` | `OP HOURS (>0):` | `> 0` | Operational shift duration in hours |
| `P` | `TARGET(0=NA):` | `>= 0` | Target population/units to serve (`0` = raw capacity mode) |
| `U` | `OPS % (10-100):` | `10–100` | Sustained efficiency (`85%` normal, `75%` fatigued/cold, `100%` theoretical max) |

---

## Worked Example (`MED 8S 1.5M 10H` Preset)

- **Inputs:** `S = 8`, `T = 1.5`, `H = 10`, `P = 2500`, `U = 85`
- **Results:**
  - `RATE/STN/HR`: `40` people/hr (`60 / 1.5`)
  - `TOT MAX /HR`: `320` people/hr (`8 * 40`)
  - `TOT OPS /HR`: `272` people/hr (`320 * 0.85`)
  - `MAX CAP`: `3200` | `OPS CAP`: `2720`
  - `HRS TO CLR`: `9.2` hrs
  - `SURPLUS`: `220` | `NEED STN`: `8`
  - **Status:** `ON TARGET  SURPLUS` (`100%`)

---

## Documentation

- [`docs/MATH_AND_FORMULAS.md`](docs/MATH_AND_FORMULAS.md) — Exact equations, rounding logic, and edge cases
- [`docs/FIELD_GUIDE.md`](docs/FIELD_GUIDE.md) — Printable companion to the 10-page in-app POD Field Guide
- [`docs/INSTALL_TI_CONNECT.md`](docs/INSTALL_TI_CONNECT.md) — TI Connect CE paste/tokenization & screenshot guide

---

## Disclaimer

This tool is a planning and estimation aid for emergency preparedness and POD exercises. Always validate throughput assumptions against live site flow, cold-chain rules, clinical protocols, and local public health guidance.

## License

Released under the [MIT License](LICENSE).
