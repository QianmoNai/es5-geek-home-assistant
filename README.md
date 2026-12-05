**English** | [简体中文](README.zh-CN.md)

# ESP32-S3-GEEK + ES5 Home Assistant template

ESPHome **2026.9.1** source template for a Waveshare **ESP32-S3-GEEK**. It is a screened Bluetooth gateway that brings a Linptech **ES5** presence sensor into Home Assistant.

This tree has personal configuration removed. It does not include personal firmware you can flash as-is.

## Illustrated setup guide

https://qianmo.icu/index.php/2026/10/12/esp32-s3-geek-es5-home-assistant-bluetooth-gateway/

## Warnings

- Do not publish `secrets.yaml`, a raw flash dump, or compiled firmware that contains personal credentials.
- `api_key` is the ESPHome API and OTA encryption key. `bindkey` is the ES5 broadcast decryption key used by Home Assistant. They are different secrets. Decryption stays in the Xiaomi BLE integration; this device logs matching advertisements as not decrypted.
- The configuration uses DHCP. Do not copy someone else's static IP. There is no static address in this tree. The config comment suggests reserving this board's MAC on your own router if you want a stable address.

## What the firmware does

`geek.yaml` is the entry point. The device name is `es5-geek`, the friendly name is **ES5 GEEK**, the ESP32 board key is `esp32-s3-devkitc-1`, flash is 16 MB, the framework is ESP-IDF, and PSRAM is quad at 80 MHz. The display component model is `WAVESHARE-ESP32-S3-GEEK`. Wi-Fi power save is `NONE`. API and Wi-Fi `reboot_timeout` are `0s`.

Wi-Fi, `api_key`, and the setup-AP password are read from `secrets.yaml` at compile time. API encryption and OTA encryption both use `api_key`. The YAML also defines the setup AP `ES5-GEEK-Setup`, `captive_portal`, and `improv_serial`. Logging is USB Serial/JTAG at `INFO`. The ESPHome build directory is `/tmp/es5-geek-build`.

The BLE tracker scans passively (`scan_parameters.active: false`). For each advertisement it keeps service data with UUID `0xFE95`, length at least 5, and bytes `data[2] == 0x0F` and `data[3] == 0x6A`. Every matching frame updates the MAC, RSSI, packet count, and the encrypted flag (bit `0x08` of the first service-data byte). The firmware logs `ES5BB` with MAC and RSSI, including the text `not decrypted`, at most once every 30 seconds. The landscape BLE page shows that flag as `Encrypted` or `Plain`. `bluetooth_proxy` is enabled with `active: false`.

Occupancy and illuminance on the screen are Home Assistant states. `geek.yaml` maps them through two substitutions. Until you replace the placeholders, those IDs are:

```yaml
substitutions:
  presence_entity: binary_sensor.replace_with_your_es5_occupancy
  illuminance_entity: sensor.replace_with_your_es5_illuminance
```

The presence text sensor is filled from that Home Assistant entity. The presence page shows `有人` for `on` and `无人` for `off` only when Wi-Fi is up, the ESPHome API state subscription is connected (`api.connected` with `state_subscription_only: true`), and the state is one of those two values. If that subscription drops, the firmware publishes `unavailable` on the internal presence text sensor.

### Screen

`screen.yaml` holds colors, fonts, coordinates, and pages. The file comment says the LCD pins come from the Waveshare ESP32-S3-GEEK example: SPI clock GPIO12, MOSI GPIO11, chip select GPIO10, DC GPIO8, reset GPIO9, backlight GPIO7 (LEDC, 2 kHz). The panel is 135×240 with offsets 52 and 40, `invert_colors: true`, color order RGB, 20 MHz, and a 1 second update. The display default rotation is 90°, which is landscape (240×135). Portrait layout is 135×240.

`page_index` starts at 1, so a fresh boot shows the presence page. A short press cycles `page_index` through 0–3.

| Page | Index | What it shows |
| --- | --- | --- |
| BLE | 0 | `已收广播` after a matching frame, otherwise `等待广播`. When a frame has been seen: MAC, RSSI, RX count, and age in seconds. Landscape also prints `Encrypted` or `Plain`. Before the first frame the page prints `ES5BB / BLE`. |
| Presence | 1 | One of `等待接入` (no Wi-Fi), `HA 离线`, `等待状态`, `有人`, or `无人`, then illuminance (`-- lx` until Home Assistant occupancy is `on` or `off` and the lux entity has a value). RSSI is shown when a matching advertisement arrived in the last 120 seconds. On the landscape layout that slot is `-- dBm` otherwise. |
| Network | 2 | `网络在线` or `等待配网`, the station IP or the literal `ES5-GEEK-Setup`, Wi-Fi RSSI when connected, and `HA 在线` or `HA 未连接`. Portrait also prints `Rotation` and the current rotation value. Landscape prints the BLE packet count, or `USB / Improv` while Wi-Fi is down. |
| Clock | 3 | Home Assistant local time as `HH:MM` and `YYYY-MM-DD`, or `--:--` and `时钟未同步`. The time platform timezone in `entities.yaml` is `Asia/Shanghai`. |

