# Status — 2026-12-04

> **Lab notes.** A running log of the development setup: Hyperion and the build machine run in
> Proxmox containers (CT 159 and CT 160), and paths, scripts and container numbers refer to that
> setup. Read it for what was tested and how; follow the [README](../README.md) and
> [host helpers](../host/) for your own install. The host scripts named here (`wyzecam-*`) are
> published as `host/hyperino-*`.

Legend: **compiled** = cross-built for the T31 · **unit** = host unit tests · **sim** = Thingino's
QEMU fork with an emulated USB host · **HW** = physical Wyze Cam v3 (nothing yet).

## Delivered

Thingino branch `feature/wyze-v3-uvc-hyperion` (on top of upstream `00414a1`). The series is in
`patches/thingino-firmware/`.

| Change | Where | Verified |
|---|---|---|
| Wyze v3 UVC configs for T31X/ATBM6031, T31AL/ATBM6031, T31X/RTL8189FTV (`GROUP=exp`); RT5370 excluded | `configs/cameras-exp/*_uvc` | compiled (T31X/ATBM6031, T31X/RTL8189FTV) |
| `g_webcam` streaming descriptors built from module params (`mjpeg= h264= yuyv= fps= yuyv_max_rate= uac=`); ep0 size budget; `uvc_bind_config` error fix | kernel patch `t31/0100` | compiled, sim |
| `S31raptor`: webcam on IP-camera builds, gadget kept across stack restarts, `webcam-start/stop/reload`, watchdog, USB-netdev refusal, opt-in serial console behind login | Raptor patch `0002` | 46/46 script tests, sim |
| `rwc`: modes read back from the gadget, ring matched by size, `--gadget-params`, no filler frames, newest-frame + pacing, host-gone / stalled-ring recovery, session resume, diagnostics counters, audio off by default | Raptor patch `0003` | 569/569 unit tests (13 new), host build `-Wall -Wextra -Wshadow` clean, sim |
| QEMU profile `qemu_t31x_ipcam_uvc` | `configs/cameras-testing` | sim: **21/21**, MJPEG and H.264 frames byte-identical to the encoder |

**This camera:** the boot logs on its wz_mini SD card show RTL8189FTV Wi-Fi and a GC2053 sensor,
so the image is `images/thingino-wyze_cam3_t31x_gc2053_rtl8189ftv_uvc.bin` (16 MB, sha256
verified; contains `8189fs.ko`, `g_webcam.ko`, `rwc`). T31X is inferred, because Thingino's only
Wyze v3 profile with this Wi-Fi chip is T31X. Confirm it with `soc -m` once the camera runs upstream
Thingino. The ATBM6031 image also in `images/` is **not** for this camera.

Size (ATBM6031 build): kernel 1335 KB (+14 KB vs stock), rootfs 5512 KB (+120 KB); 8.7 MB data
partition left.

## Found and fixed along the way

- 64-bit division in the kernel module (`__udivdi3`). Caught by the cross build, not by review.
- The upstream webcam init script spawned a passwordless root shell on the USB serial gadget.
- Upstream `rwc` queued 1-byte filler payloads (broken JPEGs on the host), ignored the
  negotiated frame rate, and read frames in sequence, so latency could build up.
- Debian 13 needs `python3-setuptools` + `python3-dev` for Thingino's U-Boot build (not in its
  dependency list).

## Hardware (2026-12-04)

The camera went stock Wyze → upstream Thingino (`firmware-2026-11-05`, via the
wltechblog installer run backup-only first) → this UVC build (`sysupgrade -B`, settings kept).
Backups: `backups/wyzev3-stock-flash-WYZE_BACKUP_dfoaPM/` (stock, per-camera) and
`backups/thingino-upstream-20261204/` (upstream Thingino), each also on the build box and SD card.

**HW-verified:** all 20 advertised modes stream on Linux at exactly the requested rate; Windows 11
works; recovery from capture stop, stack restart, rwc kill and webcam off/on. Full results in
`03-phase2-hardware-test.md` §6.

**Bugs found on hardware, fixed and re-verified (thingino `64a30b5`, 2026-12-05):** (A) stale
bytes from the previous session at session start, caused by bulk hosts reading the instant
COMMIT completes, before rwc tears the old stream down. Fixed in rwc, which now stops on a new
PROBE (Raptor patch 0004). (B) a 2-byte UVC header after the JPEG EOI when a frame ended on a
packet boundary. Fixed by a ZLP at the end of bulk frames (kernel patch t31/0101). H.264 sessions
now start on SPS/PPS/IDR. Re-run: 20 modes plus 5 back-to-back repeats, all PASS (0 lead bytes,
0 bytes after EOI, 0 undecodable frames, exact frame counts).

**Open (important): warm reboot while a USB host is attached lands in the boot-ROM USB boot
mode** (`a108:c309`, "Ingenic USB Boot Device") instead of booting from flash. The flash was
intact (read back with `thingino-dfu` and compared: boot/kernel/rootfs identical to the image).
A cold replug booted normally. Theory: the host still holds the gadget's link, so it enumerates
the boot ROM within its USB-boot window. Candidate fix: soft-disconnect the gadget and wait ~2 s
before any reboot. Recovery if it happens: unplug and replug; or `thingino-dfu` on the Proxmox
host (`/root/thingino-dfu/`) to read or write the flash over USB.

