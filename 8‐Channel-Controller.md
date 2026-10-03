# 8-Channel Controller

The ESP32 Smart Relay Controller includes an 8-channel development baseline starting with v3.3.0.

This version expands the controller from four to eight independently configurable relay channels while retaining the existing controller functionality.

## Current Status

**Development / Hardware Validation**

The current stable release remains **v3.2.8**, which is the validated 4-channel controller baseline.

v3.3.0 is being validated against the physical 8-channel relay hardware before it can become a stable release.

## Hardware

The 8-channel controller uses:

- ESP32 development board
- 8-channel relay board
- 5V relay supply
- Controlled electrical loads
- Required connectors and wiring

![ESP32 Smart Relay Controller — 8-channel relay hardware](https://raw.githubusercontent.com/vinz711/ESP32-Smart-Relay-Controller/main/docs/images/esp32-8-channel-relay.jpg)

## GPIO Mapping

| Relay | ESP32 GPIO |
|---:|---:|
| Relay 1 | GPIO 19 |
| Relay 2 | GPIO 18 |
| Relay 3 | GPIO 5 |
| Relay 4 | GPIO 17 |
| Relay 5 | GPIO 32 |
| Relay 6 | GPIO 33 |
| Relay 7 | GPIO 25 |
| Relay 8 | GPIO 14 |

### Relay Logic

The relay board uses active-LOW control.

| GPIO State | Relay |
|---|---|
| LOW | ON |
| HIGH | OFF |

## Dashboard

The 8-channel dashboard provides:

- 8 relay control cards
- Relay status
- Manual ON/OFF control
- AUTO / MANUAL modes
- Relay names and icons
- Runtime information
- Power information
- Next scheduled action
- Emergency control
- Activity logging
- System status

## Multiple Schedules

Each relay can have multiple schedules.

Schedules support:

- Start time
- Stop time
- Enabled weekdays
- AUTO mode operation
- Overnight schedules
- Independent schedules for each relay

## Responsive UI

The controller provides responsive layouts for desktop and mobile devices.

The UI supports:

- Desktop dashboard
- Mobile dashboard
- Dark theme
- Light theme

## Emergency Control

The controller provides an emergency ALL OFF function.

Emergency operation turns the relays OFF while preserving the previous relay state so that the controller can restore the previous state when normal operation resumes.

## Runtime and Power

The controller tracks relay runtime and provides software-based estimates for:

- Current power
- Daily energy
- Monthly energy
- Estimated electricity cost

These values are calculated from the configured relay wattage and runtime. They are software estimates and are not measurements from an electrical power meter.

## OTA Updates

The controller supports Arduino OTA updates after network initialization.

The ESP32 and development computer must be on a reachable network for OTA updates.

## Validation

The 8-channel controller is currently undergoing hardware and CI validation.

The validation process covers:

- Relay operation
- GPIO mapping
- Manual control
- AUTO mode
- Multiple schedules
- Emergency OFF
- State restoration
- Runtime tracking
- Power estimation
- Activity logging
- Responsive UI
- OTA functionality

**v3.2.8 remains the stable 4-channel release until the 8-channel validation cycle is completed.**