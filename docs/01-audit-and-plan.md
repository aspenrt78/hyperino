# Phase 1 — Repository & Hardware Audit, Implementation Plan

Thingino UVC webcam + Hyperion optimisation for the Wyze Cam v3.
Audit date: 2026-12-04.

**Status legend used throughout this project**

| Tag | Meaning |
|---|---|
| `SRC` | Verified by reading source at the commits below |
| `HW-UPSTREAM` | Hardware-verified by upstream authors (cited) — not by us |
| `UNVERIFIED` | Plausible from source/datasheets, must be measured on hardware |
| `HW-US` | Verified by us on a physical Wyze Cam v3 (none yet) |

No hardware testing has been performed. No firmware has been built yet (see §5).

## 1. Audited sources

| Repo | Commit | Notes |
|---|---|---|
| themactep/thingino-firmware | `00414a1` 2026-12-03 | Buildroot external tree |
| gtxaspec/raptor | `eea0972` 2026-11-28 | Pinned by `package/thingino-raptor/thingino-raptor.mk` (upstream main is already ahead: `e46816b`) |
| gtxaspec/raptor-hal | `116af6f` | IMP abstraction layer |
| gtxaspec/raptor-common / raptor-ipc | `3eab513` / `304c724` | Config, ctrl socket, SHM rings |
| gtxaspec/thingino-linux, branch `ingenic-t31` | `cb36bc5` 2026-11-21 | Vendor 3.10.14 kernel (T31 default) |
| gtxaspec/prudynt-t | `8cae8c3` 2026-04-16 | Legacy streamer, inactive since April |
| gtxaspec/wz_mini_hacks | `04f1ed5` | Prior art: Wyze v3 webcam mode |
| hyperion-project/hyperion.ng | `95e83db` 2026-12-03 | Capture side |

**The listed `themactep/thingino-raptor` URL does not exist.** Thingino's package definitions pull
Raptor from `github.com/gtxaspec/raptor` (+ `raptor-hal`, `raptor-common`, `raptor-ipc`). `SRC`

## 2. Findings

### 2.1 Streamer
- **Raptor Streaming System is Thingino's default streamer** (`package/thingino-streamer/Config.in`:
  `default BR2_PACKAGE_THINGINO_STREAMER_RAPTOR`). Prudynt-T remains a selectable legacy option. `SRC`
- Raptor is a set of daemons around SHM ring buffers. **RVD is the single owner of IMP/ISP/sensor**;
  every other daemon (RTSP `rsd`, HTTP/MJPEG `rhd`, recording `rmr`, webcam `rwc`, …) is a ring
  consumer. This already satisfies the "single ISP owner" requirement — the UVC path must stay a
  ring consumer and must never call IMP. `SRC`

### 2.2 Existing UVC implementation (reuse, don't rewrite)
| Component | Where | What it does |
|---|---|---|
| `g_webcam` | kernel `drivers/usb/gadget/webcam.c` (Thingino-patched legacy gadget, **not ConfigFS**) | UVC 1.0 function, **bulk** streaming over USB 2.0 HS, composite with UAC mic (16 kHz mono L16), and optional ACM serial + NCM ethernet if those function modules are loaded |
| `rwc` | `raptor/rwc/rwc_main.c` (~900 lines) | V4L2-output UVC gadget daemon: probe/commit, STREAMON/OFF, connect/disconnect, ring→UVC frame copy, audio to `/dev/uac_mic`, ctrl socket with status JSON |
| `S31raptor-webcam` | `raptor/config/` | Loads `g_webcam`, `usb-role -m device`, DWC2 `soft_connect`, starts `rwc` when `[webcam] enabled=true`; unloads and returns to host mode on stop |
| `usb-role` | `thingino-system/files/ingenic/usb-role` | T31 device mode = the same register writes wz_mini_hacks used on Wyze v3 |
| Kconfig | `BR2_PACKAGE_THINGINO_RAPTOR_RWC`, `BR2_PACKAGE_THINGINO_KOPT_GADGET_WEBCAM`, `..._DWC2_DUAL_ROLE`, device type `BR2_THINGINO_DEV_WEBCAM` | Build wiring; a QEMU T31X webcam profile and a real webcam board (Wansview 106, T31N) already use it |

**Kernel descriptor table is hardcoded** `SRC`:
- Format 1 MJPEG: 1920×1080, 640×360
- Format 2 H.264 (frame-based): 1920×1080, 640×360
- Intervals: 30 / 25 / 15 fps only
- `rwc.h` must mirror this table exactly.