The server's port behind its ASMedia hub (3-9.3) never enumerates the camera; port 3-4 works.

**Fixed (thingino `2544290`, flashed 2026-12-05): the gadget sometimes stayed soft-disconnected
after `webcam-stop`/`webcam-start`.** DCTL (0x13500804) kept SftDiscon=1 because the dwc2 driver
ignores `soft_connect` (its pullup bails on its plugin/lx_state bookkeeping). S31raptor now reads
DCTL after writing `soft_connect` and sets or clears the bit itself (Raptor patch 0005). Script
tests 46/46. On the camera, a dry run with writes stubbed left a correct DCTL alone and proposed
the right correction for a mismatch. The original intermittent failure has not been reproduced on
the new build yet.

**Warm-reboot mitigation in the same build:** `K10raptor-webcam` stops the webcam and waits 2 s
on reboot (rcK) and sysupgrade (stop_services). The flash itself ran under the *old* firmware's
sysupgrade, yet both warm reboots (post-flash and config-restore) booted from flash normally,
so the hazard is intermittent and the fix is not proven by this. After the flash: MJPEG
640×360 at 29.9 fps to production Hyperion, 0 bad frames, 0 USB errors, and the host kick fired
by itself.

## Production Hyperion (LXC 159), 2026-12-05

Hyperion 2.2.1 captures the camera: MJPEG 640×360 @ 30, `multicolor_mean` mapping, WLED output
unchanged. Backup of the previous config is `/root/.hyperion/db/before-wyzecam.db` in CT 159.
A test instance in LXC 160 measured 2.7 % of one core and 25 LED updates/s (smoothing rate).

LED layout (set 2026-12-05): ceiling cove, 88 LEDs. Counts from the user: 6 front wall left of
the TV, 17 back wall, 7 front wall right of the TV; the 58 left over are assumed to be 29 per
side wall. It is mapped as one loop around the picture: front-left = top edge centre to left,
left wall = left edge top to bottom, back wall = bottom edge, right wall = right edge bottom to
top, front-right = top edge right to centre. Each edge region is 12 % deep. The previous layout (a
left half / right half split) is in `backups/hyperion/leds-before-20261205.json`, with the script
`hyp_prod_layout.py`. Camera mounted on the ceiling 2026-12-05: picture rotated 180° in the camera
(`[image] hflip = 1`, `vflip = 1`, saved). Hyperion crops to the TV with a rectangle inside the
screen (640×360 capture: left 58, right 73, top 100, bottom 40). Without the crop the LEDs
sampled the walls they light and locked onto green. The wide lens bows the screen edges, so the
rectangle trims some of each edge. Barrel/perspective correction is Phase 4. The camera OSD
(time, "Camera", uptime, logo) falls outside the crop.

Host plumbing (on the Proxmox host):
- `/etc/udev/rules.d/99-wyzecam.rules`: matches 1d6b:0102 "Raptor Webcam" index 0, creates
  `/dev/wyzecam` with mode 0666, and runs `/usr/local/sbin/wyzecam-hotplug`.
- `/var/lib/wyzecam/video0`: a persistent char node (81:0, owned 100000) that LXC 159 and 160
  bind-mount as `/dev/video0` (`lxc.mount.entry … optional` plus `lxc.cgroup2.devices.allow:
  c 81:* rwm`). Binding the devtmpfs node goes stale on every camera re-enumeration, and
  Proxmox `devN` passthrough stops the CT from starting without the camera, hence this node.
- `wyzecam-hotplug` rewrites the node if the camera's number changes, and starts
  `wyzecam-hyperion-kick`, which toggles Hyperion's V4L component through its JSON API.
  Hyperion does not reopen a V4L2 device that went away. Verified: capture resumes on its own.
- Original CT 159 config: `/root/159.conf.before-wyzecam`.

**10-minute load test (HW, 2026-12-05, `2544290`):** UVC MJPEG 640×360@30 into production
Hyperion while an RTSP client pulled ch0 (H.264 1080p30, TCP) for 600 s. 20 samples, one every
30 s: rwc delivered 28.9–31.0 fps (instantaneous), with 0 drop_stale/drop_rate/drop_busy, 0 bad
frames, 0 USB errors, 0 host timeouts, 0 source stalls. Camera CPU about 72–78 % in total (rvd
about 21 %, rwc 2–3 %), load average 3.1–4.1. ffmpeg exited 0. A separate 10 s probe counted
301 frames at 1920×1080. RTSP (rsd) shows about 0 % CPU because it forwards the encoded
stream without re-encoding.

**Day/night must stay off for Hyperion.** In the dark room the AE luma sits around 31, against
ric's night trigger of 20. An exposure sweep (ae_comp 100) tipped it into NIGHT mode (IR-cut out,
850 nm LEDs on, greyscale picture), and a dark film scene could do the same. Set `[ircut] mode =
day` (saved). Auto-exposure is also wrong for this use: it brightens dark scenes, so the LEDs do
not dim with the picture. Fixed, calibrated exposure is the main Phase 3 item. The sweep's
numbers were dominated by the TV content changing and are not usable.

