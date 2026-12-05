[English](README.md) | **简体中文**

> [README.md](README.md) 是 GitHub 默认首页（英文总览）。本文件是完整的中文总览。

# ESP32-S3-GEEK + ES5 教程源码

版本：ESPHome 2026.9.1。这是去除个人配置的源码模板，不含可直接烧录的个人固件。

这是 Waveshare **ESP32-S3-GEEK** 的 ESPHome 源码模板：一块带屏幕的蓝牙网关，把领普（Linptech）**ES5** 人体存在传感器接入 Home Assistant。

## 图文部署教程

https://qianmo.icu/index.php/2026/10/12/esp32-s3-geek-es5-home-assistant-bluetooth-gateway/

## 警告

默认 DHCP；不要复制别人的固定 IP。api_key 是 ESPHome 通信密钥，bindkey 是 ES5 广播解密密钥，二者不同。不要发布 secrets.yaml、原始 Flash 或包含个人凭据的编译固件。

配置里没有静态 IP。`geek.yaml` 的注释建议在自己的路由器上按本机 MAC 保留地址。API 与 OTA 都使用同一份 `api_key`。固件只记录匹配的广播，日志写明 `not decrypted`；解密在 Home Assistant 的 Xiaomi BLE 集成里完成，bindkey 不要写进本仓库。

## 固件实际做什么

`geek.yaml` 是入口。设备名为 `es5-geek`，友好名称是 **ES5 GEEK**，开发板键为 `esp32-s3-devkitc-1`，Flash 16 MB，框架为 ESP-IDF，PSRAM 为 quad、80 MHz。屏幕组件型号是 `WAVESHARE-ESP32-S3-GEEK`。Wi-Fi `power_save_mode` 为 `NONE`。API 与 Wi-Fi 的 `reboot_timeout` 都是 `0s`。

Wi-Fi、`api_key` 和热点密码在编译时从 `secrets.yaml` 读入。配置里还有配网热点 `ES5-GEEK-Setup`、`captive_portal` 和 `improv_serial`。日志走 USB Serial/JTAG，级别 `INFO`。ESPHome 构建目录是 `/tmp/es5-geek-build`。

BLE 为被动扫描（`scan_parameters.active: false`）。只处理同时满足这些条件的 service data：UUID `0xFE95`、长度至少 5、`data[2] == 0x0F` 且 `data[3] == 0x6A`。每一帧匹配都会更新 MAC、RSSI、包计数，以及加密标志（service data 首字节的 `0x08` 位）。固件以 `ES5BB` 记日志，带上 MAC、RSSI 和 `not decrypted`，最多每 30 秒一条。横屏 BLE 页把该标志显示为 `Encrypted` 或 `Plain`。`bluetooth_proxy` 已启用，且 `active: false`。

屏幕上的有人和光照来自 Home Assistant，不在 ESP32 上解密。`geek.yaml` 用两项替换对应 HA 实体，默认占位是：

```yaml
substitutions:
  presence_entity: binary_sensor.replace_with_your_es5_occupancy
  illuminance_entity: sensor.replace_with_your_es5_illuminance
```

存在状态只有在 Wi-Fi 已连接、ESPHome API 的状态订阅已连接（`api.connected` 且 `state_subscription_only: true`）、并且状态是 `on` 或 `off` 时，才会显示为有人或无人。订阅断开时，固件把内部存在文本传感器发布为 `unavailable`。

### 屏幕

`screen.yaml` 是自定义界面入口：颜色、字体、坐标与页面都在此文件。文件注释写明 LCD 引脚来自微雪官方 ESP32-S3-GEEK 示例：SPI 时钟 GPIO12、MOSI GPIO11、片选 GPIO10、DC GPIO8、复位 GPIO9、背光 GPIO7（LEDC，2 kHz）。面板 135×240，偏移 52 与 40，`invert_colors: true`，颜色顺序 RGB，20 MHz，每秒刷新。显示器默认旋转 90°，即横屏 240×135；竖屏布局为 135×240。

`page_index` 初值为 1，因此上电后先进入存在页。短按在 0–3 之间循环。

| 页面 | 序号 | 显示 |
| --- | --- | --- |
| BLE | 0 | 收到过匹配帧时为 `已收广播`，否则 `等待广播`。已收到时显示 MAC、RSSI、RX 计数和距上一帧的秒数。横屏额外显示 `Encrypted` 或 `Plain`。还没收到时显示 `ES5BB / BLE`。 |
| 存在 | 1 | `等待接入`（无 Wi-Fi）、`HA 离线`、`等待状态`、`有人` 或 `无人`，以及光照（HA 存在状态还不是 `on`/`off`，或光照无数值时为 `-- lx`）。120 秒内收到过匹配广播时显示 RSSI。横屏在其余时间该位置为 `-- dBm`。 |
| 网络 | 2 | `网络在线` 或 `等待配网`、站点 IP 或字面量 `ES5-GEEK-Setup`、已连接时的 Wi-Fi RSSI，以及 `HA 在线` 或 `HA 未连接`。竖屏额外打印 `Rotation` 和当前旋转值。横屏打印 BLE 包计数；Wi-Fi 未连接时打印 `USB / Improv`。 |
| 时钟 | 3 | Home Assistant 本地时间，格式 `HH:MM` 与 `YYYY-MM-DD`；无效时为 `--:--` 和 `时钟未同步`。`entities.yaml` 里时间平台的时区是 `Asia/Shanghai`。 |

