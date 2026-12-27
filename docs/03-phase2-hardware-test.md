# Phase 2 hardware gate — USB webcam on the Wyze Cam v3

> **Lab notes.** Written for the development setup (Hyperion and the build machine in Proxmox
> containers). The checks apply anywhere; the container steps do not.

Run this once an experimental image is on the camera (see `02-flashing-and-recovery.md`). It checks
the foundation every later phase depends on. Record results in §6; nothing beyond Phase 2 should be
built on an assumption this gate disproves.

The host is the Proxmox server that runs Hyperion. Plug the camera into it with a **data** cable. The
test runs inside the build container, not on the hypervisor and not in the production
Hyperion container. Once the camera is plugged in, the build container gets the `/dev/video*` device passed
through, and that only touches the build container's config.

## 1. With the webcam OFF (default): nothing regressed

On the camera, over SSH:

```sh
raptorctl config get webcam enabled        # expect: false (or empty = default false)
lsmod | grep g_webcam                      # expect: nothing
usb-role                                   # expect: In Host mode
pidof rvd rsd rhd                          # expect: three PIDs
```

Also check that the Web UI, live preview and RTSP all work as on upstream Thingino.

## 2. Turn the webcam on

```sh
raptorctl config set webcam enabled true
raptorctl config set jpeg fps 30            # MJPEG frame rate (upstream IP-camera default is 1)
raptorctl config set jpeg idle false        # keep the JPEG encoder running for the host
/etc/init.d/S31raptor restart
```

Expected output includes `uvc  loaded` and `uvc  advertising mjpeg=1920x1080,640x360 h264=1920x1080,640x360 yuyv= fps=…`.

```sh
cat /sys/module/g_webcam/parameters/mjpeg  # same list as advertised
usb-role                                   # In Device mode
logread | grep rwc | tail -20              # "mode: format 1 mjpeg frame 1 1920x1080 ..." lines
ping -c3 <your router>                     # Wi-Fi still up
```

## 3. Host side

```sh
lsusb | grep -i 1d6b:0102                  # "Linux Foundation ... Webcam" (thingino / Raptor Webcam)
dmesg | tail -20                           # uvcvideo: Found UVC 1.00 device Raptor Webcam
v4l2-ctl --list-devices
v4l2-ctl -d /dev/videoN --list-formats-ext # must match the advertised list exactly
```

For each advertised MJPEG size and each rate:

```sh
v4l2-ctl -d /dev/videoN --set-fmt-video=width=1920,height=1080,pixelformat=MJPG \
         --set-parm=30 --stream-mmap --stream-count=300 --stream-to=/tmp/c.mjpg
ffmpeg -v error -i /tmp/c.mjpg -f null -   # expect: no decode errors
```

`v4l2-ctl` prints the measured fps. Record it. While a stream runs, query the camera:

```sh
raptorctl rwc status
```

Check `fps_delivered`, `queue_depth` ≤ 2, and that `bad_frames`, `usb_errors` and `no_source` are 0.

## 4. Recovery behaviour

| Action | Expected |
|---|---|
| Stop the capture (Ctrl-C) | Within ~2 s the camera logs `session ended: host stopped reading`; `raptorctl rwc status` shows `state: idle` |
| Start capturing again | Streams without replugging |
| Unplug / replug the cable | `USB disconnected` then `USB connected`; capture works again |
| `/etc/init.d/S31raptor restart` during a capture | Host sees **no** disconnect; stream pauses for a few seconds and then continues |
| `killall rwc` during a capture | Watchdog restarts rwc within ~5 s; `resuming the session committed before the restart`; stream continues |
| `/etc/init.d/S31raptor webcam-stop` | Host sees the device disappear; `usb-role` back to host mode; RTSP unaffected |
| `/etc/init.d/S31raptor webcam-start` | Device reappears; RTSP never interrupted |
| Host suspend / resume | Capture app recovers after reopening the device |

## 5. Load with Wi-Fi and RTSP active

During a 1080p30 MJPEG capture, also play the RTSP main stream on another machine for 10 minutes.
On the camera, record `top -b -n1 | head -15`, `free`, and `raptorctl rwc status` at the start and
at the end.

## 6. Results — 2026-12-04, physical Wyze Cam v3

Host: Proxmox server, kernel 6.8.12, capture inside the build container through `/dev/wyzecam` (udev rule
`/etc/udev/rules.d/99-wyzecam.rules` on the host + `pct set <ctid> --dev1 /dev/wyzecam,gid=44,mode=0660`).

| Item | Result |
|---|---|
| Board (`soc -m`, Wi-Fi module) | t31x, RTL8189FTV (SDIO vendor 0x024c), GC2053 |
| Image / commit | `wyze_cam3_t31x_gc2053_rtl8189ftv_uvc`, thingino `841572b`, raptor `eea0972` + patches 0002/0003 |
| Webcam off: no regressions | ✓ `g_webcam` not loaded, `rwc` stopped; RTSP ch0 1080p30 + ch1 360p30 decode clean; Web UI 200; 55 MB free |
| Enumerates on Linux | ✓ on port 3-4 (Intel xHCI root port). ✗ on 3-9.3 (behind the board's ASMedia hub): `error -71` at SET_ADDRESS every attempt |
| Formats listed = advertised | ✓ exact: MJPG + H264 × 1920x1080, 640x360 × 30/25/20/15/10 |
| 1920×1080 MJPEG: fps @ 30 / 25 / 20 / 15 / 10 | 30.000 / 25.000 / 20.000 / 15.000 / 10.000 |
| 640×360 MJPEG: fps @ 30 / 25 / 20 / 15 / 10 | 30.000 / 25.000 / 20.000 / 15.000 / 10.000 |
| H.264 1080p / 360p stream | all 10 modes at the exact requested rate; 0 decode errors from the first SPS on |
| Decode errors | **Bug A:** every session starts with stale bytes from the previous session (partial frame / pre-SPS NALs), so frame 0 is corrupt. **Bug B:** ~1 in 150 MJPEG 1080p frames carries 2 trailing bytes (`02 80/81`, a UVC payload header) after EOI; decoders ignore them |
| Wi-Fi + Web UI during capture | ✓ (Windows run) |
| Recovery table (§4) | ✓ stop/restart capture, ✓ `S31raptor restart` (no host disconnect, 1199/1200 frames), ✓ `killall rwc` (watchdog + session resume, 899/900), ✓ `webcam-stop`/`webcam-start`. Not yet: physical replug on Linux, host suspend |
| CPU / free RAM during capture + RTSP | 1080p30 MJPEG to Windows: ~60 % idle, rvd ~24 %; 10-minute load test not run yet |
| Windows enumeration (optional) | ✓ Windows 11 "UVC Camera", 1080p30, 29.95 fps delivered, 0 bad frames / USB errors. Windows only exposes the frame server's 1080p30 to DirectShow apps |

Other observations: the gadget also exposes CDC-ACM (`ttyACM0`) and CDC-NCM (`usb0`, IPv6
link-local, all camera services reachable over it with normal auth); `usb-role` prints "unknown
mode" (GOTGCTL reads `0x0030000C` idle / `0x0011008C` in device mode) because it only knows two
exact values.