## Fixed exposure and white balance (thingino `2eef59d`, HW 2026-12-05)

New: raptor-hal patch 0001 (`isp_get/set_ae_manual` over T31 Get/SetAeAttr) and Raptor patch
0006 (`rvd get-ae-manual`, `rvd set-ae-manual`, and `[image] ae_it/ae_again/ae_dgain/ae_ispdgain`
plus `wb_mode/wb_r/wb_b` applied at startup). Unit tests 569/569. Cross-build clean.

Measured on the camera:
- Units: `it` is sensor lines, about 28 µs per line (194 lines = 5432 µs). Gains read 1024 = 1×.
- Manual integration time works. **Manual gains do not:** with the manual flag set, AE kept
  moving analog and ISP gain (readback 2352–6640 with 1024 requested). Gains are pinned with
  `max_again = 0` / `max_dgain = 0` instead, which holds total gain at 1× (256).
- In auto, over 90 s of TV, AE ranged 4.2–32.8 ms and 1–2.3× gain. AWB swung r 291–661,
  b 326–762.
- A clip metric of max(R,G,B) ≥ 250 is wrong for this: saturated colours (a blue umbrella) hit
  255 on one channel only. Use all three channels ≥ 245 for blown whites and luma for peaks.
- Applied and saved on the camera: `ae_it = 200` (5.6 ms), `max_again = 0`, `max_dgain = 0`,
  `wb_mode = manual`, `wb_r = 492`, `wb_b = 412` (median AWB over the 90 s). 40 s of TV at
  this setting: luma peak max 214, 0 % blown. At 8.3 ms a bright sky scene blew 1.7 %. Verified
  across `rvd restart`: both "fixed exposure" and "fixed white balance" are logged and applied.
- **Glare:** the darkest part of the TV area (a black bar) read 73/255 with the cove lit blue.
  The LED strip is in the top corners of the frame, shining into the lens. Blacks come out grey,
  so the LEDs never go fully dark. Needs a lens hood/shade or a black-level offset (Phase 7).
- 5.6 ms is not a whole 120 Hz period. If the TV backlight uses PWM, banding or beat may show.
  Not measured yet.
- WB is the scene median, not a white reference. Calibrate against a white/grey test pattern
  in Phase 7.

**RGB bar test pattern (HW, same night, room lights off):** at `ae_it = 200` (5.6 ms) the
full-screen green bar blew out to white (255,249,255) and the fogged lens spread the glare.
Sweep on the static bars (it → red / green / blue bar mean RGB): 140 → (200,11,0) /
(48,255,0) / (42,56,255); 100 → (185,8,0) / (46,255,0) / (41,48,255); 50 → (154,1,0) /
(42,247,0) / (33,36,245). Set **`ae_it = 110` (3.1 ms)**, below where green blows out and
with margin for full white. The LEDs then matched the bars: left wall red, top green, right blue.
The lens has internal condensation (fog that does not wipe off). It hurts mostly when the
room's own white lights are on. Drying is pending.

**White balance calibrated on a colour-bar chart (2026-12-05, room lights off):** the 75 % white bar converged to neutral 101/101/101 at `wb_r = 541`, `wb_b = 401` (from 492/412), saved. Bars then read (RGB): white 102/102/102, yellow 138/145/0, cyan 65/205/172, green 54/240/0, magenta 195/7/223, red 170/0/0, blue 42/13/187. All hues correct, and the ISP renders colours brighter than white. The small red lift in cyan, green and blue is probably scatter from the fogged lens. Re-check after drying.

**Hyperion signal detection on (2026-12-05):** V4L `signalDetection` with R/G/B thresholds 25 %,
region 0.1–0.9 × 0.1–0.9, `noSignalCounterThreshold` 200 (about 7 s). It should drop the camera
input, and with it the LEDs, when the TV is off. TV off with the white room lights at 100 % read
mean RGB 65/40/20 at 5.6 ms, which is lower at 3.1 ms. Verified with the TV off and the room lights off: screen mean 1/1/1 (max 4), "Signal lost" at 05:17:34, V4L inactive. TV off with the white cove lights on: reflection read mean 50/25/8, max 94/77/59, which counted as signal at 25 %. Thresholds were raised to R 45 / G 40 / B 35 % for that case (V4L went inactive), then set to **10 % on all three**: the user does not use the cove lights while watching with the ambilight, so dark scenes keep the LEDs on and only a truly black screen (TV off, lights off: about 1 %) switches them off. With the cove lights on and the TV off, the LEDs will glow faintly.

