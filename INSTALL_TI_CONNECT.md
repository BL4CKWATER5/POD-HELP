# Installing & Building POD HELP with TI Connect CE

## 1. Prerequisites
- **TI-84 Plus CE** (OS 5.x or later recommended)
- **TI Connect CE** (free desktop software from Texas Instruments)
- USB cable (Mini-B)

## 2. Importing from `src/PODHELP.tibasic`
1. Open **TI Connect CE** and switch to the **Program Editor** tab.
2. Click **New Program**, name it `PODHELP` (TI-84 program names are max 8 characters with no spaces), and paste the full contents of `src/PODHELP.tibasic`.
3. **Token Check:** Verify that commands (`AxesOff`, `FnOff`, `PlotsOff`, `GridOff`, `BackgroundOff`, `ClrDraw`, `Circle(`, `Line(`, `TextColor(`, `Text(`, `getKey`, `Repeat`, `Pause`, `Menu(`, `AxesOn`, `FnOn`, `ZStandard`) are highlighted as TI-BASIC tokens rather than plain black letters.
   - *Note:* The source uses `0-` instead of unary `-` and `:` chaining (`FnOff :PlotsOff :GridOff`, `Pause :ClrHome`, etc.) specifically so TI Connect CE tokenizes cleanly on paste.
   - If any single command ever fails to highlight on your version of TI Connect CE, delete it and double-click it from the left-side **Catalog** sidebar.
4. Click **Send to Calculators** (with your TI-84 Plus CE connected) OR click **Save** to export `bin/PODHELP.8xp`.

## 3. Running on the Calculator
1. Press `PRGM`.
2. Highlight `PODHELP` and press `ENTER`.
3. Press `ENTER` again on the home screen (`prgmPODHELP`) to launch.

## 4. Capturing Screenshots for GitHub (`assets/screenshots/`)
1. Run `PODHELP` on your calculator.
2. In **TI Connect CE**, open the **Screen Capture** tab (camera icon on the left sidebar).
3. Click the camera button to capture the title screen, menu, summary, capacity bar, sensitivity table, and field guide pages, and save them into `assets/screenshots/`.
