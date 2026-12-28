# Screen Guard

Android app that monitors your screen locally and immediately exits (Home) any app showing suggestive or pornographic content — including strict mode for gym/suggestive clothing.

## Features
- 100% on-device detection (NudeNet TFLite), screenshots analyzed in memory only
- No INTERNET permission — nothing is uploaded, ever
- Strict/gym mode, adjustable sensitivity (10-70%)
- PIN lock + unlock delay anti-tamper, optional Device Admin
- Event-driven fast scanning (~100ms after screen changes)
- Multi-region scanning (full frame + center crop) for letterboxed videos
- Liquid-glass UI, Arabic/Darija interface

## Install
Download screen-guard.apk, allow install from unknown sources, then App info > Allow restricted settings, enable Accessibility service, set battery to Unrestricted.

## Notes
Android cannot force-close other apps; Screen Guard exits to Home and shows a lockout overlay on repeated detections. Model: NudeNet 320n (AGPL-3.0).