**Warm-reboot hazard: the USB-drop theory is probably wrong.** On this flash the first boot was
fine, but the config-restore `reboot` (S37cfg-autorestore, which runs rcK and so K10) landed in
boot-ROM USB mode again. `thingino-dfu -b --reboot` (bootstrap U-Boot over USB, then reset) then
booted from flash normally *with the host attached*. A reset under an attached host is
therefore not enough to cause it. New theory: the Linux reboot path leaves the SPI flash in a
state (for example 4-byte or QPI mode) that the boot ROM cannot read, so it falls back to USB
boot. Remote recovery without a replug: `thingino-dfu -b --reboot` on the Proxmox host
(`/root/thingino-dfu/thingino-dfu-linux-x86_64/`).

## Not done yet

- Phase 2 leftovers: physical replug on Linux, host suspend, option to drop the ACM/NCM
  functions, `usb-role` mode names, verifying the warm-reboot fix.
- Phases 3–11: RVD ISP controls (CCM, gamma, manual exposure), crop/perspective, Web UI page,
  calibration wizard, benchmarks.
- Not run: the upstream `qemu_t31x_webcam` (webcam device type) profile against the new `rwc`.
  This matters for upstreaming, not for this camera.

## Latency (HW, 2026-12-05)

Loop measured by `latency.py`: Hyperion colour priority → WLED (DDP over Wi-Fi) → cove LEDs
→ seen by the camera in the frame's top-left corner → UVC MJPEG 640×360@30 → ffmpeg on LXC 160,
with arrival times taken on the host. This is the same chain as TV → LEDs except Hyperion's
image processing (a few ms). 10 on and 10 off transitions each:

| Hyperion smoothing | LEDs on (median, range) | LEDs off (median, range) |
|---|---|---|
| decay, 300 ms, 25 Hz (current) | 321 ms (286–369) | 351 ms (331–374) |
| off | 156 ms (133–178) | 148 ms (131–156) |
| decay, 120 ms, 25 Hz (set 2026-12-05, user OK) | 204 ms (183–216) | 231 ms (215–271) |

So the hardware chain is about 150 ms and smoothing adds about 170–200 ms. The camera delivered
frames every 33.3 ms throughout.

**Flicker (HW, 2026-12-05):** paused full-white screen, 90 UVC frames per exposure, TV centre:
frame-to-frame std of the mean / mean and moving row-profile residual (banding).
3.1 ms: 0.02 % / 0.04 %; 8.3 ms: 0.01 % / 0.02 %; 1.7 ms: 0.02 % / 0.06 %. No flicker: the TV
backlight is steady at its current brightness. Re-check if the TV backlight is turned far down,
because some panels switch to PWM dimming there.

## Phase 4: lens + perspective rectification (thingino `3b26a0c`, HW 2026-12-05)

**Calibration** (white full screen, room lights off, `backups/hyperion/calibration/`):
- Edges: the sharpest brightness step on scan lines (`tvedges.py`). A threshold took in the glow
  above the panel. The bottom edge only spans x 380–1530, because outside that the scan follows
  the slanted sides.
- Lens: one-parameter division model about the frame centre, normalised to the half diagonal
  (`tvfit.py`). **k = −0.4313** straightens all four edges to rms 1.6/1.1/1.3/1.6 px
  (top/bottom/left/right). Freeing the centre and k2 at once collapsed the fit.
- Corners (camera image, fractions): tl 0.02644,0.28770 · tr 0.96576,0.28449 ·
  br 0.81914,0.87977 · bl 0.17651,0.89684. The inverse lens is the closed-form root of
  ru = rd/(1 + k rd²). Fixed-point iteration was 7 px off at the top-left corner.
- Checked on a colour-bar frame and on a stripe pattern (`tvwarp.py`): bars and stripes come
  out straight and upright, edge to edge.

**Firmware:** Raptor patch 0007. rvd `[rect]` reads NV12 from stream 1 (640×360, framesource
depth held), remaps it through a LUT (bilinear, 8.8 fixed point) to 160×90 packed YUYV on ring
`rect`, and rwc offers it via `[webcam] yuyv_streams = rect`, so g_webcam advertises
`yuyv=160x90`. Unit tests 576/576 (7 new, ASan/UBSan). The C LUT matches the Python reference
to within 0.018 px (in 1920×1080 pixels).

**On the camera:** `[rect]` enabled with the values above. Host capture of YUYV 160×90: 60
frames in 2.1 s, the picture straightened. Production Hyperion now uses YUYV 160×90 @ 30,
sizeDecimation 1, crop 0 (previous grabber settings in
`backups/hyperion/grabberV4L2-before-rect.json`). rwc: 29.9 fps, 0 bad frames, 0 USB errors.
CPU: rvd about 31 % (was about 18–21 %), total about 35 %.

The flash again landed in boot-ROM USB mode on the config-restore reboot. `thingino-dfu -b
--reboot` recovered it remotely (second time).

**Washed-out LEDs (2026-12-05):** the lens fog lifts black to about 50/255 in the
straightened view. With `multicolor_mean` that grey mixes into every LED zone, and Hyperion
then pushes the result toward white: the top-edge LEDs read 255/255/255 on a dark teal/red
scene. Tuned on a paused colourful frame (320×180 straightened; "black" = darkest 5 %, "colour"
= the 30 % most chromatic pixels):

