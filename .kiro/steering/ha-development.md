---
inclusion: auto
---

# Home Assistant Development Guidelines

This project is an ESPHome LVGL dashboard for Home Assistant running on an M5Stack CoreS3.

## Project Conventions

- ESPHome configs live in `esphome/`
- Reusable packages in `esphome/common/`
- Secrets in `secrets.yaml` (git-ignored), example in `secrets.yaml.example`
- LVGL page designs may be split into includes under `esphome/pages/`

## Design Principles (from ISA-101 / EEMUA 201)

- Dark background (0x000000), muted baseline — color only for anomalies
- Information hierarchy: overview → area → device → diagnostics
- Values bigger than labels
- Minimum 48x48px touch targets
- Alarm colors reserved: red=critical, orange=high, yellow=medium, blue=advisory
- Color is never the sole indicator — always pair with text/icon

## Architecture Approach

- Think in data flows: HA sensor → ESPHome sensor → LVGL widget update
- Bidirectional sync: HA → display (on_value), display → HA (homeassistant.action), feedback via HA sensor update
- Handle edge cases: NaN values, WiFi loss, HA restart, first boot
- Use packages for reusable config fragments
- Memory-conscious: prefer buttonmatrix over individual buttons, limit custom fonts

## When Writing ESPHome YAML

1. Match existing patterns in the codebase
2. Use established naming conventions
3. Write complete YAML — no `...` or `# TODO` placeholders
4. Include comments for non-obvious parts (especially lambdas)
5. Handle NaN, empty strings, and disconnection states

## Reference

- Adapted from [bruxy70/ha-development](https://github.com/bruxy70/ha-development)
- ESPHome docs: https://esphome.io/
- LVGL component: https://esphome.io/components/lvgl/