**Upstream removed 720p on purpose** (raptor `e932db7`): RWC was serving a 1080p JPEG labelled as 360p
because no ring of that size existed, which broke Chrome/Discord. Rule we inherit: **a UVC frame size
may only be advertised if a ring producing exactly that size exists.**

Known RWC gaps relative to the spec:
- MJPEG quality is not a UVC/RWC setting; it is RVD's `[jpeg] quality` (runtime: `raptorctl rvd set-jpeg-quality`).
- No delivered-FPS / dropped-frame / restart counters (only `streaming`, `format`, `resolution`, `fps`).
- `GET_MIN/MAX` responses return bounds across formats (MAX reports H.264 format index) — harmless for
  common hosts but worth tightening.
- Audio: RWC defaults `audio=true`, and `g_webcam` **always** binds the UAC function. "Audio off by
  default" needs both a config default change and a kernel module parameter to skip UAC binding
  (otherwise hosts still see a microphone).
- After 100 consecutive `EAGAIN` on DQBUF it stops streaming ("no host consumer"); needs verification
  against Hyperion's capture cadence.

### 2.3 Wyze Cam v3 hardware
| Item | Value | Status |
|---|---|---|
| Revisions in Thingino | `wyze_cam3_t31x_gc2053_atbm6031`, `wyze_cam3_t31al_gc2053_atbm6031`, `wyze_cam3_t31x_gc2053_rtl8189ftv`, `wyze_cam3_t31x_gc2053_rt5370` | `SRC` |
| SoC | T31X or T31AL, single-core XBurst1 MIPS | `SRC` |
| RAM | 128 MB (both T31X and T31AL per `soc/ingenic/t31.mk`); default ISP rmem 29 MB | `SRC` |
| Flash | 16 MB NOR | `SRC` |
| Sensor | GaoKe GC2053, 1920×1080, `sensor_max_fps=30` | `SRC` |
| USB | One DWC2 OTG controller, USB 2.0 HS, wired to the **micro-USB power port** | `HW-UPSTREAM` (wz_mini_hacks webcam mode, tested on Win10/Linux/Android TV) |
| Current USB mode in Thingino | `DWC2_OTG` = host-only, **no gadget stack** — must change to `DWC2_DUAL_ROLE` | `SRC` |
| Cable | The bundled Wyze cable is power-only; a data-capable micro-USB cable is required | `HW-UPSTREAM` |

**Wi-Fi + USB gadget coexistence:**
- ATBM6031 (SDIO, `firmware_sdio.bin`) and RTL8189FTV (SDIO) use the MMC controller, not USB →
  **simultaneous Wi-Fi + UVC is expected to work** — `UNVERIFIED` (Thingino has no Wyze v3 webcam
  config yet; wz_mini's "disables all other functionality" was a limitation of the vendor `ucamera`
  binary, not the hardware).
- **RT5370 variant is USB Wi-Fi** (rt2800usb) on the same single DWC2 controller → **UVC and Wi-Fi are
  mutually exclusive on that revision.** The UVC build must refuse to enable gadget mode there.
- Wyze USB accessories (spotlight, lamp socket, car) use the port in **host** mode → unavailable while
  UVC is active; they return when UVC is disabled (S31raptor-webcam switches back to host).
- USB power: the host port powers the camera. IR LEDs at night add significant draw; Hyperion mode
  turns IR off. `g_webcam` advertises `bMaxPower` 2 mA (`CONFIG_USB_GADGET_VBUS_DRAW=2`) — most hosts
  don't enforce it, but some hubs might. `UNVERIFIED`

### 2.4 Image pipeline & ISP (T31)
From `raptor-hal/src/hal_caps.c` (T31) and Thingino's digital-zoom patch
(`package/thingino-raptor/0001-rvd-raptorctl-add-digital-zoom.patch`, **tested by its author on
T31 + GC2053 1080p30**):