| ISP bri/con/sat | black | colour sat | clipped (max ch ≥ 250) |
|---|---|---|---|
| 128/128/128 (default) | 87/56/78 | 0.73 | 20.8 % |
| 105/128/128 | 34/11/30 | 0.82 | 6.1 % |
| 105/128/155 | 54/12/39 | 0.95 | 18.8 % (single channels of strong colours, not white) |
| 115/140/150 | 70/25/54 | 0.90 | 26.1 % |

Set **`brightness = 105`, `saturation = 150`** (contrast 128), saved. Hyperion LEDs on the same
frame afterwards: mean saturation 0.79, 0 of 88 near-white. Raising contrast mostly added
clipping. Drying the lens should lower the black floor further; re-tune after that.

**Exposure trimmed to `ae_it = 90` (2.5 ms), saved,** after the user saw pale highlights on a
fluid-sim video. An interleaved A/B over 70 s of playing video (bright-area min/max ratio, where
lower = more saturated): 3.1 ms 0.10, 2.2 ms 0.07; no blown whites at either. Part of the
paleness is the video's own white-hot cores.
At 2.5 ms the user confirmed the white wash is gone but the LEDs are too dim, so Hyperion
`brightnessGain` went 1.0 → 1.5 (previous colour block in
`backups/hyperion/color-before-gain.json`). Camera exposure stays at 2.5 ms.
The user meant the video feed, not the LEDs: `brightnessGain` reverted to 1.0, and exposure set
to **`ae_it = 100` (2.8 ms)**, between 3.1 ms (slightly pale highlights) and 2.5 ms (too dark).
The darker feed is mostly the ISP brightness offset (128 → 105, which removes the haze but
lowers mid-tones too), not exposure. The proper tool is an ISP gamma/tone curve that lifts
mid-tones and leaves black and highlights alone (Phase 3 gamma control, not built yet).

