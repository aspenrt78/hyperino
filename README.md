<p align="center"><img src="Hyperino-brand-assets/hyperino-text-logo.png" alt="Hyperino" width="100%"></p>

# Hyperino

**Turn a $30 Wi-Fi camera into the eyes of your ambient lighting.**

Hyperino turns a Thingino-flashed security camera into a USB webcam that watches your TV and feeds
[Hyperion](https://github.com/hyperion-project/hyperion.ng). Your LEDs follow whatever is on the screen:
any HDMI source, the TV's own apps, Dolby Vision, consoles. No HDMI capture card, no HDCP problems,
no app lock-in.

It goes further than a plain webcam: the camera **straightens the TV itself**. You mount it wherever it
fits (on the ceiling, off to the side), drag four corners onto the screen in a web page, and Hyperion
receives a clean, upright picture of just the screen.

> [!WARNING]
> **Work in progress.** It runs every day on a Wyze Cam v3 watching a 65" TV and driving 439 WLED LEDs
> on three strips (behind the TV, a ceiling cove and a mantel), but there is no release yet: you build the firmware from the patches here. Expect rough edges and read
> [Status](#status) before flashing anything.

## How it works

```text
 TV ──light──▶ camera (Thingino + Raptor)                       ─USB─▶ Hyperion ──▶ LEDs (WLED, …)
               ├─ fixed exposure and white balance
               ├─ lens + perspective correction → 160×90 view of only the screen
               ├─ colour calibration (black level, edge brightness, tone, colour)
               ├─ black bar detection (letterboxed films)
               └─ USB webcam (UVC), while Wi-Fi and the web UI keep running
```

Everything happens on the camera's own chip, so the host sees an ordinary USB webcam. Hyperion needs
no plugins: set its video input to the camera and you are done.

## Features

| | |
|---|---|
| **USB webcam (UVC)** | MJPEG, H.264 and raw YUYV modes; the camera stays on Wi-Fi with its web UI. |
| **Straightened TV view** | Lens (barrel) correction plus perspective correction to an upright 160×90 image of just the screen. No cropping or LED-zone fudging in Hyperion. |
| **Fixed exposure** | Locked exposure, gain and white balance, so dark scenes stay dark and bright scenes don't pump. |
| **Webcam / Hyperion page** | In the camera's web UI: drag the TV corners on a live picture, adjust the lens correction, set exposure and colour, and see the USB status. Changes apply live. |
| **Calibration wizard** | Shows test patterns on the TV (cast from Chrome, open in the TV's browser, or from a USB stick), measures them, and corrects black level, uneven brightness and tone. Still being tuned for TVs that dim large bright pictures. |
| **Black bar detection** | Finds letterbox bars by their stillness, not their colour (bars filmed off a TV are never truly black: panel glow and room reflections), and paints them black so the LEDs follow the film. The bars stay put through scene cuts. Off by default; one switch on the Webcam / Hyperion page. |
| **Self-healing USB** | If the host stalls, the camera keeps the session and resumes on its own instead of going dark. |

## Hardware

| Camera | Status |
|---|---|
| Wyze Cam v3, T31ZX + ATBM6031 Wi-Fi | ✅ Working, tested daily (profile `wyze_cam3_t31x_gc2053_atbm6031_uvc`) |
| Wyze Cam v3, T31X + RTL8189FTV Wi-Fi | ✅ Working (the first development camera) |
| Wyze Cam v3, T31AL + ATBM6031 Wi-Fi | 🧪 Firmware builds, not yet tested on hardware |
| Wyze Cam v3, T31X + RT5370 Wi-Fi | ❌ Its Wi-Fi is a USB chip, so it cannot be a USB webcam and keep Wi-Fi |
| Wyze Cam v4 | ❌ Secure boot; Thingino cannot run on it |
| Other Thingino cameras | 🎯 The goal. The camera-side code is generic; each model needs a USB device port and a build profile. |

You also need:

- A **data-capable** micro-USB cable. The cable in the Wyze box carries power only.
- A Linux machine running [Hyperion.ng](https://github.com/hyperion-project/hyperion.ng) 2.x close to the
  TV. A plain USB 2.0 cable is reliable up to about 5 m; use an active extension beyond that.
- LEDs that Hyperion drives. Development uses [WLED](https://kno.wled.ge) over DDP.

## Getting started

In short:

1. **Install upstream Thingino** on the camera with Thingino's own installer, and back up the stock
   firmware first. See [docs/02-flashing-and-recovery.md](docs/02-flashing-and-recovery.md).
2. **Identify your board revision** (main chip and Wi-Fi chip) as described there, and pick the matching
   `*_uvc` camera profile.
3. **Get an image.** Prebuilt images for the two tested profiles are on the
   [Releases](https://github.com/aspenrt78/hyperino/releases) page; check the SHA-256 listed there
   and skip to step 4. For any other profile, **build Thingino with the patch series** on Linux. The patches apply to Thingino commit
   [`00414a19`](https://github.com/themactep/thingino-firmware/commit/00414a19dde332fe240fb8fea70ed63dcb7d6a3f);
   newer Thingino may need them rebased.

   ```sh
   git clone --recurse-submodules https://github.com/themactep/thingino-firmware.git
   cd thingino-firmware
   git checkout 00414a19dde332fe240fb8fea70ed63dcb7d6a3f && git submodule update --init --recursive
   git am /path/to/hyperino/patches/thingino-firmware/*.patch
   make GROUP=exp CAMERA=wyze_cam3_t31x_gc2053_rtl8189ftv_uvc   # your profile from step 2
   ```

   The first build also builds a toolchain, so it takes a while. The image is
   `output/<branch>/<profile>-…/images/thingino-<profile>.bin` inside the Thingino tree; check its date
   before flashing.
4. **Flash it** with `sysupgrade -B` (keeps your settings). Have the recovery steps in the flashing guide
   at hand.
5. **Plug the camera into the Hyperion machine** with the data cable, mount it with a clear view of the
   TV, and open **Streamer › Webcam / Hyperion** in the camera's web UI to set the corners.
6. **In Hyperion**, choose the camera as the V4L2 video input with **YUYV 160×90**, cropping 0, then lay
   your LEDs along the image edges.
7. **Recommended: install the [host helpers](host/).** Hyperion 2.2.1 does not reopen a camera that
   was unplugged or rebooted, and can stall its capture; these udev and systemd scripts recover from
   both on their own.

## Tips

- **Turn off the TV's dynamic picture features:** Dynamic Contrast, energy saving, light sensors. They
  change the picture's brightness on their own, and the LEDs follow those changes.
- **Hyperion decodes YUYV as limited range (16–235).** The calibrated output is encoded for that; the
  uncalibrated view loses its darkest and brightest shades.
- **Signal detection** in Hyperion's video input turns the LEDs off when the TV is off.
- **Several strips on one WLED controller?** WLED takes one live stream, so drive all of them from one
  Hyperion instance and use per-range channel adjustments to dim or re-balance the strips that are not
  behind the TV.
- **A bad USB cable looks like a firmware bug.** Bursts of `-71` errors in the host's kernel log and
  frames that stop arriving went away with a different cable.
- **Glossy screens reflect lamps.** Keep bright lights out of the camera's view of the screen.

## Status

Detailed lab notes, every result labelled *compiled*, *simulated*, *unit-tested* or *hardware-verified*:
[docs/04-status.md](docs/04-status.md). Highlights:

- ✅ USB webcam, 30 fps, 10-minute load test with zero errors; MJPEG modes up to 1080p at 30 fps.
- ✅ About 150 ms from screen to LED; 156–178 ms with light Hyperion smoothing (linear, 50 ms, 50 Hz).
- ✅ Straightened view at 30 fps; lens correction matches a reference implementation to 0.02 px.
- ✅ Recovery from host USB stalls (an overnight outage found and fixed).
- ✅ Settings and colour calibration survive firmware upgrades with `sysupgrade -B`.
- ✅ Black bar detection on the TV: a bright letterboxed film's bars found in about 18 s and kept through
  scene cuts. Not yet seen on the TV: a switch from letterboxed to full-screen content.
- 🧪 Colour calibration: the engine is verified on hardware; the full wizard is still being tuned against
  real TVs, which behave less ideally than test patterns assume.
- ⚠️ A warm reboot occasionally lands the camera in its boot-ROM USB mode; recovery without unplugging
  is documented.

## Repository layout

| Path | Contents |
|---|---|
| [`docs/`](docs/) | Audit and plan, flashing and recovery, hardware tests, status |
| [`patches/thingino-firmware/`](patches/thingino-firmware/) | The patch series against Thingino (it carries the Raptor patches) |
| [`host/`](host/) | Optional udev and systemd helpers for the Hyperion machine |
| [`Hyperino-brand-assets/`](Hyperino-brand-assets/) | Logos, icon and favicons |

The code is meant to go upstream into [Thingino](https://github.com/themactep/thingino-firmware) and
[Raptor](https://github.com/gtxaspec/raptor) so that any Thingino camera with a USB port can do this.

## Credits

Built on the work of [Thingino](https://github.com/themactep/thingino-firmware) (open firmware for Ingenic
cameras), [Raptor](https://github.com/gtxaspec/raptor) (its streaming stack) and
[Hyperion.ng](https://github.com/hyperion-project/hyperion.ng).

## Licence

- **This repository** (docs and anything new): [MIT](LICENSE). Keep the copyright notice when you reuse it.
- **Patches to Raptor and raptor-hal** stay under those projects' licence, **GPL-3.0**; patches to
  Thingino follow Thingino's **MIT** licence.
- **Brand assets** in [`Hyperino-brand-assets/`](Hyperino-brand-assets/): [CC BY 4.0](Hyperino-brand-assets/LICENSE.md). Credit "Hyperino by aspenrt78".