BOOT is GPIO0 (inverted, pull-up, 20 ms debounce, strapping warning ignored):

| Gesture | Action |
| --- | --- |
| Short press | Next page, then redraw |
| Double-click | Next screen rotation, wrapping around |
| Long press (ON for at least 1 s) | Toggle the backlight (`light.toggle` on **Screen Brightness**) |

The same page advance is exposed as the Home Assistant button **Next Screen**. **Restart** reboots the board.

Rotation is the template select **Screen Rotation**. The source comment says the option order is used for persistence; do not reorder the options. The handler uses the option index to select the angle:

1. `0° 竖屏`
2. `90° 横屏` (initial option)
3. `180° 竖屏反向`
4. `270° 横屏反向`

`restore_value: true` brings the last option back after reboot. `preferences.flash_write_interval` is 5 seconds, so a new direction can take up to 5 seconds to be saved. The handler calls `set_rotation` for that index. The file comment says that if the display is not initialized yet while restoring at boot, the next timed refresh draws the screen.

These names are published to Home Assistant: **IP Address**, **WiFi SSID**, **ES5 BLE Packets** (diagnostic, every 10 s), **WiFi Signal** (30 s), **Uptime** (30 s), **Screen Brightness** (`RESTORE_DEFAULT_ON`), **Screen Rotation**, **Restart**, and **Next Screen**. The font file is `fonts/ui.otf`. ESPHome embeds only the characters listed in each `glyphs` entry in `screen.yaml`. After you change an on-screen string, add any new characters to the matching list.

## Setup

1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your 2.4 GHz Wi-Fi. The keys are `wifi_ssid`, `wifi_password`, `api_key`, and `ap_password`. `secrets.yaml` is gitignored.
2. Generate `api_key` with the command below. The setup AP password (`ap_password`) must be at least 8 characters.

   ```bash
   python -c "import base64,secrets;print(base64.b64encode(secrets.token_bytes(32)).decode())"
   ```

3. Download Source Han Sans `SourceHanSansSC-Regular.otf` and save it as `fonts/ui.otf`. The font file is not in this repository. See [fonts/README.md](fonts/README.md).
4. Compile, then upload:

   ```bash
   bash manage.sh compile
   bash manage.sh upload --device /dev/ttyACM0
   ```

   `manage.sh` is bash. It runs `esphome` from `${ESPHOME_VENV:-/tmp/es5-geek-venv}` against `geek.yaml`. If that virtualenv does not already contain an `esphome` executable, the script installs `esphome==2026.9.1`. The first argument is the ESPHome subcommand and defaults to `compile`; the rest are forwarded. On Windows, use your COM port and call `esphome` directly.
5. In Home Assistant, add the ESPHome device, then Xiaomi BLE, and use your own bindkey.
6. Change the two placeholder entity IDs in `geek.yaml` to the IDs Home Assistant actually created, then compile and upload again.
7. Edit `screen.yaml` to change the interface. Short press changes page, double-click rotates, and a long press toggles the backlight (screen off, or back on). Saving a direction can take up to 5 seconds.

### USB Improv helper

`provision.py` sends Wi-Fi credentials to the USB Improv service (`improv_serial` in `geek.yaml`). The password is read with `getpass`. The script does not write it to a file and does not print it. The SSID must be 1–32 bytes. A WPA password, when set, must be 8–63 bytes. The default serial port is `/dev/ttyACM0`. The script waits up to 60 seconds and imports `pyserial` (`import serial`).

```bash
python3 provision.py --port /dev/ttyACM0 --ssid "YOUR_2G_WIFI"
```

Omit `--ssid` to be prompted (`2.4 GHz Wi-Fi SSID:`). Compilation still reads `secrets.yaml`. This helper does not create or edit that file.

## Repository layout

```text
geek.yaml                 Device, Wi-Fi, BLE tracker, Bluetooth proxy, packages
screen.yaml               LCD, fonts, and the four pages
entities.yaml             BOOT gestures, Home Assistant state, sensors, buttons
secrets.yaml.example      Placeholder keys only
manage.sh                 Bash wrapper around ESPHome 2026.9.1
provision.py              USB Improv Wi-Fi helper
fonts/README.md           Where to put ui.otf (English and 简体中文)
```

`.gitignore` ignores `secrets.yaml`, `.esphome/`, `*.bin`, `*.log`, and `__pycache__/`.

## Documentation

| | |
| --- | --- |
| This page | English overview. GitHub shows it by default. |
| [README.zh-CN.md](README.zh-CN.md) | The same overview in Chinese, including the original setup text |
| [fonts/README.md](fonts/README.md) | Font file instructions in English and Chinese |

---

[简体中文](README.zh-CN.md) · [Illustrated setup guide](https://qianmo.icu/index.php/2026/10/12/esp32-s3-geek-es5-home-assistant-bluetooth-gateway/)
