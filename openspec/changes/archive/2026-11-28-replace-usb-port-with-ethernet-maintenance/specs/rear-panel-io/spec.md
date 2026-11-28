## REMOVED Requirements

### Requirement: USB Port Is Firmware-Update Only
**Reason**: Not implementable as specified — the Raspberry Pi 4B's USB ports are host-only, so there's no way for an external PC to flash the Pi over USB the way you'd flash an MCU.
**Migration**: Replaced by the Ethernet Maintenance Port requirement below. Nano firmware updates now happen via SSH + `avrdude`/`arduino-cli` run on the Pi itself, over the Nano's existing internal USB link — no external USB connector is involved.

The rear-panel USB port SHALL be used exclusively for firmware updates; it SHALL NOT be used for audio, MIDI, or song-catalog data transfer.

#### Scenario: Firmware update over USB
- **WHEN** a firmware update is initiated over the USB port
- **THEN** the device accepts and applies the new firmware image

## ADDED Requirements

### Requirement: Ethernet Maintenance Port
The device SHALL provide a dedicated rear-panel Ethernet (RJ45) jack, wired to the Raspberry Pi's onboard Ethernet interface, separate from the KOSMO connector. It SHALL be used for maintenance access (SSH) to update the Pi's own software and to flash new Nano firmware from the Pi.

#### Scenario: Updating the Pi's software
- **WHEN** a maintainer connects over Ethernet and updates the Pi's software (e.g. via SSH + git pull and a service restart)
- **THEN** the device runs the updated software after the restart

#### Scenario: Flashing new Nano firmware
- **WHEN** a maintainer connects over Ethernet, SSHes into the Pi, and flashes new firmware to the Nano over its existing internal USB link
- **THEN** the Nano runs the newly flashed firmware
