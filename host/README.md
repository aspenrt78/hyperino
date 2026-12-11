# Host helpers

Optional scripts for the Linux machine that runs Hyperion. Hyperion 2.2.1 does not cope well with
a USB camera that comes and goes. These scripts make it recover by itself:

| File | Install to | What it does |
|---|---|---|
| `99-hyperino.rules` | `/etc/udev/rules.d/` | Names the camera `/dev/hyperino` and runs `hyperino-hotplug` when it appears. |
| `hyperino-hotplug` | `/usr/local/sbin/` | Schedules `hyperino-kick`. On container hosts, keeps a fixed device node for bind mounts. |
| `hyperino-kick` | `/usr/local/sbin/` | Makes Hyperion reopen the camera and switch its LEDs on; restarts Hyperion if that is not enough. |
| `hyperino-watchdog` + `.service` + `.timer` | `/usr/local/sbin/`, `/etc/systemd/system/` | Every 30 s: kicks Hyperion if frames stop, and re-enables its LED output after a device error. |
| `hyperino.conf` | `/etc/default/hyperino` | Hyperion's address, how to restart it, optional WLED and container settings. |

```sh
sudo install -m 0644 99-hyperino.rules /etc/udev/rules.d/
sudo install -m 0755 hyperino-hotplug hyperino-kick hyperino-watchdog /usr/local/sbin/
sudo install -m 0644 hyperino-watchdog.service hyperino-watchdog.timer /etc/systemd/system/
sudo install -m 0644 hyperino.conf /etc/default/hyperino   # then edit it
sudo udevadm control --reload
sudo systemctl daemon-reload && sudo systemctl enable --now hyperino-watchdog.timer
```

They need `curl` and log to the journal under the tag `hyperino` (`journalctl -t hyperino`).
Hyperion's JSON-RPC must accept local requests without a login (the default).

These are cleaned-up versions of the scripts that run on the development host, where Hyperion
runs in a Proxmox container. That host still runs the originals. Run `hyperino-kick` by hand
once to check your settings.
