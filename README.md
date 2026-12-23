# Montana's panels

ESPHome + LVGL code for the two Home Assistant wall panels at Montana's house:

| Panel | Device | Hardware |
|---|---|---|
| 10.1" CrowPanel | `montana-panel` | Elecrow CrowPanel Advanced 10.1" ESP32-P4 (DHE04310D), 1024x600 |
| Z-Rated 4.3" | `zrated-bedroom` | Waveshare ESP32-S3-Touch-LCD-4.3, 800x480 |

Same layout as the Z-Rated repos ([crowpanel](https://github.com/zembrzycki/crowpanel), [zrated-scene-controller](https://github.com/zembrzycki/zrated-scene-controller)): all the code lives here, and each panel in ESPHome has a small local file that pulls it in with `packages:` and adds only its secrets.

## Files

| File | Used by | Purpose |
|---|---|---|
| `z-rated-10-base.yaml` | 10" | UI: Home, Sensors, Plants, HVAC and Settings tabs, entities, scripts, fonts |
| `z-rated-10-hw.yaml` | 10" | Display, touch, backlight, Wi-Fi through the on-board ESP32-C6, battery MCU |
| `z-rated-10-audio-v1.yaml` | 10" | Speaker (board V1.x), notification preamble, HA media player |
| `z-rated-4-base.yaml` | 4.3" | Everything for the Waveshare panel |
| `z-rated-4-piezo.yaml` | 4.3" | Optional: RTTTL preamble through a piezo on GPIO13 |
| `z-rated-10-local.yaml` | 10" | Local file: paste over `montana-panel.yaml` in ESPHome |
| `z-rated-4-local.yaml` | 4.3" | Local file: paste over `zrated-bedroom.yaml` in ESPHome |
| `sounds/ship-preamble.mp3` | 10" | The notification preamble, built into the firmware |

Panels pull from `main` and re-check every 5 minutes (`refresh: 300s`), so a push here reaches a panel on its next install. Install one panel first.

## Setup

1. `secrets.yaml` in ESPHome: `wifi_ssid`, `wifi_password`, `ota_pass`, and `api_key` for the 10".
2. Paste each panel's local file (`z-rated-10-local.yaml`, `z-rated-4-local.yaml`) over its YAML in ESPHome. The 4.3" also needs `custom/logo.bmp` next to it.
3. In HA: **Settings → Devices & services → ESPHome → device → Configure → Allow the device to perform Home Assistant actions**. Without it no button works and the 10" can't fetch its forecast.

Entity ids are in each base file's `substitutions:`. Override any of them from the local file rather than editing here, unless the change is for good.

## What the panels do

**Lights.** Tap toggles the light. Hold a dimmable light for a brightness control (a pop-up on the 10", a sidebar on the 4.3"). Lights that are on/off only ignore the hold. On the 4.3", double tap toggles the whole room group.

**Sleep screen.** After `Timeout Dimming` the backlight dims; after `Timeout Sleep` a clock with two slowly turning, meshed gears takes over. Gear size, tooth count, position and colour are reshuffled every time, so nothing burns in. Touch to wake.
- 10": both timeouts count from the last touch.
- 4.3": sleep starts `Timeout Sleep` minutes after dimming.

**Notifications.** Call the `esphome.montana_panel_notification_show` action (`title`, `message`), or set the `Notification Label` / `Message` texts and press `Show Notification`. The 10" plays the ship preamble at `Alert Volume`; `Test Notification Chime` plays it on its own. The 4.3" has no speaker, so its pop-up is silent unless the piezo package is added.

**10" Sensors and HVAC tabs** match Montana's HA dashboard. Sensors: one row per room (temperature, humidity underneath), plus soil moisture with each sensor's battery. HVAC: an Air Temperatures card (hallway, plenum, attic, the drop across the coil against `coil_drop_low`/`coil_drop_high`, and a 24 h graph) and a Runtime card (running state, today, Blower button, today by half hour, last 7 days). The panel keeps the 7-day history itself, so the bars fill in over the first week.

**10" Settings tab** (same as the Z-Rated 7"). Brightness, dimmed level, dim and sleep timeouts, alert and announcement volume, test chime, test announcement, device info, sleep now, and hold to restart. Every setting is also a number in HA.

## Entity map (from the HA dashboard, Dec 2026)

| | 10" | 4.3" |
|---|---|---|
| Thermostat | `climate.nest` | `climate.nest` |
| Office lamp | `light.outlet_office_lamp` | same |
| Kitchen | `light.kitchen_light` only (microwave light removed) | `light.kitchen_light` |
| Outdoor | `light.outdoor_group`: `light.backyard_lights`, `light.front_patio_light`, `light.garage_light` | tap `light.backyard_lights`, room `light.outdoor_group` |
| Fans (on/off) | `fan.attic`, `fan.attic_fan2`, `fan.living_room_fan`, plus HVAC fan | same three fans |
| Access | `lock.front_door_lock`, `cover.garage_door_controller_garage_door`, `cover.attic_vent` | lock and garage door |
| Hallway temperature | `sensor.hallway_hallway_temperature` (replaces kitchen in Sensors and HVAC) | — |

## Notes

- Needs ESPHome 2026.9 or newer. Checked with `esphome config` and code generation on 2026.10.0 (LVGL 9.5).
- The 10" Ring snapshot code is parked: `ring_img` and `ring_refresh` exist, but no tab shows them.
- The 4.3" single tap waits 400 ms for a possible second tap. LVGL 9.5 uses its long-press time as the double-tap window, so `double_tap_ms` must match it.
- No secrets in the package files: ESPHome can't read `!secret` inside a remote package.
