# Backup, flashing and recovery — Wyze Cam v3 UVC firmware

These images are **experimental**. Nothing here has been run on a physical camera yet. Read the
whole page before flashing anything. Nobody flashes your camera without your go-ahead; these steps
are yours to run.

## 0. What you need

- A **data-capable** micro-USB cable. The cable that came with the Wyze v3 is power-only.
- A FAT32 microSD card (32 GB or smaller is the safe choice for U-Boot).
- The camera's Wi-Fi network name and password; a full flash resets the configuration.
- The image built for **your board revision** (see §1).

## 1. Identify the board revision

All documented Wyze v3 PCBs use SDIO Wi-Fi, so any of them can keep Wi-Fi while acting as a webcam.
The image must still match the SoC and Wi-Fi chip.

**Already on Thingino:** log in over SSH and run:

```sh
soc -m                                   # t31x / t31al / t31zx ...
lsmod | grep -E -o 'atbm[0-9a-z_]*|8189fs' | head -1
```

| `soc -m` | Wi-Fi module | Image |
|---|---|---|
| t31x | atbm6031 | `wyze_cam3_t31x_gc2053_atbm6031_uvc` |
| t31al | atbm6031 | `wyze_cam3_t31al_gc2053_atbm6031_uvc` |
| t31x | 8189fs | `wyze_cam3_t31x_gc2053_rtl8189ftv_uvc` |
| anything else | — | Stop: not built or tested yet |

**Still on Wyze stock firmware:** first install the matching *upstream* Thingino release using
Thingino's official install guide for the Wyze Cam v3. Then check that the camera works normally
(Web UI, RTSP, Wi-Fi) before trying these images. That way any problem with the experimental
build is isolated from the stock-to-Thingino migration.

## 2. Back up the whole flash (do not skip)

On the running Thingino camera, with the SD card inserted:

```sh
MTD=$(awk -F: '/"all"/ {print $1}' /proc/mtd)          # the whole-chip partition
dd if=/dev/$MTD of=/mnt/mmcblk0p1/wyzev3-full-backup.bin bs=64k
ls -l /mnt/mmcblk0p1/wyzev3-full-backup.bin           # must be 16777216 bytes
sha256sum /mnt/mmcblk0p1/wyzev3-full-backup.bin > /mnt/mmcblk0p1/wyzev3-full-backup.sha256
sync
```

Copy both files off the card to at least one other place. Also use **Web UI → Upgrade → Create
backup** for a configuration backup.

This dump contains everything on the chip, including the bootloader environment with your Wi-Fi
credentials, so treat it as sensitive. The Wyze v3 keeps no per-unit factory calibration on flash
that Thingino depends on; the dump is still the reference for a full restore.

## 3. Flash the experimental image

Each build produces `thingino-<camera>.bin` (a full 16 MB image) and `.sha256sum`. Verify first:

```sh
sha256sum -c thingino-wyze_cam3_t31x_gc2053_atbm6031_uvc.bin.sha256sum
```

**Option A — SD card (recommended; this is also how you roll back):**

1. Copy the image to the root of the FAT32 card as **`autoupdate-full.bin`**. Delete any old
   `autoupdate-full.done`.
2. Power the camera off, insert the card, power it on.
3. Thingino's U-Boot flashes the file, writes `autoupdate-full.done` next to it and reboots.
   Leave the power connected the whole time.
4. Remove the card, or delete the `.bin`. The `.done` marker stops a re-flash loop either way.

**Option B — from the running camera:** copy the image to `/tmp` (or the SD card) and run
`sysupgrade /tmp/thingino-…_uvc.bin`. Expect the configuration to reset.

After either option, rejoin the camera to Wi-Fi through Thingino's setup portal.

## 4. Roll back

Use Option A with the **upstream** Thingino image for your revision, or with your
`wyzev3-full-backup.bin` renamed to `autoupdate-full.bin`.

## 5. If it does not boot

In order of effort (from Thingino's `docs/firmware/camera-recovery.md`):

1. **SD card autoupdate:** works as long as U-Boot survives, which these builds do not modify.
   Flash your backup or an upstream image as in §3 Option A.
2. **Ingenic Cloner over USB:** the Wyze v3's micro-USB port has its data lines on the SoC, which
   is the same port this project uses for UVC. Use a data cable, short flash pins 5–6 while
   powering on to enter cloner mode, then follow <https://thingino.com/cloner>.
3. **SPI programmer and SOIC-8 clip** on the flash chip with
   [snander](https://github.com/themactep/snander), writing your full backup.

## 6. What the UVC image changes

| Area | Change | Effect when the webcam is **off** (default) |
|---|---|---|
| USB controller | Dual-role (gadget stack built) instead of host-only | Stays in host mode; Wyze USB accessories work as before |
| Kernel module | `g_webcam` with parameterised descriptors | Not loaded |
| Raptor | `rwc` installed; init script can run the webcam | `rwc` not started |
| Bootloader, partitions, Wi-Fi, ISP | Unchanged | — |

Turning the webcam on puts the micro-USB port in device mode. While that's active, USB accessories
(spotlight, lamp socket) don't work, and the host computer powers the camera.
