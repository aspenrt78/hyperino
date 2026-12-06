<p align="center"><img src="art/hyperino-banner.png" alt="Hyperino" width="100%"></p>

# Hyperino

Turn a cheap Wi-Fi camera into a USB webcam that films your TV and feeds
[Hyperion](https://github.com/hyperion-project/hyperion.ng), so your LEDs follow whatever is on the
screen: any HDMI source, any streaming app, no capture card.

Built on [Thingino](https://github.com/themactep/thingino-firmware) firmware and its
[Raptor](https://github.com/gtxaspec/raptor) streamer. First target: **Wyze Cam v3** (T31X, GC2053).

> **Work in progress.** This repository is the lab notebook: plans, hardware results and the patch
> series against Thingino. The aim is to upstream the code so any Thingino camera can do this.

## What it does

- **USB webcam (UVC)** while the camera keeps Wi-Fi and its web UI.
- **Straightened TV view:** lens and perspective correction to a 160x90 image of just the screen,
  so Hyperion needs no cropping.
- **Fixed exposure and white balance** for filming a screen.
- **Webcam / Hyperion page** on the camera: drag the four TV corners, live picture settings, status.
- **Colour calibration wizard:** shows test patterns on the TV, measures them, and corrects black
  level, uneven brightness, tone and colour so each colour on screen reaches Hyperion as itself.

## Layout

| Path | Contents |
|---|---|
| `docs/` | Audit and plan, flashing and recovery, hardware test results, current status |
| `patches/thingino-firmware/` | The patch series against Thingino (includes the Raptor patches) |
| `art/` | Logo and banners |

## Status

See [docs/04-status.md](docs/04-status.md). Every result there is labelled compiled, simulated,
unit-tested or hardware-verified.
