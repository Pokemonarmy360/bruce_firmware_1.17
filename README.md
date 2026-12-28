# bruce_firmware_1.17

Prebuilt Bruce firmware `1.17` (upstream commit `2b6ba4d4`, target `esp32-c5-tft`) compiled for the Waveshare ESP32-C5-WIFI6-KIT with an ILI9341 SPI display and XPT2046 resistive touchscreen.

Everything matches upstream Bruce `1.17`. Only the SPI `SCK` pin was moved from `GPIO 6` to `GPIO 8` (plus one upstream build-script regex fix required to compile `ESP8266SAM@1.1.1`).

Upstream source: https://github.com/BruceDevices/firmware (AGPL-3.0, commit `2b6ba4d4`).

## Hardware Used

- Board: Waveshare ESP32-C5-WIFI6-KIT (`N32R8`: 32 MB Flash, 8 MB PSRAM)
- Display driver: `ILI9341` (`240x320`, SPI)
- Touch controller: `XPT2046` (resistive SPI, `T_IRQ` not connected)
- Flash layout used by binary: `custom_8Mb.csv` (`8MB` image profile, `QIO`, `80MHz`, boots fine on 32 MB flash)

## Problem and Fix

### Problem

Upstream Bruce `1.17` (`esp32-c5-tft`) assigns SPI `SCK` to `GPIO 6` for both the display and the XPT2046 touch controller. On the Waveshare ESP32-C5-WIFI6-KIT, `GPIO 6` is connected to the onboard `BAT_ADC` 100 nF capacitor, which interferes with the SPI clock signal.

### Fix

Only the `SCK` pin mapping was changed from `GPIO 6` to `GPIO 8`. No SPI frequency changes, no touch driver edits, and no calibration code changes were made.

Exact changes (also included in `changes.patch`):

1. `boards/ESP32-C5-tft/ESP32-C5-tft.ini`
   - `-DTFT_SCLK=6` -> `-DTFT_SCLK=8`
   - `-DCYD28_TouchR_CLK=6` -> `-DCYD28_TouchR_CLK=8`
   - `SPI_FREQUENCY` left at upstream default `20000000` (20 MHz)
   - `SPI_READ_FREQUENCY` left at `20000000` (20 MHz)
   - `SPI_TOUCH_FREQUENCY` left at `2500000` (2.5 MHz)
2. `boards/ESP32-C5-tft/interface.cpp`
   - Moved `sck` from `(gpio_num_t)6` to `(gpio_num_t)8` on `outer_bus`, `PN532_bus`, `CC1101_bus`, `NRF24_bus`, `SDCARD_bus`, and `W5500_bus`.
   - Changed `(gpio_num_t)8` to `GPIO_NUM_NC` on `CC1101_bus` (`gdo0`), `NRF24_bus` (`ce`), and `W5500_bus` (`int`) to prevent pin conflict with `SCK = GPIO 8`.
3. `patch_library_conflicts.py` (compile fix only)
   - Changed `r'static void yield\(\)'` to `r'static void yield\((?:void)?\)'` so `ESP8266SAM@1.1.1` (`render.c:50`) compiles cleanly.

## Screen and Touch Wiring Diagram

Display and touch share the same SPI bus (`SCK = 8`, `MISO = 2`, `MOSI = 7`).

| Display / Touch Pin | ESP32-C5 Pin | Note |
| :--- | :--- | :--- |
| `VCC` | `3.3V` | Use `3.3V` (or `5V` only if your module expects it on an onboard regulator) |
| `GND` | `GND` | Common ground |
| `SCK` / `T_CLK` | `GPIO 8` | Changed from upstream `GPIO 6` |
| `SDI (MOSI)` / `T_DIN` | `GPIO 7` | Shared between display and touch |
| `SDO (MISO)` / `T_DO` | `GPIO 2` | Shared between display and touch |
| `CS` (`TFT_CS`) | `GPIO 23` | Display chip select |
| `DC` (`TFT_DC`) | `GPIO 24` | Display data/command |
| `RST` (`TFT_RST`) | `EN / RST` | Tied to board reset (`-1` in firmware) |
| `LED` / `BL` (`TFT_BL`) | `GPIO 25` | Display backlight |
| `T_CS` (`TOUCH_CS`) | `GPIO 1` | Touch chip select |
| `T_IRQ` | Not connected | `-1` in firmware |

```text
Waveshare ESP32-C5-WIFI6-KIT           2.8" ILI9341 + XPT2046
----------------------------           ----------------------
3.3V  ------------------------------>  VCC
GND   ------------------------------>  GND
GPIO 8  ---------------------------->  SCK  + T_CLK   (moved from GPIO 6)
GPIO 7  ---------------------------->  MOSI + T_DIN
GPIO 2  <----------------------------  MISO + T_DO
GPIO 23 ---------------------------->  CS   (TFT_CS)
GPIO 24 ---------------------------->  DC   (TFT_DC)
EN/RST  ---------------------------->  RST  (TFT_RST)
GPIO 25 ---------------------------->  BL   (TFT_BL)
GPIO 1  ---------------------------->  T_CS (TOUCH_CS)
                                       T_IRQ (not connected)
```

## Flashing Files

Two options are provided. Use one option only (do not combine both).

### Option 1: Single Merged Binary

File: `option-1-merged/Bruce-esp32-c5-tft.bin`

| File | Offset |
| :--- | :--- |
| `option-1-merged/Bruce-esp32-c5-tft.bin` | `0x0` |

### Option 2: Separate Binaries

Files in `option-2-separate/`:

| File | Offset |
| :--- | :--- |
| `option-2-separate/bootloader.bin` | `0x2000` |
| `option-2-separate/partitions.bin` | `0x8000` |
| `option-2-separate/firmware.bin` | `0x10000` |

No `boot_app0.bin` is required because `custom_8Mb.csv` boots the `factory` partition at `0x10000`.

## Flashing Settings (ESP32C5 Flash Download Tool)

1. Select the `ESP32-C5` chip profile and your board's `COM` port (for example `COM9`, baud `460800`).
2. Keep `DoNotChgBin` checked (preserves the binary's `QIO` / `80MHz` flash settings). If unchecked, set `SPI MODE` to `QIO` and `SPI SPEED` to `80MHz`.
3. Click `ERASE` first to clear any old NVS data or stale touch calibration.
4. Load either Option 1 or Option 2 with the exact offsets above, then click `START`.

After booting for the first time, run the 4-corner touch calibration on the screen.

## Credits and Upstream License

This repository does not claim ownership or apply a custom license. It only provides a hardware-pin fix build (`SCK` moved from `GPIO 6` to `GPIO 8`) and `changes.patch` for Bruce firmware `1.17` (`2b6ba4d4`).

All firmware rights and licensing belong to the upstream project:
- Source: https://github.com/BruceDevices/firmware
- License: GNU Affero General Public License v3.0 (https://github.com/BruceDevices/firmware/blob/main/LICENSE)
