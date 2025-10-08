# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Home Assistant configuration repository. Home Assistant is an open-source home automation platform that integrates with smart home devices, sensors, and services. The configuration is written primarily in YAML and controls automations, scripts, scenes, and integrations.

## Architecture

### Configuration Structure

Home Assistant follows a modular configuration approach with broken-out YAML files:

- **configuration.yaml**: Main configuration file that includes other YAML files and defines core integrations (locks, fans, covers, plant sensors, iOS actions)
- **automations.yaml**: Automation definitions (large file, 30k+ tokens)
- **scripts.yaml**: Reusable scripts for common tasks (light effects, fog/strobe control, vacuum control, etc.)
- **lights.yaml**: Light entity configurations
- **sensors.yaml**: Sensor platform definitions
- **scenes.yaml**: Scene definitions
- **groups.yaml**: Group definitions
- **templates.yaml**: Template helpers
- **notify.yaml**: Notification configurations

### ESPHome Devices

The `esphome/` directory contains firmware configurations for ESP32/ESP8266 microcontroller-based devices:

- **garage-door-opener.yaml**: ESP8266-based garage door controller
- **water-softener-salt-level.yaml**: Water softener monitoring
- **jumpscare-head.yaml**: Halloween decoration controller
- **master-controller.yaml**: Central controller device
- **esp32dev-ble-presense-sensor.yaml**: BLE presence detection
- **test.yaml**: Test device configuration

ESPHome configs use secrets from `esphome/secrets.yaml` for WiFi credentials and API keys.

### Custom Components

Located in `custom_components/`, these extend Home Assistant functionality:

- **hacs**: Home Assistant Community Store for managing custom integrations
- **tryfi**: Integration for TryFi pet tracker devices
- **watchman**: Monitors for missing or broken entities/services
- **dyson_cloud/dyson_local**: Dyson device integrations
- **smartthinq_sensors**: LG ThinQ smart appliances
- **meross_lan**: Meross smart device integration
- **ge_home**: GE appliance integration
- **ble_monitor**: Bluetooth device monitoring
- **moonraker**: 3D printer monitoring (Klipper/Moonraker)
- **scheduler**: Advanced scheduling
- **browser_mod**: Browser control and dashboards
- **simpleicons/cupertino**: UI icon packs
- **amplifi**: AmpliFi router integration
- **holidays**: Holiday calendar integration

### Template Entities

The main configuration defines several template platforms:

- **Lock template**: Virtual deadbolt lock (input_boolean wrapper)
- **Fan template**: Living room fan with speed control
- **Cover templates**:
  - Master bedroom blinds (tilt position control)
  - Garage door (binary sensor + button press control)

### Blueprints

Located in `blueprints/`, these provide reusable automation/script patterns:

- `automation/homeassistant/motion_light.yaml`: Motion-activated lighting
- `automation/homeassistant/notify_leaving_zone.yaml`: Zone departure notifications
- `automation/Daniel/bathroom_fan.yaml`: Bathroom fan automation
- `script/homeassistant/confirmable_notification.yaml`: Confirmable notifications

## Key Patterns

### Secrets Management

Sensitive data (passwords, API keys, tokens) MUST be stored in `secrets.yaml` (gitignored) and referenced using `!secret key_name` syntax. Never commit actual secrets to version control.

### Entity IDs and Unique IDs

- Entity IDs follow the pattern `domain.name` (e.g., `light.living_room_ceiling_lights`)
- Template entities should include `unique_id` fields (UUIDs) for proper entity registry management
- Device IDs are used in automation device triggers/actions

### Include Directives

The main configuration uses include directives:

- `!include filename.yaml`: Include entire file
- `!include_dir_merge_named dirname`: Merge all YAML files in directory as named keys

### Script Effects

Multiple scripts implement theatrical lighting effects:

- Flicker effects for multiple light zones (porch, landscape, garage, chandelier)
- Fog machine control with timing
- Strobe light effects
- Sound effects with volume control
- Combined effect scripts (e.g., `flicker_all_lights`)

### iOS Integration

The configuration defines iOS actions for quick access (long-press home icon):

- `unlock_front_door`: Front door unlock
- `open_garage`: Garage door control

## Common Tasks

### Checking Configuration

Use Home Assistant's built-in configuration check before reloading:

```bash
ha core check
```

### Reloading Configuration

After making changes to YAML files:

```bash
ha core restart
```

Or reload specific components without restart:

- Automations: Developer Tools → YAML → Automations
- Scripts: Developer Tools → YAML → Scripts
- Themes: Developer Tools → YAML → Themes

### ESPHome Device Management

To compile and upload ESPHome firmware:

```bash
esphome compile esphome/device-name.yaml
esphome upload esphome/device-name.yaml
```

For OTA updates, devices must be on the network with their API encryption keys configured.

### Working with Templates

Home Assistant uses Jinja2 templating. Common patterns:

- State access: `{{ states('entity_id') }}`
- Attribute access: `{{ state_attr('entity_id', 'attribute') }}`
- Conditionals: `{% if condition %}...{% endif %}`
- Filters: `{{ value | round(1) }}`, `{{ value | int }}`

### Automation Development

When creating/modifying automations:

1. Use unique `alias` for human-readable names
2. Include `mode` (single, restart, queued, parallel) to control concurrent execution
3. Test triggers in Developer Tools → Events before deploying
4. Use conditions to prevent unwanted execution
5. Consider using blueprints for reusable patterns

## Notes

- The platform runs on Home Assistant OS (based on git status showing haos kernel)
- Configuration is version-controlled with Git but not yet committed (all files are untracked)
- The `.gitignore` includes comprehensive exclusions for Home Assistant runtime files (.storage/, databases, logs, secrets)
- Custom component Python code follows standard Home Assistant integration patterns
