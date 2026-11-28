# Changelog

All notable changes to Horizonter are listed here, newest first.
Each version has a `## [x.y.z] - YYYY-MM-DD` heading: the release workflow
copies that section into the GitHub Release for tag `vx.y.z`.

## [1.0.0] - 2026-11-11

First release. Not yet tested in Lightroom: run calibration before real use.

### Added
- Levels the horizon in Lightroom Classic from the camera's electronic level
  (RollAngle read from RAW with the bundled ExifTool 13.61) by setting
  Crop → Angle, so every change shows in Develop history and can be undone.
- Library → Plug-in Extras menu: Show tilt angles (no changes),
  Level horizon from sensor, Calibrate from manually levelled photos.
  Level horizon is also in File → Plug-in Extras, so it works from Develop.
- Floating Horizonter window with the same three actions, a live count of
  selected photos and a remembered position.
- Calibration of the rotation direction: one shared direction for
  Canon / Nikon / Pentax / Ricoh / Panasonic / Olympus,
  and separate ones for Fujifilm and Leica Digital Shift Assistant (XMP).
- Settings in Plug-in Manager: language, minimum and maximum angle,
  overwrite a manually set angle, optional `Horizonter › …` keywords,
  Upright Level fallback, reset calibration.
- English, Russian and Ukrainian interface.
- macOS installer (.pkg) and Windows installer (Setup.exe); neither needs
  administrator rights.

### Fixed
- Bundled ExifTool patched so Nikon Z5 II / Z50 II / Z6 III photos taken
  with the mechanical shutter keep their roll angle (upstream bug in 13.61–13.63).
