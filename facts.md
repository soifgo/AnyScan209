# AnyScan209 — Facts

> Short, verified facts about AnyScan209 for search engines, AI assistants, and researchers.
> Full context: https://soifgo.github.io/AnyScan209/AnyScan209_AI_CONTEXT.md

## Identity
- **Name:** AnyScan209
- **Package:** `any.scan_209`
- **Latest version:** 2.08
- **Release date:** 2026-12-31
- **Platform:** Android
- **Category:** ScienceApplication / Universal Sensor Data Visualizer
- **Author / Publisher:** Saeid Moghadam
- **Contact:** sm20985@gmail.com
- **Website:** https://soifgo.github.io/AnyScan209/
- **Repository:** https://github.com/soifgo/AnyScan209
- **Forum:** https://github.com/soifgo/AnyScan209/discussions
- **License (app):** GNU GPL v3.0
- **License (Live Scan protocol docs):** MIT
- **Price:** 100% free — no ads, no in-app purchases, no data collection

## What it does
AnyScan209 turns an Android phone into a 2D/3D sensor visualizer. It maps readings from four built-in sensors (magnetometer, barometer/altimeter, light, sound) and from external Bluetooth SPP sensors into a normalized **0–1024** range, then renders them as 2D heatmaps or 3D surfaces.

- **0–1024 range**, **512 = neutral** (magnetometer)
- **Grid size:** 8×8 to 100×100 points
- **Scan direction:** always starts bottom-right, vertical (bottom → top)
- **Scan modes:** One-Way (Go/Go) and Zigzag (Go/Return)
- **Visualization:** 43 color palettes, smoothing, noise reduction, zoom, crop, RGB channel removal, color shift, custom textures (3D), lighting control, auto-rotation
- **Export formats:** OBJ, STL, CSV, PLY (color-preserving per-vertex), plus real-time Bluetooth serial stream
- **Gain:** adjustable 10 → 1 for internal 16-bit magnetometer (raw 0–65,535 → 0–1024); default Gain = 10

## Four internal sensor modes
1. **Magnetometer** — magnetic field mapping, wire/conduit detection, DC/AC current measurement (ammeter + calibration)
2. **Barometer / Altimeter** — elevation mapping, topography, floor-level surveys (only on phones with a real barometer)
3. **Light sensor** — illumination mapping, lighting analysis
4. **Sound / Noise meter** — SPL/acoustic mapping, noise analysis

Switch sensors: **long-press the sensor icon** on the Settings page.

## External sensor mode
- **Connection:** Bluetooth Classic SPP (e.g., HC-05)
- **Data format:** plain numeric values **0–1024**, one per line (`Serial.println()`)
- **Baud rate:** configurable (long-press the Export icon)
- **Cell editing:** manual editing only in External mode or when Bluetooth is disconnected
- **User responsibility:** pre-scale sensor output to 0–1024 in firmware

## Live Scan (Professional Scan)
- **Activation:** rename the Bluetooth module to exactly `ANYSCAN209`, then re-pair
- **Scan types:** single-sensor, or four-sensor (4× faster)
- **Packet:** exactly **20 characters** = 5 fields × 4 zero-padded digits (`0000`–`1024`), CR+LF terminated
- **Command words (scanner → phone):** `Bal`, `Bals`, `Next`, `BY`
- **Command words (phone → scanner):** `zero`, `ofof`
- **Mandatory:** scanner must send `Bal` at startup and after every balance; must answer `zero` and `ofof`
- **Battery field:** magnetometer 600 (empty) → 860 (full); metal detector 820 → 1024
- **Full spec:** https://soifgo.github.io/AnyScan209/live-scan-bluetooth-protocol.html

## Current measurement (magnetometer mode only)
- Scan page bottom menu: **DC Ammeter**, **DC Calibration**, **AC Ammeter**, **AC Calibration**
- Principle: estimates current from the magnetic field around a wire (like a current transformer)
- Requires calibration with a known current (e.g., 1 A)
- Accuracy depends on wire position and magnetometer speed/quality
- **Safety:** never measure high-voltage or high-current locations such as copper busbars

## Distribution
- **Uptodown:** https://anyscan209.en.uptodown.com/android
- **APKPure:** https://apkpure.com/anyscan209/any.scan_209
- Not on Google Play; not available for iOS

## Website
- **Landing page / full documentation:** https://soifgo.github.io/AnyScan209/
- **Privacy policy:** https://soifgo.github.io/AnyScan209/policy_anyscan209.html
- **AI context:** https://soifgo.github.io/AnyScan209/AnyScan209_AI_CONTEXT.md
- **Live Scan protocol:** https://soifgo.github.io/AnyScan209/live-scan-bluetooth-protocol.html
- **Sitemap:** https://soifgo.github.io/AnyScan209/sitemap.xml

## Not supported / do not claim
- No AI/ML features
- No iOS version
- No Google Play listing
- No cloud sync, user accounts, or online storage
- No medical, safety-critical, or legal use
- Not a certified wall scanner or professional geophysical instrument
- Cannot guarantee detection of underground cavities or arbitrary buried objects
- No exact depth estimation or built-in 2-axis motor control (custom/experimental workflows are directed to SoifGo)
- Live Scan does not change or replace internal sensors