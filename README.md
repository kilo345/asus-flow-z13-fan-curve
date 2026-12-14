# Omarchy ASUS ROG Flow Z13 fan curve

Quieter idle + more aggressive cooling under load on the ROG Flow Z13
(GZ302EA, AMD Strix Halo). Fans are controlled by the laptop's embedded
controller (EC); there is no `fancontrol`/pwmconfig setup — the `asusd`
daemon owns the curve.

## Why

At idle the fans never dropped below about 30-40%, so the laptop was always audible, but under load it still got hot before the fans caught up. I wanted it near silent when idle and cooling harder sooner when it's working. I worked out the new curve with an AI coding assistant and checked the temperatures and fan speeds on the laptop.

## What was changed

`asusd` maps fan curves to platform profiles in
`/etc/asusd/fan_curves.ron`. On AC the laptop auto-switches to the
`Performance` profile (`platform_profile_on_ac: Performance` in
`/etc/asusd/asusd.ron`), so the `performance` curves were re-tuned.

New `performance` curve (CPU / GPU), quiet floor until 52°C then a steeper
ramp that beats the stock curve from ~64°C up to full boost:

| point | CPU temp/°C | CPU pwm/% | GPU temp/°C | GPU pwm/% |
|------:|------------:|----------:|------------:|----------:|
| 1     | 52          | 20        | 52          | 22        |
| 2     | 57          | 42        | 57          | 46        |
| 3     | 61          | 66        | 61          | 72        |
| 4     | 64          | 90        | 64          | 98        |
| 5     | 67          | 108       | 68          | 118       |
| 6     | 70          | 124       | 72          | 134       |
| 7     | 74          | 138       | 77          | 148       |
| 8     | 79          | 147       | 82          | 155       |

Stock `performance` curve for reference:
- CPU `pwm (30, 56, 68, 86, 94, 114, 132, 147)` @ `temp (42, 50, 55, 60, 65, 70, 75, 80)`
- GPU `pwm (33, 58, 71, 89, 99, 119, 137, 155)` @ `temp (42, 50, 55, 60, 65, 70, 75, 80)`

The idle temperature (~48°C) sat inside the stock curve's lowest step, so the
fans never dropped below ~30-40% at idle. The new curve keeps the first point
above idle temp at ~20-22% (near-silent) and reaches full boost 1-3°C earlier
with higher duty cycles from ~64°C upward.

## Files

- `fan_curves.ron` — current deployed `/etc/asusd/fan_curves.ron` (all three
  profiles, only `performance` re-tuned).
- Config applied via `systemd`: `asusd.service` reads the file on start.

## Install / restore

```bash
# apply the curve (as root)
sudo cp /etc/asusd/fan_curves.ron /etc/asusd/fan_curves.ron.bak
sudo install -m 644 fan_curves.ron /etc/asusd/fan_curves.ron
sudo systemctl restart asusd

# verify the EC picked it up
# (the hwmon number changes between boots, so find it by name)
hw=$(grep -l '^asus_custom_fan_curve$' /sys/class/hwmon/hwmon*/name | xargs dirname)
for f in "$hw"/pwm[12]_auto_point*; do
  printf "%-26s = %s\n" "$(basename "$f")" "$(cat "$f")"
done
```

## Notes

- Verified live: the `asus_custom_fan_curve` hwmon device matched the new curve
  and fans stayed in auto mode (`pwm1_enable`/`pwm2_enable` = 2) after
  `systemctl restart asusd`.
- Backup of the previous config: `/etc/asusd/fan_curves.ron.bak`.
- The `Quiet` and `Balanced` profiles (used on battery) still use stock curves.

---

Built with help from an AI coding assistant.
