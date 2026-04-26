---
name: esphome-lvgl
description: Complete reference for ESPHome LVGL on M5Stack CoreS3 — widgets, styles, layouts, lambdas, HA integration, and troubleshooting.
inclusion: manual
---

# ESPHome LVGL Quick Reference

## M5Stack CoreS3 Hardware

- ESP32-S3, 16MB flash, quad PSRAM @ 80MHz
- Display: 320x240 ILI9342 (mipi_spi, model: M5CORE), invert_colors: true
- Touch: FT6336 (ft63x6) on I2C bsp_bus (SDA: GPIO12, SCL: GPIO11)
- PMU: AXP2101 — backlight via DLDO1 (2600-3300mV)
- IO Expander: AW9523B — display reset (P1_1/9), touch reset (P0_0/0)
- SPI: CLK GPIO36, MOSI GPIO37, CS GPIO3, DC GPIO35

## LVGL Core Rules

1. Color depth: RGB565 (16-bit)
2. Display: `auto_clear_enabled: false`, `update_interval: never`
3. PSRAM recommended for displays > 240x320
4. Built-in fonts: MONTSERRAT_8 through MONTSERRAT_48

## Widget Types

| Widget | Purpose | Integration |
|--------|---------|-------------|
| label | Text display | text_sensor, text |
| button | Push/toggle | binary_sensor, switch |
| buttonmatrix | Efficient button groups | — |
| switch | Toggle | switch |
| slider | Numeric input | number, sensor |
| arc | Circular input/display | number, sensor |
| bar | Progress bar | number, sensor |
| meter | Gauge with needles | — |
| image | Icon/image display | — |
| dropdown | Selection list | select |
| roller | Scroll selection | select |

## Style Properties

bg_color, bg_opa, text_color, text_font, border_width, radius, pad_all,
pad_top/bottom/left/right, width, height, align, opa

States: default, pressed, checked, disabled, focused

## Layout Systems

- Flex: `flex_flow: ROW|COLUMN|ROW_WRAP`, `flex_align_main/cross`
- Grid: `grid_rows: [FR(1), FR(1)]`, `grid_columns: [FR(1), FR(2)]`

## Lambda Patterns

```cpp
// NaN guard
if (isnan(x)) return std::string("--");

// Format float
char buf[32];
snprintf(buf, sizeof(buf), "%.1f kW", x / 1000.0);
return std::string(buf);

// Time
return id(ha_time).now().strftime("%H:%M");

// LVGL C API
lv_obj_add_flag(id(widget), LV_OBJ_FLAG_HIDDEN);
lv_obj_clear_flag(id(widget), LV_OBJ_FLAG_HIDDEN);
```

## HA Integration

```yaml
# Import sensor
sensor:
  - platform: homeassistant
    entity_id: sensor.xxx
    on_value:
      - lvgl.label.update:
          id: label_id
          text:
            format: "%.1f°C"
            args: ['x']

# Call HA action
- homeassistant.action:
    action: light.toggle
    data:
      entity_id: light.xxx
```

## Troubleshooting

- Widget not visible: check hidden flag, parent size, bg_opa
- Touch not working: verify touchscreen in `lvgl: touchscreens:`, check I2C
- Image recolor not working: set `image_recolor_opa: 100%`
- HA actions failing silently: enable "Allow device to perform HA actions" per device
- Meter needle not moving: check indicator ID in `lvgl.indicator.update`