| Capability | Finding | Status |
|---|---|---|
| Framesource crop + scaler | Per-channel `IMPFSChnAttr.crop` (pre-scale) + `scaler`; Raptor HAL supports both | `SRC` |
| Scaler direction | **Downscale only** (no upscaling) | `HW-UPSTREAM` |
| `IMP_ISP_Tuning_SetFrontCrop` | **Wedges T31 ISP in an IRQ-error loop — must not be used** | `HW-UPSTREAM` |
| Crop at framesource creation | **Crashes RVD** → crop must be applied after start via hot-restart | `HW-UPSTREAM` |
| Crop shrink at runtime | Works in place via `do_stream_restart_ex(..., recreate_fs)` | `HW-UPSTREAM` |
| Crop/buffer grow at runtime | Freezes encoder → needs a streamer restart | `HW-UPSTREAM` |
| Crop alignment | Zoom patch uses x/y/w/h multiples of 4, output multiples of 2. Actual SDK minimum **not yet determined** | `UNVERIFIED` |
| Warp / LDC / I2D hardware | **None on T31** (`has_i2d=false`; no dewarp unit) | `SRC` |
| Encoder channels | `max_enc_channels = 3` (T31) | `SRC` (meaning vs. JPEG channel count to confirm) |
| Hardware JPEG | Yes; JPEG channel shares its video stream's framesource | `SRC` |
| Raw NV12 access | `SetFrameDepth(1)` → `GetFrame` → release (used by RVD raw snapshot + IVS) | `SRC`; sustained 30 fps `UNVERIFIED` |
| ISP colour | HAL has `isp_set_ccm` (3×3), `isp_set_gamma` (curve), `isp_set_wb` (manual R/B gain), `isp_set_awb_rgb_coefft` | `SRC` |
| ISP exposure | HAL has `isp_set_expr` / `isp_set_ae_attr` (manual integration time + gain), `isp_set_ae_freeze`, `isp_set_ae_it_max`, `isp_set_max_again/dgain`, `isp_set_antiflicker` | `SRC` |
| NR | `sinter` (2D) + `temper` (3D temporal) strengths | `SRC` |
| WDR / DRC / defog / BLC | Present on T31 | `SRC` |

**Which ISP controls RVD's runtime control socket exposes today:** brightness, contrast, saturation, sharpness,
hue, sinter, temper, hflip/vflip, ae_comp, max_again/dgain, dpc, drc, highlight_depress, backlight_comp,
defog, WB mode/gains, running mode (day/night), sensor fps, JPEG quality, stream resolution/restart.
**Not exposed (HAL has them):** CCM, gamma, manual exposure (integration time/gain), AE freeze,
AE max integration time, antiflicker at runtime. → Small, upstreamable RVD additions.

**ISP controls are global.** CCM, gamma, exposure and WB affect every stream (RTSP, preview, UVC).
Per-output colour processing is only possible in software (see §3.4).

### 2.5 Raptor JPEG defaults
- Generic camera: `[jpeg] fps = 1`, `idle = true` (snapshot use).
- `BR2_THINGINO_DEV_WEBCAM` presets (`thingino-raptor-config/Kconfig`): JPEG **25 fps**, idle off,
  `[sensor] low_latency = true` (encoder immediate output, "saves ~100 ms"), audio codec L16.
- UVC MJPEG at 30 fps therefore needs `jpeg fps = 30` on the UVC-feeding stream.

### 2.6 Web UI
- Shell CGI + static HTML/JS, auth via `. /var/www/x/auth.sh; require_auth`.
- Raptor ships its pages from `package/thingino-raptor/files/www` (streamer-image, streamer-sensor, …).
- RHD serves `/x/ch0.jpg`, `/x/ch1.jpg`, `/x/ch0.mjpg` — usable for real (not simulated) previews.
- **No webcam/UVC page exists.**

### 2.7 Hyperion.ng
- V4L2 grabber pixel formats: **YUYV, UYVY, NV12, NV21, I420, RGB/BGR variants, MJPEG** (turbojpeg).
  **No H.264.** Windows uses Media Foundation (MJPG, YUY2, NV12 supported).
- Grabber-side features: rectangular crop (L/R/T/B px), size decimation, flip, signal detection,
  V4L2 brightness/contrast/saturation/hue controls. **No perspective correction.**
- LED areas are axis-aligned rectangles in image space — a keystoned TV can't be mapped accurately
  without geometric correction upstream of Hyperion.
- Hyperion downsamples heavily; LED sampling needs very little resolution (≈160×90–640×360 is ample).

### 2.8 Build environment (this machine)
Windows 11, **no WSL, no Docker/Podman**. Thingino is a Buildroot tree and needs Linux to build. A firmware
build requires one of: WSL2 (Ubuntu), a Linux host, or CI (Thingino ships GitHub workflow configs).

## 3. Architecture decisions

