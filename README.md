# Logi.casa Wiegand Keypad

ESPHome firmware for the Logi.casa Wiegand Keypad module: a small carrier board with a
Seeed Studio XIAO ESP32-C6 that connects a Wiegand keypad / RFID card reader to Home Assistant.
It fits behind a light switch in a standard flush-mount box.

**Install from your browser:** https://logicasa.github.io/wiegand-keypad/

## Features

- RFID cards and tags are sent to Home Assistant as **tags** (`homeassistant.tag_scanned`).
- PIN entry (4–6 digits) followed by `#` fires the Home Assistant event `esphome.keypad_pin`
  (data: `pin`, `device`) and switches **CodeReceived** on for 2 seconds. `*` clears the entry;
  it times out after 5 seconds. For privacy the PIN is never stored in an entity and key presses
  are not logged.
- Internal / external (U.FL) antenna selectable from Home Assistant, with automatic
  fallback to the internal antenna when Wi-Fi stays down for 90 seconds.
- Firmware updates from Home Assistant (until the device is taken over in the ESPHome Device Builder).

## Hardware

| Function | XIAO pin | GPIO |
|---|---|---|
| Wiegand D0 (via BSS138 level shifter) | D0 | GPIO0 |
| Wiegand D1 (via BSS138 level shifter) | D1 | GPIO1 |
| RF switch power (internal) | – | GPIO3 (LOW = on) |
| Antenna select (internal) | – | GPIO14 (LOW = internal, HIGH = external) |
| User LED / status (internal) | – | GPIO15 (LOW = on) |

Power: 24 V DC in → 12 V for the keypad (AP63301) and 5 V for the XIAO (AP63205 + Schottky diode).

The keypad must be set to Wiegand 26 or Wiegand 34 output. Some keypads label `*`/`#` as ESC/ENT;
check the ESPHome log to see which key code you get.

## Blueprint: access with PIN code and badges

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FLogiCasa%2Fwiegand-keypad%2Fblob%2Fmain%2Fblueprints%2Fwiegand-keypad-access.yaml)

`blueprints/wiegand-keypad-access.yaml` makes an access automation in a few clicks:

- pick the keypad, a **text helper** that holds the PIN code (4–6 digits, display mode *Password*) and one or more **badges** (from *Settings → Tags*);
- add the action to run when access is **granted**, and optionally one for **denied** (wrong code or unknown badge).

Create one automation (and one text helper) per code. In your actions, `{{ access_method }}` is `code` or `badge` and `{{ tag_id }}` is the badge ID.

## Keep PIN codes out of the database

Home Assistant's recorder also stores events. To keep PIN codes out of the history database:

```yaml
recorder:
  exclude:
    event_types:
      - esphome.keypad_pin
    entities:
      - input_text.your_keypad_code_helper
```

Also enable *Allow the device to perform Home Assistant actions* for this device in the
ESPHome integration, otherwise tags and PIN events are not received.

## Example: disarm Alarmo with a PIN

```yaml
triggers:
  - trigger: event
    event_type: esphome.keypad_pin
actions:
  - action: alarm_control_panel.alarm_disarm
    target:
      entity_id: alarm_control_panel.alarmo
    data:
      code: "{{ trigger.event.data.pin }}"
```

## Repository layout

| File | Purpose |
|---|---|
| `wiegand-keypad.yaml` | Device configuration (imported when you adopt the device) |
| `wiegand-keypad.factory.yaml` | Factory firmware: adds Wi-Fi provisioning and HTTP updates |
| `static/` | GitHub Pages install site (ESP Web Tools) |
| `.github/workflows/` | Build, release and Pages workflows (based on the official ESPHome project template) |

## Releasing a new version

1. Push changes to `main`. **Release Drafter** creates a draft release and **Build** compiles the firmware and attaches it.
2. Wait until **Build** has finished and the "DO NOT PUBLISH" notice is gone from the draft release.
3. Run **Actions → Release → Run workflow**. This publishes the release and **Publish Pages** updates the install site.

One-time setup: *Settings → Pages → Build and deployment → Source: GitHub Actions*.

## License

MIT – see [LICENSE](LICENSE).
