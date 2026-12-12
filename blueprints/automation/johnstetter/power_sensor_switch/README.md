# 🔌 Power Sensor Switch v1.1

A Home Assistant blueprint that turns a switch, plug or light on when a device starts drawing power and off when it stops.

It's the simple sibling of [Power Sensor Lamp Automation](../power_sensor_lamp_automation/README.md): no fading, color or alerts, just on and off.

## 🔥 Features

- 🎵 Follows any device with a power sensor (turntable, TV, sewing machine, …)
- 🔁 Controls one or more switches, plugs, lights, fans or `input_boolean`s
- 💡 Optional brightness for lights and dimmer switches
- 🪫 Separate on and off thresholds, each with its own delay, so pauses don't flicker the switch
- 🛑 Optional kill switch

## 📦 Inputs

| Name            | Description                                                      |
|-----------------|------------------------------------------------------------------|
| `power_sensor`  | Sensor measuring the device's power in watts                     |
| `targets`       | Switches, lights, fans or `input_boolean`s to turn on and off    |
| `brightness`    | Brightness for lights, in percent; 0 keeps the last brightness   |
| `on_threshold`  | Watts above which the targets turn on (default 3)                |
| `off_threshold` | Watts below which the targets turn off (default 2)               |
| `on_delay`      | Seconds the power must stay above before turning on (default 5)  |
| `off_delay`     | Seconds the power must stay below before turning off (default 10)|
| `kill_switch`   | Optional entity; when it's on, the automation does nothing       |

## 🧠 How it works

When the power stays above the on threshold for `on_delay` seconds, the targets turn on. When it stays below the off threshold for `off_delay` seconds, they turn off. Lights turn on at the brightness you set, or at their last brightness when it's 0.

It reacts only to the power changing, so restarting Home Assistant while the device is running doesn't turn anything on.

## 🚀 Import

**Settings → Automations & Scenes → Blueprints → Import Blueprint**, then paste:

```
https://raw.githubusercontent.com/johnstetter/home-assistant-blueprints/main/blueprints/automation/johnstetter/power_sensor_switch/power_sensor_switch.yaml
```

## 📝 Changelog

- **v1.1** – Optional brightness for lights and dimmers.
- **v1.0** – First release.
