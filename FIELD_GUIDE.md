# POD HELP Field Operations Companion Guide

This document mirrors and expands on the **10-page in-app Field Guide** inside **POD HELP** (`FIELD GUIDE` from the Main Menu).

---

## 1/10 — Input Variables
- **S (Stations/Lanes):** Count only simultaneously active dispensing, screening, or vaccination lanes—not total site staff (runners, greeters, security, and supervisors do not count as stations).
- **T (Minutes per Unit):** Average cycle time for one station to finish one person (walk-in) or one vehicle (drive-thru). Always match the unit of `P` and use the **slowest bottleneck step**.
- **H (Operating Hours):** Active operational window for the shift.
- **P (Target Goal):** Total people or vehicles to process during `H`. Enter `0` to compute raw capacity without a goal.
- **U (OPS %):** Real-world sustained efficiency percentage (`85%` standard, `75%` under heavy PPE, extreme weather, or fatigue).

## 2/10 — Key Equations
- `1 STN/HR = 60 / T`
- `MAX/HR = S * (60 / T)`
- `OPS/HR = MAX/HR * (U / 100)`
- `OPS CAP = OPS/HR * H`
- `HRS CLR = P / OPS/HR`
- `NEED S = P / ((60 / T) * U% * H)` (rounded up)

## 3/10 — Flow & Layout
- Maintain strict **one-way traffic**; never let incoming and exiting lines cross.
- Standard station sequence: **Greet → Triage → Screen/Forms → Dispense/Vaccinate → Exit/Education**.

## 4/10 — Lane Splits
- Separate **Express/Fast** visitors (simple single/HOH pickup, pre-screened) from **Assisted/Special Needs** visitors so complex cases do not stall the main throughput lanes.
- Screen for symptoms at the perimeter/greet point and divert symptomatic individuals immediately to **Medical Evaluation**.

## 5/10 — Head of Household (HOH) & Accessibility
- In oral medication PODs where one person picks up regimens for an entire household, **1 HOH pickup typically equals ~2.5–3 people** (set `T` and `P` to match whether you are counting HOHs or total individuals).
- Place high-contrast, color-coded signage at every decision point/turn.
- Ensure ADA-accessible routing and interpreter/language support at screening and dispensing.

## 6/10 — Bottleneck Management
- Total POD speed is governed strictly by the **slowest step** (e.g., if screening takes `2.5` min and dispensing takes `1.0` min, enter `T = 2.5`).
- Distribute clipboards/forms in the waiting queue so visitors finish paperwork *before* reaching the station table.

## 7/10 — Queue Checks & Field Reality Test
- If wait time exceeds **15 minutes**, open an additional bottleneck station or pull complex cases into a separate medical eval lane.
- **15-Minute Field Reality Check:** Count exits for 15 minutes and multiply by `4` to compare live actual `/hr` against your planned `OPS/HR`.

## 8/10 — Sustained Operational Efficiency (`OPS%`)
- No POD runs at 100% continuously due to staff breaks, glove/PPE changes, resupply runs, and shift handoffs.
- Use **`U = 85%`** for normal operations and **`U = 75%`** when fatigue, heavy PPE, or cold weather slows handoffs.

## 9/10 — Staffing & Resupply
- Keep primary dispensers/vaccinators anchored at their tables; use **runners/floaters** to deliver supplies and pick up paperwork.
- Trigger resupply when station stock reaches **25% remaining**—never wait until a station runs dry.
- Prophylax/vaccinate POD staff and their immediate families before opening gates to prevent mid-shift attrition.

## 10/10 — Drive-Thru & Site Safety
- Ensure ingress lanes absorb queue buildup so traffic **never spills back onto public roadways**.
- Maintain an open **pull-off bay** for stalled vehicles, tow access, and 15-minute post-vaccination observation parking.
- For tented or garage drive-thrus, enforce active ventilation and **CO (carbon monoxide) monitoring**.
- Enforce cold-chain tray rotation, station security at entry/exit/stock storage, and continuous shift logging (doses served, waste/spoilage, adverse reactions).