**Brightness/saturation backed off to 120/135 (saved).** On a dark storm frame (user: "green
pasture with a storm rolling in", paused), 105/150 turned the sky deep navy with no red at all
(sky mean RGB 1/21/84). ISP brightness shifts luma only, so on dark, nearly neutral scenes the
chroma that is left dominates and greys turn blue; saturation 150 adds to it. Sky at 128/128:
31/62/107; at 118/128: 13/41/82. 120/135 is the compromise between haze removal on bright,
colourful content and natural colour on dark, muted content. The real fixes are drying the lens
and a tone curve (Phase 3), not a luma offset.

## Tone and white balance on a bars + grey-wedge chart (HW, 2026-12-05)

The chart has colour bars over a 12-step grey wedge (straightened view, 640×360). At
120/135/2.8 ms the wedge showed **crushed shadows** (steps 0–2 all black), **dim whites** (top
step about 113) and a **magenta cast** on greys (G low). Colours rendered far hotter than white
(magenta B 255, green 224 while white about 85).
- Exposure alone barely helped: 2.8 → 4.5 ms raised the top step only 113 → 130, with the top
  three steps flattening.
- **`drc_strength` is the tone curve:** 0 → wedge 12…120, 128 → 16…123, 255 → 42…191 (lifts
  mid-tones and whites, and black too).
- Balanced against the luma offset: drc 240 + brightness 116 → wedge 18…165, every step
  distinct.
- White balance re-converged on wedge steps 7–10: **wb_r 459, wb_b 348** → greys 148/148/148.
  The 541/401 from the colour-bar "white" (a region under YouTube's pause overlay) was wrong.
- Saved: `ae_it = 130` (3.6 ms), `brightness = 116`, `saturation = 128`, `drc_strength = 240`,
  `wb_r = 459`, `wb_b = 348`. Bars then: white 140/144/140, yellow 182/202/0, cyan 76/255/252,
  green 84/255/0, magenta 235/38/255, red 239/7/0, blue 54/28/252. The darkest wedge steps
  lean warm (black about 37/17/1). Verified across `rvd restart`.

**Hyperion input dropout:** at 07:02:47, during rapid ISP changes, Hyperion marked V4L
inactive with no "Signal lost", switched the LEDs off and stopped reading (rwc: "host stopped
reading"). It does not restart the grabber by itself. Toggling the V4L component recovered it.
Forcing a dark picture for 18 s did not reproduce it. Candidate mitigation: a watchdog that
toggles V4L when the component is enabled but rwc is not streaming. Note that the grabber
keeps reading through a normal "Signal lost".

**Dark greens on the LEDs (2026-12-05):** on a daylight field the camera feed was a fair mid
green but the LEDs were very dark green. Hyperion gamma 2.2 (all channels) maps 40 % → 13 %.
WLED applies no gamma in realtime mode (`if.live.no-gc = true`), so there is no double gamma.
Hyperion gamma set to **1.6** on R/G/B (40 % → 23 %). Previous colour block in
`backups/hyperion/color-before-gamma.json`.

**LEDs stuck on WLED orange from 07:02 to about 07:40 (found from the user's report).** When the
V4L input dropped at 07:02:47, Hyperion paused ("No source left → switch LED-Device off") and
the WLED REST call handed WLED back its own state (orange 255/160/0, live false). Toggling V4L
back on restored the input, but **the LEDDEVICE component stayed disabled**: Hyperion computed
correct colours and sent nothing, so WLED showed orange. Enabling LEDDEVICE fixed it at once
(WLED live: DDP from the Hyperion container). `componentstate` needs no auth on the HTTP JSON-RPC.
`/usr/local/sbin/wyzecam-hyperion-kick` on the host now also switches LEDDEVICE on after the V4L
restart (backup `/root/wyzecam-hyperion-kick.bak`). The tone and gamma feedback in this window
was judged from the web preview, not the room.

**TV off → room orange.** The Hyperion WLED device had `restoreOriginalState: true`: when the
last source goes (TV off → signal lost), Hyperion hands WLED back its pre-streaming state, which
is on and orange (255/160/0). Set `restoreOriginalState: false`, `stayOnAfterStreaming: false`
(previous device block in `backups/hyperion/device-before-restore-change.json`). The room then
read 0/0/0 at the ceiling corners with the TV off.

**Reflection test (TV off):** the screen read 0/0/0 in the straightened view with the LEDs off,
full blue or full white, so LED light does not feed back through the screen at current camera
settings. A black screen on a TV that was on also read about 1/0/1. Blue in near-black
content was attributed to faint tints boosted by gamma 1.6; Hyperion gamma set to **1.8**.

**LED layout changed to three edges (user request, 2026-12-05):** the cove strip no longer uses
the top of the picture. LEDs 0–34 (front-left 6 + left wall 29) take the left edge top→bottom,
LEDs 35–51 (back wall 17) the bottom edge left→right, and LEDs 52–87 (right wall
29 + front-right 7) the right edge bottom→top. Depth 12 %. Previous layout in
`backups/hyperion/leds-before-3edge.json`.

**LEDs dead overnight: rwc ended the session on a host stall (found 2026-12-05 13:36).** At
11:47:53 the camera's UVC requests were cancelled (`VS request completed with status -131`)
and rwc logged `session ended: host stopped reading`: no buffer had come back from the host
for 2 s. The Proxmox host logged no USB error (load average about 7). rwc's host timeout
dropped the commit, and a bulk host that only paused never commits again, so Hyperion kept
`/dev/video0` open and waited forever (V4L priority inactive, no "Signal lost"). Recovered
at 13:37 with `wyzecam-hyperion-kick` (new COMMIT, streaming at once).
Fix (raptor `a8a546d`, thingino patch 0008, `dc4cc12`): on a host timeout rwc keeps the commit,
stops the stream, and the 2 s refresh restarts it until the host takes buffers again ("host
reading again"); logged once per stall. A new PROBE, STREAMOFF or disconnect still ends the
session. Compiled; the stall itself cannot be reproduced on demand.
Flashed 2026-12-05 17:32 (user approved, image sha256 `80b499cc…1eb3`); both warm reboots
booted from flash, raptor.conf unchanged (md5 match with `backups/raptor.conf.20261205-pre-0008`).
HW check: V4L off 10 s → rwc logged one `host stopped reading; restarting the stream until it
does` and retried quietly; V4L on → new PROBE/COMMIT, streaming at once, Hyperion active.

## Phase 5: Webcam / Hyperion web page (thingino `a2b20a9` + `623197e`, HW 2026-12-05)

Streamer > Webcam / Hyperion (`/streamer-hyperion.html`, backend `/x/json-hyperion.cgi`):
corner editor over the ch1 picture with a lens slider, a browser-side preview of the 160x90
straightened view (JS port of `rvd_rect_map.c`, matches the C table to 0.002 px), live
exposure / brightness / saturation / DRC / WB sliders, USB/Hyperion status (host stalls
included), and Save. Raptor patch 0009 adds `rvd get-rect` / `set-rect`: the new table is
built on the control thread and swapped in between frames; a geometry with no usable mapping
is refused and the old view stays. Unit tests 580/580.
Writes need `Content-Type: application/x-hyperion-form` (CSRF guard; uhttpd does not pass
custom headers such as X-Requested-With to CGIs, so the first build refused every write).
HW (flashed 19:13, user approved): set-rect live at 30 fps with no USB interruption and no
host stall; degenerate corners refused; CGI GET/POST over HTTPS with the API key; plain form
POST → 415; Save rewrote only changed keys. The `623197e` CGI/JS fix was copied onto the
camera's /var/www for this test and is in the next build. Not yet tried: dragging in a browser.

## Phase 7: colour calibration wizard (thingino `f502079`, raptor patch 0010; built, not yet on HW)

**Hyperion decodes the camera's YUYV as limited range** (measured: camera rect ring vs Hyperion
imagestream on live content, `Y_hyp ≈ 1.14 Y_cam − 15`, three trials; BT.601 limited is
1.164 / −18.6). The raw full-range view therefore loses everything below ~16 and clips above
~235. A calibrated view is encoded limited range so Hyperion decodes the intended colours.

rvd `rect-cal` (`rvd_rect_cal.c`, unit tested): calibration file `/etc/raptor-rect.cal` applied
to the 160x90 view only: black and gain grids 16x9 (black level + flat field), per-channel tone
LUTs to linear light, 3x3 colour matrix, output gamma and range. Integer path. `load [path]`
(another path is a trial; `[rect] cal` keeps naming what a restart loads), `on`, `off`, `status`.

Wizard (`/streamer-hyperion-cal.html`, maths in `/a/hyperion-cal.js`): exposure so white does not
clip → 22 patterns → fit (TV gamma estimated by best colour fit) → trial live → verify through the
corrected view decoded as Hyperion does → save / compare / discard. Patterns by pattern screen
(`/hyperion-pattern.html`, synced with acks) or by hand (slideshow `?manual=1`, downloadable PNGs).

Simulated-camera test (vignetting 30 %, tint, crosstalk, black floor, TV gamma 2.4, noise):
JS-predicted mean error 70.5 → 0.4 code values (gamma found 2.45); the C apply decoded as Hyperion:
mean 1.8, worst 5; edge-band brightness spread on grey 12 → 3. Unit tests 587/587. CGI endpoints
checked against fake raptorctl/ringdump (a rejected trial no longer replaces the accepted one).

**Flashed `e5ca79f` (2026-12-05 20:27, user approved).** Warm reboots fine; raptor.conf unchanged.
HW: pattern page and wizard served (an earlier "200" for the pattern page was uhttpd's redirect
to the preview for a missing page). `rect-cal load` of the simulated-camera file applied live at
30 fps, no host stall; a bad file refused with its reason; off works. rvd CPU 29–30 % off,
31 % on. The pattern token flow (link, hello, ack, wrong token 403) checked with the camera's
BusyBox sh. Not yet run: the wizard on the real TV, and casting to the Google TV.
Builds: plain `make` is clean + full build (~14 min); for package-only changes use
`make rebuild-thingino-raptor` then `make fast` (to be verified against a full build's image).

**Capture stall watchdog (2026-12-07).** At 03:35 Hyperion logged "Frame too small: 0 != 28800"
and its V4L capture stopped: `/dev/video0` stayed open but nothing was read (camera dwc2 IRQs
flat, V4L priority 240 inactive, WLED off). The camera never re-enumerated, so the udev kick did
not run and the LEDs were dark until 21:32, when `wyzecam-hyperion-kick` by hand fixed it at once.
The host now runs `wyzecam-watchdog.timer` (every 30 s) → `/usr/local/sbin/wyzecam-watchdog`:
if the camera is attached and Hyperion's V4L component is enabled but the uvcvideo frame counter
(`/sys/kernel/debug/usb/uvcvideo/*/stats`) has not moved for two checks, it runs the kick (at
most once per 5 min) and logs `capture stalled` under tag `wyzecam`. The camera keeps sending
frames with the TV off, so a dark screen is not a stall. Tested live and with a simulated stall.

**Lower LED latency (2026-12-09).** Hyperion smoothing changed from decay 120 ms / 25 Hz to
`linear`, `time_ms` 50, `updateFrequency` 50 (backup: CT 159 `/root/.hyperion/db/before-latency.db`).
Hyperion 2.2.1's decay mode kept sending exactly 25 updates/s to WLED whatever
`updateFrequency` said (measured with tcpdump: 40.0 ms gaps). Linear mode sends at the set
rate (20.0 ms gaps), and WLED shows 51-55 fps. Settings over HTTP JSON-RPC need a token; a login
on the raw JSON port 19444 with the instance format `{"instances":[{"id":0,"settings":{...}}]}`
works. Camera side was already minimal: rwc keeps 2 gadget buffers, and the GC2053 is capped at
30 fps on T31.

**Casting the pattern screen (2026-12-10).** Patterns cast to the Google TV (DashCast) stayed
blank: `hyperion-pattern.js` awaited `requestFullscreen()`, which never settles on a cast
receiver. Fixed by not waiting for it (patch 0020); with that change on the camera, a full
calibration run over the cast screen worked. The browser wizard's own Cast button still reports
"no cast device" on plain HTTP (the Presentation API needs a secure context); not yet resolved.

**EOF on bulk payloads; USB host status (2026-12-11).** The host's uvcvideo stats counted 60
frames/s while the camera sent 30. Cause: the gadget set `UVC_STREAM_EOF` only when the rest of
a frame fitted in one 512-byte request, but a bulk payload spans requests up to 16 KiB, so frames
never carried EOF and the host completed each one only when the next frame's FID toggled: one
frame (33 ms) late, and counted twice. Kernel patch 0102 decides EOF against the payload size.
Separately, the Webcam / Hyperion page said "USB host: not connected" while streaming: rwc missed
the gadget's one-off CONNECT event after a restart; it now treats any host request as connected
(Raptor patch 0011). Both compiled into a clean build (image sha256 e5200bf0…).

**Flashed 2026-12-12 00:04** (`sysupgrade -B`, booted normally, no boot-ROM). **HW:** host
uvcvideo now counts 30 frames/s and 2 payloads per frame (was 60 and 3), 0 errors; rwc reports
`connected: true`; Hyperion reopened the camera on its own (udev kick). `raptor.conf` survived
byte-identical, but **`/etc/raptor-rect.cal` was lost**: `sysupgrade -B` keeps only what
`/etc/cfg-backup.list` names. Restored from the PC backup; `/etc/raptor-rect.cal` is now in the
list (patch 0024; about 22 KB of the 64 KB backup partition, gzipped). The list was also edited
on the camera, because the backup runs from the firmware being replaced. Latency not yet
re-measured.

**Latency after the EOF fix (HW, 2026-12-12, 11:40).** `latency.py`, 10 on and 10 off each,
measuring region moved to the top-right wall (`crop=40:60:600:20`; the new camera does not see
the old region's LEDs), daylit room, TV off:

| Hyperion smoothing | LEDs on (median, range) | LEDs off (median, range) |
|---|---|---|
| off | 149 ms (110–174) | 148 ms (120–179) |
| linear, 50 ms, 50 Hz (current) | 156 ms (134–170) | 178 ms (163–193) |

Against 12-05 with smoothing off (156 / 148 ms) that is no clear gain, not the expected 33 ms.
The comparison is not clean: different camera, a wall lit by the LEDs instead of the LEDs
themselves, daylight. The EOF fix itself is confirmed (host frame count 30/s, was 60/s), but an
end-to-end saving is not shown. An A/B on the same camera and region is needed to settle it.

The new camera's `[jpeg]` section had no `fps = 30 / idle = false` (the old camera's config had
both), so the JPEG channels run at 1 fps and the webcam's MJPEG modes stall ("ring jpeg1 stalled,
reattaching"). Hyperion uses YUYV and is unaffected. Set temporarily for this test, then restored.

**MJPEG webcam modes (HW, 2026-12-12 12:04).** Flashed sha256 393811ad…: rwc now registers as a
reader of the ring it streams (`rss_ring_acquire`), so on-demand JPEG channels encode for it
(Raptor 0012), and the JPEG channels default to 30 fps when `[webcam]` is enabled (Raptor 0013).
Over USB: MJPEG 640×360 30.0 fps, 1920×1080 30.1 fps, no stalls; rvd logs the JPEG channel
starting with 1 consumer and stopping when rwc leaves. The flash kept `raptor.conf` and
`raptor-rect.cal` byte-identical by itself (patch 0024); the first boot restores the config and
reboots once more, as designed.

**Black bar detection (2026-12-12).** Bars filmed off a TV are not black (about 70/255 in
daylight: panel glow, the room reflected in the screen), so Hyperion's 5 % border detection never
fired. Raptor 0014 finds them by stillness instead: per row and column of the [rect] view, the
drift from the line's long-term mean (after an affine fit, so LED light reflected in the screen
cancels) over its frame-to-frame noise. Real capture: bars 0.3–1.7, moving film 20–44. A bar
needs 10 s of stillness, a moving centre (a paused picture adds none), every line darker than
the picture, and since Raptor 0015 a matching bar on the opposite side; it goes in the frame its
area moves. Bars are painted Y 0 so Hyperion's own detector takes over. Off by default
(`[rect] bars`, `raptorctl rvd rect-bars`, switch on the Webcam / Hyperion page).
**compiled, unit (11 tests; 597 Raptor tests pass), replayed** on real captures: the film's bars
found (top 11, bottom 10 of 90), none on an animated menu. **HW:** flashed (sha256 96f8a5a9…);
rvd CPU 33 % → 42 % of a core with detection on. Before 0015, a full-screen picture with a dark
vignette on the left got a 6-column bar for a while; that case is now a unit test, not yet
re-seen on the TV. Not yet watched with a letterboxed film on the TV.

**Bars on the TV: lit by the film (2026-12-12).** With a bright letterboxed film on, 0014/0015
found nothing in over a minute. The film's light spills into its bars: they flickered 5–30× their
own noise (the morning film's bars: about 1×) and jumped between about 20 and 60 with every cut
between dark and bright scenes, while still far darker than the picture. Raptor 0016 measures
each line's drift against the centre's as well; that found the bars (top 12, bottom 9) after
20 s on the TV, but lost the bottom one a few minutes later at a cut and could not get it back.
Raptor 0017: stillness is that relative drift averaged over ~4 s, under 0.10 (five real
captures, including a minute of tonight's cuts: bars ≤ 0.09, picture lines ≥ 0.12); a bar gives
way only where something moves and the line turns as bright as the picture, so dark content
under a bar (subtitles, a dark scene) stays black at no cost to the LEDs; a line that moves
starts its count again. **unit** (13 tests: lit bars, and lit bars through cuts, each fail on
the code before; 601 Raptor tests pass), **replayed** (all five captures: the two films' bars
found and kept to the end; none on the poster or the long capture). **HW:** flashed (sha256
da76e502…), config and calibration kept; on the film, 12/9 found 18 s after switching on and
unchanged for the next 3 minutes; the 300 frames Hyperion read had both bars at luma 0, chroma
128. Not yet seen: a switch from letterboxed to full-screen content on the TV (a unit test
covers it), and the dark-vignette case from 0015.
