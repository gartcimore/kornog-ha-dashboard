# kornog-ha-dashboard

ESPHome LVGL dashboard running on an M5Stack CoreS3, integrated with Home Assistant.

## Hardware

- **Board:** M5Stack CoreS3 (ESP32-S3, 16MB flash, PSRAM, 320x240 ILI9342 display, FT6336 capacitive touch)
- **Framework:** ESPHome with esp-idf
- **Graphics:** LVGL v9 via ESPHome component

## Project Structure

```
esphome/
  kornog-dashboard.yaml    # Main device config
  common/                  # Reusable packages
    wifi.yaml
    base.yaml
  pages/                   # LVGL page includes (future)
secrets.yaml               # WiFi/API credentials (git-ignored)
.kiro/
  steering/                # Kiro agent steering files
  skills/                  # Kiro skills (esphome-lvgl reference)
```

## Getting Started

1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your credentials
2. Flash via ESPHome dashboard or CLI:
   ```
   esphome run esphome/kornog-dashboard.yaml
   ```

## Kiro Agent Setup

This project includes steering files and skills adapted from [bruxy70/ha-development](https://github.com/bruxy70/ha-development) for AI-assisted ESPHome/LVGL development.
