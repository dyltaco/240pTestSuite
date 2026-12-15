**Unofficial build** of Artemio Urbina's [240p Test Suite](http://junkerhq.net/240p) for the Wii, version 1.20, with one addition: a **High Voltage Regulation** test pattern for checking CRT blooming and raster size changes with bright content. Everything else is Artemio's suite as published in version 1.20. This is not an official release; please report problems with this build here, not to Artemio.

## Install

Download `240pSuite-Wii-1.20-HVR1.zip` and copy the `apps` folder to the root of your SD card or USB drive. It installs to `apps/240pSuite-HVR/`, so it can sit next to an existing `apps/240pSuite/` install. It shows in the Homebrew Channel as **240p Test Suite GX + HV Regulation**, and the suite's menus show **Ver. 1.20+HVR1**.

## The HV Regulation test

Found under **Main Menu → Test Patterns → Geometry → HV Regulation**. A 1-pixel white reference frame stays on screen 5% in from each edge, while the shape inside it flashes between black and white. On a CRT with weak high voltage or deflection regulation, the frame changes size, bows, shifts or loses focus when the shape turns white.

| Button | Function |
|---|---|
| L / R | Layout: Full, Box 95% (default), Band center, Band top, Band bottom, Inverse band, Box 75/50/25/10% |
| D-pad Up / Down | Flash rate: 0.25, 0.5, 1 (default), 2, ~3.75 Hz |
| D-pad Left / Right | Frame inset, 0–20% (default 5%) |
| A | Automatic flashing / manual mode |
| X | Manual mode: toggle black/white. Automatic mode: white level 100/75/50/25% |
| Y | Hide or show the status line |
| Start | Help |

The band layouts flash a full-width band 33% of the frame height at the top, center or bottom, with tick marks outside the frame at the band's edges, to show how a bright part of the picture distorts the edges next to it. Inverse band flashes everything except a dark center band. Works in all of the suite's video modes, including 480p.

## Notes

- Built with the current devkitPPC and libogc2, not the exact versions Artemio used for his release, so the file size differs slightly from the official 1.20 `.dol`.
- Source code: the `hv-regulation` branch of this fork. The 240p Test Suite is licensed under the GNU GPL v2; this build is distributed under the same license.
