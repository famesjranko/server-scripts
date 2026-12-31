# P14s dock monitor fix

On a ThinkPad P14s (Debian 13, Plasma 6 Wayland, HP Thunderbolt Dock G2), the
monitor on the dock's USB-C to HDMI leg can stay black although the system
reports it as enabled. Turning the output off and on again brings it up.

`fix-monitor` does that, then restores the saved monitor positions. The user
service runs it each time the monitor appears: login, dock plug-in, resume.
Resume is not yet tested.

## Install

```bash
install -Dm755 fix-monitor ~/.local/bin/fix-monitor
install -Dm644 fix-monitor.service ~/.config/systemd/user/fix-monitor.service
install -Dm644 fix-monitor-layout.json ~/.config/fix-monitor-layout.json
systemctl --user daemon-reload
systemctl --user enable --now fix-monitor.service
```

## Use

| Task | Command |
|:-----|:--------|
| Fix a black screen now | `fix-monitor` |
| Save the current positions | `fix-monitor --save` |
| Turn off the automatic fix | `systemctl --user disable --now fix-monitor` |
| Read the log | `cat ~/.local/state/fix-monitor.log` |

## Another monitor

The script and the layout file identify monitors by the MD5 of their EDID,
because connector names change. Get the hashes, set `FLAKY` in `fix-monitor`,
then run `fix-monitor --save`.

```bash
md5sum /sys/class/drm/card*-*/edid
```

## Limits

- Cycling outputs repeatedly has wedged the i915 driver on this machine and
  needed a power cycle. The service therefore runs the fix at most once every
  60 seconds. It skips a replug inside that time, so run `fix-monitor`.
- A monitor that goes black without disappearing (screen sleep, for example)
  does not start the service. Run `fix-monitor`.
- A monitor that you disabled on purpose is enabled again at the next plug-in.
- If the log says `NOT DETECTED`, replug the cable.
