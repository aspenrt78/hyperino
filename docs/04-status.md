# Status — 2026-12-04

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

**Open bugs found on hardware:** (A) stale bytes from the previous session at the start of
each session; (B) occasional 2-byte UVC header after EOI in 1080p MJPEG. The server's port behind
its ASMedia hub (3-9.3) never enumerates the camera; port 3-4 works.

## Not done yet

- Phase 2 leftovers: physical replug on Linux, 10-minute load test with RTSP, host suspend,
  fixes for bugs A and B, option to drop the ACM/NCM functions, `usb-role` mode names.
- Phases 3–11: RVD ISP controls (CCM, gamma, manual exposure), crop/perspective, Web UI page,
  calibration wizard, benchmarks.
- Not run: the upstream `qemu_t31x_webcam` (webcam device type) profile against the new `rwc`.
  This matters for upstreaming, not for this camera.
