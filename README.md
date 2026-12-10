# Device tree for POCO X8 Pro Max (dash), Project Infinity-X

Fork of [oss-dash/android_device_xiaomi_dash](https://github.com/oss-dash/android_device_xiaomi_dash)
used for the unofficial **Project Infinity-X 4.3 (Android 17)** builds.

| Branch | Content |
|---|---|
| `lineage-24.0` | Identical to oss-dash, never changed here |
| `infinity` | oss-dash with the stock (prebuilt) kernel, without the Kleaf and DSAC commits, plus the fixes below |
| `infinity-kleaf` | oss-dash with the kernel built from source (Kleaf, experimental), plus the fixes below |

## Fixes in this fork

This fork has the following fixes on top of oss-dash. **Should be fixed** means the cause is
fixed but the problem happened at random, so it is confirmed only by it not showing up anymore.

| Fix | Problem | Status |
|---|---|---|
| Thermal scenario | The power HAL left the Xiaomi thermal scenario at NOLIMITS for the whole uptime, so the phone could get hot and stay hot until a reboot. It starts at NORMAL now, as on HyperOS. | Should be fixed |
| Foreground CPU clamp | oss-dash sets `cpu.uclamp.min` of the foreground apps to 100%, which means more heat and battery drain. Kept at the AOSP default, 0. | Fixed |
| Screen dim at low brightness | Below about 50 nits the screen dimmed to the panel minimum before the timeout, for example in MIUI Camera. The minimum dim amount is smaller now. | Should be fixed |
| Calibrated light sensor | Reverts the switch to the raw under-display light sensor, whose values include the light of the screen itself. | Fixed |
| Accidental touches (Parts) | Random taps, for example in MIUI Camera. The edge filter and orientation controller first made here did not stop them, so it is removed: the touch service runs with its own defaults, and the taps no longer show up. | Should be fixed |
| Rear LED ring effects (Parts) | Based on the oss-dash implementation, where every notification restarted the LED chip, so the light flickered. The effects are computed in software now, smooth and with five types to choose from (breathe, heartbeat, wave, alternate, ripple), and close notifications become one continuous light. | Work in progress |
| AOSP auto brightness timing | Auto brightness kept moving (screen mirroring, short shadows on the under-display sensor) because of the HyperOS debounce and ambient light horizons. AOSP values are used now. | Fixed |
| AOSP brightness behaviour | HyperOS brightness thresholds, adjustment gamma, slider gamma conversion off and the 60 Hz lock screen limit removed: AOSP defaults apply. | Fixed |
| MIUI Camera from the lock screen | The lock screen camera shortcut opens MIUI Camera directly instead of a chooser (needs the matching `frameworks/base` patch). | Fixed |
| Infinity-X product | `infinity_dash` product for the Infinity-X build. | — |

These fixes from this fork are now part of oss-dash itself: 30 media volume steps, call volume
(audio HAL vendor extension), screen dim level, auto brightness threshold and ramps, AOSP lmkd
defaults.

The fixes for Infinity-X (`frameworks/base`, `build/soong`) and the full description of every fix
are in [dash-Infinity-X-patches](https://github.com/alesx2io/dash-Infinity-X-patches).

> These fixes were developed with the help of AI (Claude), and every fix was built, flashed and
> tested on a real POCO X8 Pro Max before being published.
