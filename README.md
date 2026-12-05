# QuickyAndroid

An unofficial Android app for QCY earbuds: Kotlin, Jetpack Compose, Material 3 Expressive, and a BLE GATT client that speaks protocols reverse-engineered from the official QCY app.

[한국어](README.ko.md) · [WTFPL v2](LICENSE)

It started as a way to put ANC controls on a home-screen widget. It is a hobby project: the main path works, the edges are rougher, and the caveats are below.

## Screenshots

Captured on an Android 36 emulator with the bundled **QCY MeloBuds Pro** catalog entry and no hardware attached. The screens are real; the earbuds are not.

| | |
|---|---|
| **Dashboard** | **Noise Control** |
| ![](docs/screenshots/01-dashboard.png) | ![](docs/screenshots/02-noise-control.png) |
| **Transparency mode** | **Equalizer — Simple** |
| ![](docs/screenshots/03-noise-transparency.png) | ![](docs/screenshots/04-equalizer-simple.png) |
| **Equalizer — Advanced** | **Ear Tip Fit** |
| ![](docs/screenshots/05-equalizer-advanced.png) | ![](docs/screenshots/06-ear-tip-fit.png) |
| **Key Controls** | **Find My Earphone** |
| ![](docs/screenshots/07-key-controls.png) | ![](docs/screenshots/08-find-earphone.png) |
| **Device Settings** | **App Settings** |
| ![](docs/screenshots/09-device-settings.png) | ![](docs/screenshots/10-app-settings.png) |
| **Devices** | |
| ![](docs/screenshots/11-devices.png) | |

## Features

    sensitivity drops to one fifth. The graph is selection-only and shows a
    faint dashed preview of the summed response (all bands plus pre-gain)
    that Apply will send.
### Devices and connection

**Saved devices.** The last pair opens first and reconnects automatically. Multiple pairs live in a **Devices** screen reachable from the top bar, where they can be added, switched, or forgotten. Pairing happens there rather than on the dashboard.

**Scan and connect.** The BLE scanner parses QCY manufacturer data (company ID `0x521C`): vendor/product ID, L/R/case battery levels, charging bits, and both MAC addresses. A foreground service (`BleService`, `connectedDevice` type) keeps the process alive and shows a persistent notification; the GATT connection itself is owned by `DeviceViewModel`. While a remembered device is unreachable, the app retries every 3 seconds; battery is polled every 30 seconds while connected.

**Vendor routing.** `VendorRouter` picks a GATT client from the vendor ID, mirroring the official app's chip-family detection:

- `STANDARD` — QCY service `0xA001` (QCC, WQ, Airoha, RTK, BES)
- `JL` / `JL_NEW` — JieLi, through the RCSP tunnel
- `ZR` — Zhurui
- `WUQI` — runtime fallback when a device exposes only service `0x7033`

### Dashboard

Feature availability comes from the bundled catalog at `app/src/main/assets/android_products.json`: 248 products merged from the legacy app catalog and QCY Audio, with per-product flags and images where the catalog has them. The dashboard renders whatever the entry declares, so one APK covers models with different control sets.

- **Noise Control** — ANC modes, transparency, and the sub-modes (indoor, commuting, noisy, anti-wind) declared by the product.
- **Equalizer** — presets plus the product's fixed-band curve, typically 10 bands.
- **Other controls** — Game Mode, Spatial Audio, LDAC, Adaptive EQ, Environment Adaptation, Focus/Sleep Mode; per-bud volume, LED indicator and effects, wearing detection, the Ear Tip Fit test, and the remote camera shutter where available.
- **Key Controls** — remap touch gestures per event, separately for music and call modes.
- **Find My Earphone** — ring a misplaced bud with an animated pulse. The screen shows the phone's last known location with a Nominatim (OpenStreetMap) address and opens it in a map app; it stays reachable while disconnected and offers a Connect action.
- **Device Settings** — product-declared toggles such as dual-device connection, wind-noise detection, and adaptive volume.

### Equalizer

**Custom parametric EQ.** The Advanced workspace edits up to 20 bands, each with a frequency (20 Hz–20 kHz), gain, Q, and one of five filter types: low-shelf, tilt, peaking, high-pass, low-pass. Pre-gain sits alongside them. The curve is written as DataBean command `0x22` with custom preset type `2`. The firmware accepts this general band table even though the official app's UI only ships fixed presets — the custom-band unlock the screen depends on. On standard-protocol connections the live curve can be read back with `0xFE 0x22`.

Long-press a slider to fine-tune: the thumb grows and drag sensitivity drops to one fifth. Bands can be added and removed in any order; before encoding, invalid entries are dropped, the rest are sorted by ascending frequency, and the list is capped at 20. The graph runs from 20 Hz to 20 kHz on a log axis and draws the summed response computed from the quantized values that will be sent, plus the selected band's own shape. Edits are applied 0.5 seconds after the last change.