BOOT 键为 GPIO0（反相、上拉、20 ms 去抖，并忽略 strapping 警告）：

| 操作 | 结果 |
| --- | --- |
| 短按 | 切到下一页并重绘 |
| 双击 | 旋转到下一档，并在四档之间循环 |
| 长按（ON 至少 1 秒） | 切换背光（`light.toggle`，实体名 **Screen Brightness**）。再按一次会重新点亮，所以长按既可以息屏，也可以亮屏。 |

Home Assistant 里的 **Next Screen** 按钮执行同样的翻页。**Restart** 重启开发板。

旋转是模板 select **Screen Rotation**。源码注释写明：选项顺序用于持久化，不要随意重排。处理函数用选项序号选择角度：

1. `0° 竖屏`
2. `90° 横屏`（初始选项）
3. `180° 竖屏反向`
4. `270° 横屏反向`

`restore_value: true` 会在重启后恢复上次选项。`preferences.flash_write_interval` 为 5 秒，因此方向保存最多等待 5 秒。处理函数按该序号调用 `set_rotation`。文件注释说明：启动恢复时显示器可能尚未初始化，画面交给下一次定时刷新绘制。

会发布到 Home Assistant 的名称：**IP Address**、**WiFi SSID**、**ES5 BLE Packets**（diagnostic，每 10 秒）、**WiFi Signal**（30 秒）、**Uptime**（30 秒）、**Screen Brightness**（`RESTORE_DEFAULT_ON`）、**Screen Rotation**、**Restart**、**Next Screen**。字体文件是 `fonts/ui.otf`。ESPHome 只嵌入 `screen.yaml` 里各 `glyphs` 列表中的字符。改了界面上的字之后，把新字符补进对应列表。

## 部署步骤

1. 复制 secrets.yaml.example 为 secrets.yaml，填写 2.4GHz Wi-Fi。键名为 `wifi_ssid`、`wifi_password`、`api_key`、`ap_password`。`secrets.yaml` 已被 gitignore。
2. 用 `python -c "import base64,secrets;print(base64.b64encode(secrets.token_bytes(32)).decode())"` 生成 api_key，热点密码至少 8 位。热点密码对应 `ap_password`。
3. 下载思源黑体 SourceHanSansSC-Regular.otf，保存到 fonts/ui.otf；见 [fonts/README.md](fonts/README.md)。该文件不在仓库里。
4. `bash manage.sh compile`；`bash manage.sh upload --device /dev/ttyACM0`（Windows 使用 COM 端口并直接调用 esphome）。

   `manage.sh` 是 bash，对 `geek.yaml` 调用 `${ESPHOME_VENV:-/tmp/es5-geek-venv}` 里的 `esphome`。该虚拟环境里还没有可执行的 `esphome` 时，脚本会安装 `esphome==2026.9.1`。第一个参数是 ESPHome 子命令，默认 `compile`，其余参数原样转发。

5. HA 添加 ESPHome → Xiaomi BLE，使用自己的 bindkey。
6. 把 geek.yaml 的两项实体占位名称改为 HA 实际生成的 ID，重新编译上传。占位见上文的 `presence_entity` 与 `illuminance_entity`。
7. screen.yaml 修改界面；短按切页、双击旋转、长按息屏。方向保存最多等待 5 秒。长按在源码里是切换背光，见上一节。

### USB Improv

`provision.py` 通过 USB Improv 下发 Wi-Fi（`geek.yaml` 中的 `improv_serial`）。密码用 `getpass` 读取，不写文件、不打印。SSID 须为 1–32 字节；若设置 WPA 密码，须为 8–63 字节。默认串口 `/dev/ttyACM0`，最多等待 60 秒。脚本 `import serial`，需要 Python 包 `pyserial`。

```bash
python3 provision.py --port /dev/ttyACM0 --ssid "YOUR_2G_WIFI"
```

省略 `--ssid` 时会提示 `2.4 GHz Wi-Fi SSID:`。编译仍然读取 `secrets.yaml`。这个脚本不创建、也不修改该文件。

## 仓库文件

```text
geek.yaml                 设备、Wi-Fi、BLE 追踪、蓝牙代理与 packages
screen.yaml               LCD、字体与四个页面
entities.yaml             BOOT 操作、HA 状态、传感器与按钮
secrets.yaml.example      仅占位键名
manage.sh                 ESPHome 2026.9.1 的 bash 包装
provision.py              USB Improv 配网
fonts/README.md           ui.otf 的放置说明（英文与简体中文）
```

`.gitignore` 忽略 `secrets.yaml`、`.esphome/`、`*.bin`、`*.log` 和 `__pycache__/`。

## 文档

| | |
| --- | --- |
| [README.md](README.md) | 英文总览，GitHub 默认首页 |
| 本文件 | 中文总览，保留原先的部署步骤、警告和教程链接 |
| [fonts/README.md](fonts/README.md) | 字体下载说明，中英都在同一文件 |

---

[English](README.md) · [图文部署教程](https://qianmo.icu/index.php/2026/10/12/esp32-s3-geek-es5-home-assistant-bluetooth-gateway/)
