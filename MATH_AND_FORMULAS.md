# PODHELP Mathematical Specification & Logic

This document details every calculation and rounding behavior implemented in `src/PODCALC.tibasic`.

## 1. Input Validation & Normalization

| Variable | Validation Rule | Normalization | Back Behavior (`-1`) |
|---|---|---|---|
| `S` | `1 <= S <= 99` | `round(S, 0)` | Returns to Main Menu (`Lbl M`) |
| `T` | `T > 0` | Exact float | Returns to `S` (`Lbl 11`) |
| `H` | `H > 0` | Exact float | Returns to `T` (`Lbl 12`) |
| `P` | `P >= 0` | `round(P, 0)` | Returns to `H` (`Lbl 13`) |
| `U` | `10 <= U <= 100` | `round(U, 0)` | Returns to `P` (`Lbl 14`) |

---

## 2. Core Throughput Equations (`Lbl C`)

1. **Single-Station Theoretical Rate (`/hr`):**
   $$R = \frac{60}{T}$$

2. **Total Theoretical Max Throughput (`/hr`):**
   $$Q = S \times R$$

3. **Total Realistic Operational Throughput (`/hr`):**
   $$W = Q \times \frac{U}{100}$$

4. **Maximum Shift Capacity:**
   $$M = Q \times H$$

5. **Operational (Realistic) Shift Capacity:**
   $$C = W \times H$$

---

## 3. Target-Dependent Metrics (When `P > 0`)

1. **Hours Required to Clear Target `P`:**
   $$D = \frac{P}{W}$$

2. **Minimum Stations Needed (`N`, integer ceiling):**
   $$X = \text{round}\left(\frac{P}{R \times \frac{U}{100} \times H},\ 4\right)$$
   $$N = \text{int}(X) + (\text{fPart}(X) > 0)$$
   *Note:* Rounding to 4 decimal places before taking the ceiling prevents floating-point precision artifacts (e.g., `8.000000001` rounding up to `9`).

3. **Target Fill Percentage (`F`, capped at `100%`):**
   $$F = \min\left(100,\ \text{round}\left(\frac{100 \times C}{P},\ 0\right)\right)$$

4. **Surplus / Shortfall:**
   - If $C \ge P$: displays `SURPLUS: round(C - P, 0)`
   - If $C < P$: displays `SHORT: round(P - C, 0)`

5. **Status Thresholds (Screen 2):**
   - `C >= P` → `ON TARGET  SURPLUS`
   - `C < P` and `F >= 75` → `NEAR TARGET  SHORT`
   - `C < P` and `F < 75` → `UNDER CAP    SHORT`

---

## 4. Targetless Mode (When `P = 0`)

When `P = 0`, target gap metrics are skipped:
- `D = 0`, `N = 0`, `F = U`
- Screen 1 displays `TARGET POP: NONE` and `SET P>0 FOR GAP`.
- Screen 2 displays `NO TARGET - UTIL: U%`, a progress bar filled to `U%`, and `OPS/HR`.

---

## 5. Sensitivity Analysis (`Lbl 2`)

Evaluates station counts $I \in \{S-2,\ S-1,\ S,\ S+1,\ S+2\}$ for all $I \ge 1$:
$$W_I = I \times \frac{60}{T} \times \frac{U}{100}$$
- **OPS/HR:** `round(W_I, 0)`
- **CAP:** `round(W_I * H, 0)`
- **HR:** `round(P / W_I, 1)` (or `NA` if `P = 0`)
- Current station count $I = S$ is marked with `*`.

---

## 6. Built-In Presets (`Lbl 3`)

| Preset | `S` | `T` (min) | `H` (hrs) | `P` (units) | `U` (%) | `OPS/HR` | `OPS CAP` | Status |
|---|---|---|---|---|---|---|---|---|
| `SMALL 4S 2M 8H` | 4 | 2.0 | 8 | 1000 | 85 | 102.0 | 816 | `NEAR TARGET SHORT (184)` |
| `MED 8S 1.5M 10H` | 8 | 1.5 | 10 | 2500 | 85 | 272.0 | 2720 | `ON TARGET SURPLUS (220)` |
| `DRIVE-THRU 6S` | 6 | 3.0 | 8 | 800 | 80 | 96.0 | 768 | `NEAR TARGET SHORT (32)` |
| `MASS VAX 12S` | 12 | 2.5 | 12 | 3000 | 85 | 244.8 | 2938 | `NEAR TARGET SHORT (62)` |
