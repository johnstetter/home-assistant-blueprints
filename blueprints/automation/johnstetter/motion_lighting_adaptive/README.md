# 💡 Motion-Based Lighting v3.0 – Adaptive & Configurable

A Home Assistant blueprint that turns lights on with motion between sunset and bedtime, dims them when the room goes quiet, and turns them off.

Designed to be practical, flexible, and elegant — just like your setup, John.

## 🔥 Features

- 🧠 Only acts when all of its lights are off; lights you turned on yourself are never touched
- 🌗 Adaptive Lighting support for brightness and color, or a built-in time-of-day color temperature
- ✋ With Adaptive Lighting, lights you adjust by hand stay on at idle
- ⏳ Dims before turning off, and brings the lights back up if motion returns
- 🎛️ Optional switch support (e.g., lava lamps, accent lights)
- 🌙 Bedtime from an `input_datetime`, plus an optional kill switch
- 🌥️ Daytime mode for gloomy days

## 📦 Inputs

| Name                       | Description                                                                 |
|----------------------------|-----------------------------------------------------------------------------|
| `motion_sensor`            | Motion or presence binary sensor                                            |
| `lights`                   | Lights to control (groups are expanded to their members)                    |
| `switches`                 | Optional switches to control (e.g., plugs)                                  |
| `bedtime`                  | `input_datetime` after which motion is ignored until sunset                 |
| `adaptive_lighting_switch` | Optional Adaptive Lighting main switch that covers these lights            |
| `initial_brightness`       | Brightness when Adaptive Lighting isn't used                                |
| `off_delay`                | Seconds without motion before dimming                                       |
| `dimming_brightness`       | Dim to this share of each light's current brightness (percent)              |
| `dimming_time`             | Seconds dimmed before turning off (0 turns off without dimming)             |
| `kill_switch`              | Optional entity; when it's on, the automation does nothing                  |
| `daytime_mode`             | Also run during the day                                                     |

## 🚀 Usage

To use this blueprint:

1. In Home Assistant, go to *Settings > Automations & Scenes > Blueprints > Import Blueprint*
2. Paste the raw GitHub URL for the YAML file:
https://raw.githubusercontent.com/johnstetter/home-assistant-blueprints/main/blueprints/automation/johnstetter/motion_lighting_adaptive/motion_lighting_adaptive.yaml
3. Fill in your room-specific inputs and hit save.

## 🧠 How It Works

- Triggers on motion **after sunset** (unless daytime mode is on) and **before bedtime**, and only if every light and switch is off
- Turns the lights on; Adaptive Lighting sets brightness and color if configured, otherwise:
  - 5000K before 6 PM
  - 4000K from 6 PM
  - 3000K from 8 PM
  - 2700K from 10 PM
- After the no-motion delay it dims, waits, then turns off. Motion during the dim brings the lights back up and starts over
- With Adaptive Lighting, lights it lists as manually controlled are left on

## 🛠 Version History

| Version | Notes                                                                 |
|---------|-----------------------------------------------------------------------|
| v3.0    | Fix lights stuck on/dim after repeat motion, kelvin color temp, Adaptive Lighting support, `input_datetime` bedtime, kill switch |
| v2.5    | Per-room overrides, daytime mode, better logic guards                |
| v2.4    | Smart skip dimming if lights were already on, smoother transitions   |
| v2.3    | First public release, adaptive color, configurable brightness & delay|

## 🧑‍💻 Maintainer

**John Stetter**
[GitHub @johnstetter](https://github.com/johnstetter)

Made in Madison, WI with tea, code, and a healthy respect for accessible design. ☕🧠
