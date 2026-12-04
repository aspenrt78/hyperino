# Phase 2 hardware gate — USB webcam on the Wyze Cam v3

Run this once an experimental image is on the camera (see `02-flashing-and-recovery.md`). It checks
the foundation every later phase depends on. Record results in §6; nothing beyond Phase 2 should be
built on an assumption this gate disproves.

The host is the Proxmox server. Plug the camera into it with a **data** cable. The
test runs inside the build container (LXC 160), not on the hypervisor and not in the production
Hyperion container. Once the camera is plugged in, LXC 160 gets the `/dev/video*` device passed
through, and that only touches LXC 160's config.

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

## 6. Results (fill in)

| Item | Result |
|---|---|
| Board (`soc -m`, Wi-Fi module) | |
| Image / commit | |
| Webcam off: no regressions | |
| Enumerates on Linux | |
| Formats listed = advertised | |
| 1920×1080 MJPEG: fps @ 30 / 25 / 20 / 15 / 10 | |
| 640×360 MJPEG: fps @ 30 / 25 / 20 / 15 / 10 | |
| H.264 1080p / 360p stream | |
| Decode errors | |
| Wi-Fi + Web UI during capture | |
| Recovery table (§4) | |
| CPU / free RAM during capture + RTSP | |
| Windows enumeration (optional) | |
