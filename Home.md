# ESP32 Smart Relay Controller

Welcome to the **ESP32 Smart Relay Controller** Wiki.

A Wi-Fi-enabled ESP32 relay controller with a responsive web dashboard, scheduling, manual control, emergency control, runtime tracking, power estimation, Wi-Fi configuration, and OTA firmware updates.

## Current Stable Release

**v3.2.8**

v3.2.8 is the validated **4-channel relay hardware baseline**.

### Hardware

- ESP32 development board
- 4-channel relay module
- 5V relay supply
- Wi-Fi network
- Controlled AC/DC loads as required

### Relay GPIO Mapping

| Relay | ESP32 GPIO |
|-------|------------|
| Relay 1 | GPIO 5 |
| Relay 2 | GPIO 17 |
| Relay 3 | GPIO 16 |
| Relay 4 | GPIO 4 |

## Main Features

- 4-channel relay control
- AUTO and MANUAL modes
- Multiple schedules per relay
- Weekday-based scheduling
- Overnight schedules
- Manual relay control
- Emergency ALL OFF
- Emergency-state restoration
- Runtime tracking
- Power usage estimation
- Per-relay power configuration
- Activity logging
- Wi-Fi configuration
- Responsive web dashboard
- OTA firmware updates
- mDNS support
- Safe relay initialization
- Persistent configuration

## Documentation

### Getting Started
Learn how to prepare the ESP32, flash the firmware, connect to Wi-Fi, and access the web dashboard.

### Hardware Setup
Hardware requirements, relay-board connection, power considerations, and the validated 4-channel configuration.

### GPIO Mapping
Detailed relay-to-GPIO mapping for the validated v3.2.8 hardware configuration.

### Dashboard and Relay Control
Learn how to use AUTO/MANUAL modes, control individual relays, and view system status.

### Scheduler
Configure schedules, weekdays, start/stop times, multiple schedules, and overnight operation.

### Emergency OFF and Resume
Understand the emergency shutdown behavior and how the previous relay state is restored.

### Wi-Fi Configuration
Configure the ESP32 network connection and access the web interface.

### OTA Updates
Update the ESP32 firmware over the network after the initial firmware installation.

### Troubleshooting
Common hardware, Wi-Fi, scheduler, relay, and OTA troubleshooting procedures.

### Development and Contributing
Development workflow, repository structure, testing requirements, pull requests, and release process.

## Development Workflow

The project follows:

**Feature branch → Pull Request → CI build → Hardware testing → Merge → Release**

Firmware or hardware-related changes should be validated on the actual 4-channel relay hardware before being included in a release.

## Repository

The source code, firmware, documentation, roadmap, and releases are maintained in the GitHub repository.

**Stable baseline:** `v3.2.8`