### 3.1 Base
Feature branch on `thingino-firmware` master, Raptor streamer. Raptor changes are carried as
`package/thingino-raptor/00NN-*.patch` (Thingino's existing mechanism) and kept generic so they can be
upstreamed to gtxaspec/raptor. Kernel changes as Thingino kernel patches. A **new defconfig**
(`wyze_cam3_*_uvc`) per supported Wi-Fi variant, so upstream configs stay untouched. Device type
stays **IP camera** (not `DEV_WEBCAM`), so RTSP/ONVIF/recording remain; UVC is a runtime toggle.

### 3.2 Two output paths (one is hardware, one is software)

```
                        ┌─ stream0 (FS ch0) 1920x1080 uncropped ─ H.264 main ─ RTSP/rec
GC2053 → ISP (CCM,      │                                       └ JPEG0 ─── Web UI "original" preview
 gamma, WB, AE, NR)  ───┤
                        └─ stream1 (FS ch1) HW crop → HW downscale ─ JPEG1 ─ RWC ─► UVC MJPEG   (Path A)
                                                                  └ NV12 ring ─ RWC warp ─► UVC YUYV (Path B)
```

- **Path A — rectangular crop, MJPEG, zero CPU per pixel.** Hardware framesource crop on stream1 only
  (stream0 stays uncropped for preview/RTSP), hardware downscale, hardware JPEG. Crop edits keep the
  output size, so they apply via in-place hot-restart: **no USB re-enumeration**. Constraint:
  crop must be ≥ output size (downscale-only); validated server-side and shown in the UI.
- **Path B — four-point perspective + lens correction, uncompressed YUYV.** T31 has no warp hardware,
  so this is software. RVD (still the only IMP owner) publishes stream1 NV12 — hardware-cropped to the
  quad's bounding box and downscaled to a working size — into a ring. RWC applies one precomputed
  fixed-point remap (lens + perspective combined, bilinear), plus optional LUT/temporal filter, and
  emits **YUYV** — so no software JPEG encode. Output is capped by USB 2.0 bandwidth and CPU:
  - 320×180 @30 = 3.5 MB/s, 640×360 @30 = 13.8 MB/s → offered
  - 1280×720 @30 = 55 MB/s → **exceeds USB 2.0 HS bulk; not offered at 30 fps**
  - Higher-resolution perspective output would need software JPEG; not planned unless benchmarks
    show headroom. Hyperion doesn't need it.

### 3.3 UVC descriptors (kernel + RWC, kept in lockstep)
- MJPEG: 1920×1080, 1280×720, 640×360, 320×180 — each only if a matching ring exists in the active mode.
- YUYV: 640×360, 320×180 (Path B).
- H.264: kept as-is (upstream feature; Hyperion can't use it).
- Intervals: 30, 25, 20, 15, 10 fps.
- Because `g_webcam` descriptors are fixed at module load, mode-dependent descriptor sets are chosen
  by a module parameter. Changing *mode* (normal ↔ Hyperion) re-enumerates; changing *crop/colour
  within a mode* does not.
- Audio: new `g_webcam` parameter `uac=0` (default) skips UAC binding entirely.

### 3.4 Colour & tone: hardware first
| Feature | Implementation | Path |
|---|---|---|
| Exposure presets 1/30–1/240 + custom | ISP manual integration time (GC2053 line time from sensor attr) | A + B |
| Max gain, AE lock after auto-calibration | `ae_freeze`, `max_again/dgain` | A + B |
| Anti-flicker 50/60 Hz | ISP antiflicker | A + B |
| IR off + IR-cut held in day position | ric/ircut config override while Hyperion mode is on | A + B |
| WB lock / per-channel gains | ISP manual WB | A + B |
| 3×3 colour correction | ISP CCM (manual mode) | A + B |
| Black threshold, soft knee, shadow gamma, tone curve | Composed into the ISP gamma LUT | A + B |
| Per-channel nonlinear LUT, temporal IIR w/ scene-cut detection, glare map subtraction, exclusion masks | Software, fused into the remap loop | **B only** |
| Temporal NR (MJPEG path) | ISP `temper` strength | A |

Because ISP settings are global, **Hyperion mode is a profile that is applied when enabled and fully
restored (saved snapshot) when disabled**, so normal camera operation isn't permanently changed. While
it's active, RTSP/preview also show the Hyperion look; the UI says so.

### 3.5 Calibration wizard
- TV pattern page served by the camera (`/hyperion/pattern.html`), opened on the TV's browser or any
  device mirrored to the TV. Sync = pattern ID handshake: wizard requests pattern → TV page displays it,
  waits for a frame + settle delay, acks with ID → device averages N frames from the inner region of
  the crop (inset margin) → next pattern.
- Fitting (per-channel gain/offset, ridge-regularised 3×3 CCM with condition-number + clipping
  checks, grayscale tone curve → gamma LUT) runs in the browser in plain JS (no device CPU,
  unit-testable under Node). The device validates every value server-side before applying.
- Clearly labelled as **combined TV+camera response compensation, not absolute colorimetry**.

### 3.6 Config & reliability
- Profiles as JSON under `/etc/hyperion-uvc/` (named; daytime/nighttime/custom; import/export).
  Atomic write = tmp + fsync + rename; last-good copy kept; invalid file → fall back to last-good,
  then defaults.
- One small coordinator CGI applies changes through RVD/RWC ctrl sockets (never IMP directly),
  serialised with a lock file to handle concurrent Web UI sessions; rate-limited restarts.
- RWC gains counters: delivered fps, dropped/stale frames, queue depth, processing time, USB errors,
  restart count, exported via ctrl socket → diagnostics panel.

## 4. Implementation plan (validation gates between phases)

| Step | Work | Gate before moving on |
|---|---|---|
| **P2.1** | Wyze v3 UVC defconfigs (DWC2_DUAL_ROLE, GADGET_WEBCAM, RWC, webcam init script for IP-cam type); refuse UVC on RT5370 | Firmware builds & fits 16 MB; stock upstream UVC (1080p/360p MJPEG) enumerates on Linux + Windows; Wi-Fi + Web UI stay up |
| P2.2 | Hardware probe tool: crop alignment limits, in-place reconfigure matrix (same-size/shrink/grow), JPEG fps at 1080p with H.264 main running, encoder-channel budget, rmem | Measured table replaces every `UNVERIFIED` above |
| P2.3 | Kernel: descriptor sets (720p/180p, 10/20 fps, YUYV), `uac=` param. RWC: frame table, ring-per-size mapping, stricter probe/commit, counters, audio off by default | All advertised modes stream on Linux (`v4l2-ctl`) and Windows; reconnect/sleep tests pass |
| P3 | RVD ctrl additions (CCM, gamma, manual exposure, AE freeze, IT max, antiflicker); Hyperion profile snapshot/restore | Existing Thingino image settings still work with UVC on/off |
| P4a | Path A rectangular crop + Web UI editor (original preview overlay) | Crop applies without re-enumeration; benchmarks |
| P4b | Path B: NV12 ring in RVD, remap engine (host unit tests + on-device bench), quad editor, lens params | Accuracy tests (synthetic grids) + per-resolution timing |
| P5 | Full UVC/Hyperion page, diagnostics, profiles | Auth, validation, atomic-write tests |
| P6 | Black level, temporal filter, glare options | Measured on the 65A6H |
| P7 | Calibration wizard + pattern page | Solver unit tests; before/after report on real TV |
| P8–P11 | Benchmark matrix, soak tests, docs, flashing/recovery, upstream-maintenance guide | — |

Test layers: host unit tests (remap math, solver, config validation — C and Node), QEMU T31X webcam
profile (Thingino's existing harness), then hardware-in-the-loop. Every result is tagged
compiled/simulated/unit-tested/hardware-verified.

## 5. Blockers / inputs needed
1. **Build environment** — none available on this Windows machine (see §2.8).
2. **Exact camera revision** — determines the defconfig; RT5370 units cannot keep Wi-Fi during UVC.
3. **Hyperion host OS** — Linux (V4L2) vs Windows (Media Foundation) changes the test plan.
4. **Hardware access for gates** — every gate in §4 needs the camera on a host; I won't flash anything
   without explicit approval.

## 6. Known limitations (as of audit)
- No perspective/warp hardware on T31 → perspective mode is software, YUYV, ≤640×360 at 30 fps.
- Downscale-only scaler → cropped output can't exceed crop size (e.g. no 1080p output from a TV that
  fills 1400×790 px of the frame).
- ISP colour/exposure is global → Hyperion mode affects RTSP/preview while it's on.
- Switching normal ↔ Hyperion mode re-enumerates USB (descriptor sets differ); crop/colour edits don't.
- RT5370 revision: UVC and Wi-Fi are mutually exclusive.
- Sub-100 ms latency is a target only; `low_latency` encoder mode and latest-frame delivery are the
  main levers, to be measured.
