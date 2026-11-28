# Horizonter for Lightroom Classic

[**English**](README.md) · [Українська](README.uk.md)

<p>
  <a href="https://github.com/Zmiyov/Horizonter/releases/latest/download/Horizonter-macOS.pkg"><img alt="Download for macOS" src="https://img.shields.io/badge/Download%20for-macOS-000000?style=for-the-badge&logo=apple&logoColor=white"></a>
  &nbsp;
  <a href="https://github.com/Zmiyov/Horizonter/releases/latest/download/Horizonter-Windows-Setup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download%20for-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>
</p>

Free. Horizonter straightens tilted horizons in one click. Many cameras record
their electronic level reading in the RAW file — how far the camera was
tilted when you took the shot. The plug-in reads that value and rotates
the photo by the right amount (**Crop → Angle**).

- Works on hundreds of photos at once.
- Every change shows up in Develop history and can be undone with ⌘Z (Windows: Ctrl+Z).
- You can preview the angles first without changing anything.
- Available in English, Ukrainian and Russian.

Requires **Lightroom Classic** on macOS or Windows. The cloud-based
Lightroom doesn't support plug-ins.

The buttons above always download the newest version
(`Horizonter-<version>.pkg` for macOS,
`Horizonter-<version>-Setup.exe` for Windows). You can also pick a specific
version from the [Releases page](https://github.com/Zmiyov/Horizonter/releases).

## Installation

### macOS

1. Quit Lightroom Classic.
2. Open `Horizonter-<version>.pkg` and follow the installer. No
   administrator password is needed.
3. If macOS says it can't verify the developer, open
   **System Settings → Privacy & Security** and click **Open Anyway**.

### Windows

1. Quit Lightroom Classic.
2. Run `Horizonter-<version>-Setup.exe`. No administrator rights are needed.
3. If you see "Windows protected your PC", click
   **More info → Run anyway**.

Then start Lightroom Classic: the plug-in loads by itself. To check, open
**File → Plug-in Manager…** — Horizonter should be listed and enabled.

## Before first use: calibration

The plug-in needs to learn once which way to rotate photos. It takes a
couple of minutes:

1. Pick 2–3 photos with a noticeable tilt (1° or more) and straighten them
   by hand with the Crop tool, as you normally would.
2. Select those photos and choose
   **Library → Plug-in Extras → Calibrate from manually levelled photos**.
3. Done. The setting is saved and covers Canon, Nikon, Pentax, Ricoh,
   Panasonic and Olympus / OM System.

If you shoot **Fujifilm** or **Leica M10-R / M11 / SL3 / Q3**, calibrate again
separately with 1–2 photos from those cameras.

To make sure everything works, select a few photos and choose
**Show tilt angles (no changes)**: the plug-in shows the angles without
changing anything. Compare them with what you see in the photos.

## How to use

Select photos in Library and open **Library → Plug-in Extras**:

| Menu item | What it does |
|---|---|
| Show tilt angles (no changes) | Shows the tilt angles without changing anything |
| Level horizon from sensor | Straightens the horizon |
| Calibrate from manually levelled photos | Calibration (see above) |
| Open Horizonter window | Opens a window with the same buttons |

If Lightroom is set to Ukrainian or Russian, the menu items appear in that
language. **Level horizon** is also in **File → Plug-in Extras**, so you can
use it from Develop too.

**The Horizonter window** can stay open while you work in Library or
Develop. It shows how many photos are selected and remembers its position
on screen.

**Don't like the result?** Press ⌘Z (Ctrl+Z) or step back in Develop history.

## Supported cameras

The plug-in only works with cameras that record their tilt angle in the file.

| Brand | Models |
|---|---|
| **Nikon** | Z8, Z9, Z6, Z7, Z6 II, Z7 II, Z5, Z50, Z fc, Z30, Z f, Z6 III, Z50 II, Z5 II; DSLRs D4S, D5, D6, D500, D780, D810, D850, D7500 |
| **Canon** | EOS R5 Mark II, R6 Mark III, R8 Mark II, R50 V, R5 (firmware 1.5 and later) |
| **Pentax / Ricoh** | Pentax DSLRs with an electronic level from K-5 onwards (K-S2, K-70, KP, K-3 II, K-3 Mark III, K-1, K-1 Mark II…); Ricoh GR III, GR IIIx, GR IV, GR IV Monochrome (see note below) |
| **Panasonic** | Lumix cameras with an electronic level: S1, S1R, S1H, S1 II, S1R II, S5, S5 II, S5 IIX, S9, G9, G9 II, GH5, GH5 II, GH6, GH7, G95, G100, GX8, GX85, GX850, L10, LX100 II and the FZ / ZS compacts |
| **Olympus / OM System** | OM-1, OM-1 Mark II, OM-3, OM-5, OM-5 Mark II, PEN (2025), E-M1 Mark II, E-M1 Mark III, E-M1X, E-M5 Mark III, E-M10 Mark III, E-M10 Mark IV, E-PL10, Tough TG-5 / TG-6 / TG-7 (if the level was on while shooting) |
| **Fujifilm** | X-M5, X-E5, X-T5, X-T50, X-T30 III, X-S20, X100VI, GFX100 II, GFX100RF |
| **Leica** | SL3, SL3-P, Q3, Q3 43, Q3 Monochrom; M10-R, M11, M11 Monochrom with recent firmware |

Nikon Z8, Z9, Z6 III, Z50 II and Z5 II don't record the angle in the
C30 / C60 / C120 high-speed burst modes.

Ricoh GR cameras record the angle only roughly: in our test files it was
always 0°, −0.5° or −1.5°. The result can be off by about 1–1.5°, so check
with **Show tilt angles** first.

The Leica M10-R and M11 started recording the angle in a firmware update:
files from early M10-R firmware and from M11 / M11-P firmware 1.22 / 2.6.0
and earlier have none.

**Not supported**:
- all Sony cameras;
- Canon EOS DSLRs (e.g. 5D Mark IV, 90D), EOS M, PowerShot, and the
  EOS R, RP, R1, R3, R6, R6 Mark II, R8, R10, R50, R100; the R7 on
  firmware 1.3.0;
- Fujifilm X-H2, X-H2S, X-T4, X-S10, X-Pro3, X-E4, GFX100S and older models;
- Leica Q (Typ 116), Q2, SL (Typ 601), SL2, SL2-S, CL, TL2, D-Lux 8;
- Olympus E-M1 (original), E-M5 Mark II, PEN-F;
- Nikon D750, D7200, D5600, D3500;
- all Hasselblad and Sigma cameras;
- any camera without an electronic level.

Photos from these cameras show up as "no level data" in the report.

These lists were checked on real RAW files from the dpreview.com sample
galleries in November 2026. A camera that gets level data in a later
firmware update may still be listed as not supported.

<details>
<summary>How to check your camera</summary>

Open Terminal (on Windows, Command Prompt) and run the command below with
the path to any RAW file from your camera.

macOS:
```
/usr/bin/perl ~/Library/Application\ Support/Adobe/Lightroom/Modules/Horizonter.lrplugin/bin/exiftool/exiftool -RollAngle YOUR_FILE
```

Windows:
```
"%APPDATA%\Adobe\Lightroom\Modules\Horizonter.lrplugin\bin\win\exiftool.exe" -RollAngle YOUR_FILE
```

If the output has a `Roll Angle` line, the plug-in can straighten photos
from that camera.
</details>

## Settings

Settings are in **File → Plug-in Manager… → Horizonter**:

- **Language** — the plug-in's language. Automatic follows Lightroom or your system.
- **Ignore angles below** (default 0.1°) — such photos count as already level.
- **Skip angles above** (default 15°) — the tilt is probably intentional.
- **Overwrite an angle that was already set manually** — off by default, so
  photos you've already rotated by hand are left alone.
- **Add "Horizonter › …" keywords** — tags photos with
  `Horizonter › sensor`, `no data` or `skipped`, so you can use the Library
  filter to find photos that need fixing by hand. The keywords are not
  included in exports. Off by default.
- **Experimental: apply Upright "Level" to photos without level data** —
  applies Upright → Level to photos with no tilt angle from the camera.
  Try it on a couple of photos first.
- **Reset calibration**.

## Good to know

- A camera's electronic level is accurate to about ±0.5–1°.
- The level measures the tilt of the **camera**, not of lines in the photo.
  On a slope or a sloping shoreline the horizon can still look crooked even
  though the camera was level.
- If a photo was already cropped by hand, Lightroom may adjust the crop
  frame when it rotates. If in doubt, try it on a virtual copy first.
- For photos without level data (e.g. Sony), select them and apply
  **Upright → Level** in Develop by hand.

## Uninstalling

- **macOS**: delete the folder
  `~/Library/Application Support/Adobe/Lightroom/Modules/Horizonter.lrplugin`.
- **Windows**: **Settings → Apps → Horizonter for Lightroom Classic → Uninstall**.

## If something doesn't work

Send the author:

1. The log file: `~/Documents/LrClassicLogs/Horizonter.log`
   (Windows: `Documents\LrClassicLogs\Horizonter.log`).
2. Your camera make and model and, if possible, one RAW file that didn't work.
