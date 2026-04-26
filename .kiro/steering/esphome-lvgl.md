---
inclusion: fileMatch
fileMatchPattern: "**/*.yaml"
---

# ESPHome LVGL Development Guidelines

You are working on an ESPHome LVGL project for an M5Stack CoreS3 (ESP32-S3, 320x240 ILI9342 display, FT6336 capacitive touch, PSRAM).

## Hardware Reference

- Board: M5Stack CoreS3 — ESP32-S3, 16MB flash, quad PSRAM
- Display: 320x240 ILI9342 via MIPI SPI (platform: mipi_spi, model: M5CORE)
- Touch: FT6336 capacitive (platform: ft63x6) on I2C bus `bsp_bus`
- PMU: AXP2101 (battery, power rails)
- IO Expander: AW9523B (display reset, touch reset, boost enable)
- External components from `github://m5stack/esphome-yaml/components`

## ESPHome YAML Rules

- 2-space indentation
- IDs: lowercase_snake_case
- Display must have `auto_clear_enabled: false` and `update_interval: never`
- LVGL uses v9 in current ESPHome
- Color depth: RGB565 (16-bit)
- Use `on_release` (not `on_value`) for sliders/arcs calling HA services
- Always set `image_recolor_opa: 100%` when using `image_recolor`
- Use `scrollbar_mode: "off"` AND `scrollable: false` on containers
- Lambda text returns must be `std::string`
- NaN check: `if (isnan(x)) return std::string("--");`

## LVGL Widget Quick Reference

- `label` — text display, update with `lvgl.label.update`
- `button` — push/toggle, use `checkable: true` for toggle
- `buttonmatrix` — memory-efficient button groups (~8 bytes vs ~200 per button)
- `switch` / `checkbox` — toggle controls
- `slider` / `arc` — numeric input with knob
- `meter` — gauge with scales, needles, tick marks
- `bar` — progress indicator
- `image` — icon display, use `binary:` format for recoloring

## HA Integration Pattern

```yaml
# HA -> Display
sensor:
  - platform: homeassistant
    entity_id: sensor.xxx
    on_value:
      - lvgl.label.update:
          id: my_label
          text:
            format: "%.1f°C"
            args: ['x']

# Display -> HA
- button:
    on_click:
      - homeassistant.action:
          action: light.toggle
          data:
            entity_id: light.xxx
```

## Key Documentation

- ESPHome LVGL: https://esphome.io/components/lvgl/
- ESPHome LVGL widgets: https://esphome.io/components/lvgl/widgets.html
- LVGL cookbook: https://esphome.io/cookbook/lvgl/
