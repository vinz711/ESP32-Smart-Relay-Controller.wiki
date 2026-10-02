# Hardware Setup

This page describes the validated hardware configuration for the ESP32 Smart Relay Controller v3.2.8.

## Hardware Baseline

The v3.2.8 release uses a 4-channel relay configuration controlled by an ESP32 development board.

### Main Components

- ESP32 development board
- 4-channel relay module
- Relay power supply
- Jumper/connectors as required
- Controlled electrical loads

## 4-Channel Relay Board

The validated hardware configuration uses four relay channels.

![ESP32 4-Channel Relay Board](https://raw.githubusercontent.com/vinz711/ESP32-Smart-Relay-Controller/main/docs/images/esp32-4-channel-relay.jpg)

## Relay GPIO Mapping

| Relay | ESP32 GPIO |
|---|---:|
| Relay 1 | GPIO 5 |
| Relay 2 | GPIO 17 |
| Relay 3 | GPIO 16 |
| Relay 4 | GPIO 4 |

## Hardware Validation

The v3.2.8 baseline was validated using the 4-channel relay configuration.

Validation included:

- Relay output operation
- Individual relay control
- AUTO mode
- MANUAL mode
- Scheduler operation
- Emergency OFF behavior
- Relay state restoration
- Runtime tracking
- Web dashboard operation
- Wi-Fi operation
- OTA functionality

## Important

The GPIO mapping above is the validated mapping for the v3.2.8 4-channel hardware baseline.

Do not assume GPIO mappings from other relay-board variants are compatible with this configuration.

## Safety

The relay contacts may be used to control hazardous voltages depending on the connected load.

Always:

- Disconnect power before changing wiring.
- Verify relay terminal connections before energizing the system.
- Use appropriately rated wiring and protection.
- Keep low-voltage ESP32 circuitry isolated from hazardous mains wiring.
- Have mains wiring performed by a suitably qualified person where required.

## Related Pages

- Getting Started
- GPIO Mapping
- Dashboard and Relay Control
- Scheduler
- OTA Updates
- Troubleshooting