**Personal sound (beta).** A relative loudness check in the Advanced pane. Seven tones from 125 Hz to 8 kHz are bracketed adaptively: the tone gets quieter after a "yes" and louder after a "no", and a band ends after two direction reversals or six presentations. The thresholds are smoothed, normalized at 1 kHz, capped at ±6 dB, and written as peaking bands with automatic pre-gain headroom (down to −12 dB). ANC is switched on for the test when the device supports it, and the previous EQ/ANC state is restored afterwards; phone volume is never forced to maximum. Profiles are stored per device, and the result screen offers an A/B comparison between the new curve and the original. This is a relative loudness profile, not a medical audiogram.

**QCY H4 / BES2300P.** Some BES firmware ignores preset IDs and takes an explicit band table instead. `SET_EQ_SETTING` (command `0x20`) is a fixed 125-byte value: a 5-byte header followed by 20 six-byte slots. The Simple sliders write the firmware's flat 10-band template from 31 Hz to 16 kHz; the Advanced read-back parses the 127-byte `GET_EQ_SETTING` response. Every slot is applied as a peaking biquad, so this editor is peaking-only.

**AutoEQ import.** Search the AutoEQ result index, or paste a `ParametricEQ.txt` profile or URL into the Advanced editor. AutoEQ high-shelf filters become broad peaking bands, because the firmware's type table has no high shelf. Imported and manual edits alike are applied automatically 0.5 seconds after the last change.

### Hidden firmware features

These were recovered from HT18 firmware analysis. The retail control panel does not expose them.

- **Hearing Protection** — switched with WuQi sound command `0x22` (prefix `A1 F9`) and read with `0x20` (`A1 5A`). It appears in Device Settings when the connected device exposes the `0x7033` service with its `0x2001` command and `0x2002` notify characteristics. The standard client attaches to that channel opportunistically when the firmware registers it next to `0xA001`.
- **Spatial-audio read-back** — the state comes from the WuQi `A1 59` command (set with `A1 F8`), since the firmware rejects the DataBean `0xFE` sub-read.
- **Extra setting reads** — on connect and when Device Settings opens, the app sends `0xFE` reads for `0x17` (ANC), `0x24` (dual device), and `0x2A` (wind noise). Parametric-EQ replies arriving as `0x22`, `0x46`, or `0x47` are decoded by the same parser.
- **Developer console** — a raw TLV sender, an arbitrary `0xFE` request probe, and a frame sender for any of the 38 sound commands in the `WuqiSoundProtocol` ID-to-prefix table, with live responses logged from `0x2002`.

### Widgets

Two independent home-screen widgets, each bound to a saved device when placed:

- **Quicky Battery** — connection state and L/R/case levels, rendered from the last persisted snapshot when disconnected.
- **Quicky ANC** — Off / ANC / Transparency chips. It uses the live connection when the app process is around, or a short-lived `AncWidgetService` GATT link when it is not. Non-standard chip families fall back to opening the app.

### Theming

Light, dark, or follow-system mode, optional dynamic color, selectable accent palettes, Material 3 motion, Lottie empty states, and shared-element transitions between scan results and the dashboard.

## Status

The standard-protocol path is what the author uses daily with QCY HT18 earbuds. The rest of the catalog shares the same UI; behavior depends on each model's firmware. The JL, ZR, and WUQI paths are best-effort implementations based on how the official app routes those chips. If a control does nothing on your model, it is most likely a missing protocol detail rather than a rendering bug.

## Requirements

- Android 8.0 or newer (minSdk 26) with BLE hardware.
- Runtime permissions: Bluetooth scan/connect on Android 12+, location for BLE scanning on older versions and for the Find map, and notifications on Android 13+.

## Building

```bash
./gradlew assembleDebug          # debug APK
./gradlew testDebugUnitTest      # protocol, parser, and router unit tests
./gradlew connectedDebugAndroidTest  # Compose instrumentation tests
```

## Layout

| Path | Contents |
|---|---|
| `app/src/main/java/com/hui1601/quickyandroid/ble/` | Scanner, foreground service, vendor GATT clients, protocol codecs |
| `app/src/main/java/com/hui1601/quickyandroid/ui/` | Compose screens, components, theme, view models |
| `app/src/main/java/com/hui1601/quickyandroid/data/` | Advertisement parser, product repository, models |
| `app/src/main/assets/` | Product catalog JSON, product images, Lottie animations |

## License

[WTFPL v2](LICENSE). The full text is in [LICENSE](LICENSE); the operative clause is:

```text
0. You just DO WHAT THE FUCK YOU WANT TO.
```

No warranty, no support, no roadmap.

## Disclaimer

This is a hobby project, not a product. Most of the code was written by AI coding agents. A human was supposed to review it. They went to lunch, then to sleep, then to play one quick game. The lunch and the nap have ended; the game has not. The review will resume after one more round, presumably.

The app talks to consumer hardware over undocumented protocols. When it works, that is a pleasant coincidence. When it does not, that is the expected behavior. The author accepts no liability for anything it does or fails to do and claims no rights regarding its functionality — not out of generosity, but because there is not much functionality to speak of.

QCY has not approved, funded, or likely noticed this project. For everyone involved, that is probably the best outcome. QCY, its product names, and the bundled images belong to their respective owners.

Maintenance continues while the author still uses QCY HT18 earbuds. After that, issues and pull requests will remain open and unanswered. Replies will follow as soon as the review is finished.
