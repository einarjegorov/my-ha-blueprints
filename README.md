# My Home Assistant Blueprints

A small collection of Home Assistant blueprints.

## Blueprints

### Solar surplus device toggle

Path: `automation/solar/solar_surplus_device_toggle.yaml`

Toggles a device based on solar production, grid import, and grid export thresholds. It supports:

- Independent solar, grid import, and grid export thresholds
- Toggleable threshold checks
- `and` / `or` threshold logic
- Separate turn-on and turn-off delays
- Separate advanced condition gates for the on and off actions
- User-defined on and off action sequences

This is useful for loads such as EV charging, water heating, or other devices that should run only when solar production and grid flow conditions are favorable.
