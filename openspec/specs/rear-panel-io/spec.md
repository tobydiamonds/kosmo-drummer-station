# rear-panel-io Specification

## Purpose
TBD - created by archiving change define-drummer-station-v1. Update Purpose after archive.
## Requirements
### Requirement: Trigger Inputs Are Velocity-Sensitive
The device SHALL provide 4 rear-panel trigger input jacks (TRIGGERS IN), one per trigger (T1-T4), accepting an external analog trigger signal whose intensity (velocity) scales the playback volume of that trigger's assigned sample, up to a ceiling of that trigger's front-panel volume setting (T<n> VOL). T<n> VOL is never exceeded, regardless of hit intensity.

#### Scenario: Soft hit plays quieter than the ceiling
- **WHEN** a low-intensity trigger pulse arrives on TRIGGERS IN T<n>
- **THEN** the device plays T<n>'s assigned sample at a volume scaled down from T<n> VOL, proportional to the hit's intensity

#### Scenario: Hard hit plays at the ceiling, never above it
- **WHEN** a high-intensity trigger pulse arrives on TRIGGERS IN T<n>
- **THEN** the device plays T<n>'s assigned sample at T<n> VOL, and never louder than T<n> VOL regardless of how hard the hit was

### Requirement: Master/Slave Mode Switch
The device SHALL provide a rear-panel MODE switch selecting Master (M) or Slave (S) operation over the KOSMO connector's kosmo-world link. The kosmo-world link SHALL carry the same command set as the existing intra-system I2C kosmo protocol (defined in `kosmo.teensy41.song-manager`'s `Instruction` enum): `None`, `SetPartIndex`, `SetParts`, `Start`, `Stop`, `InitPart`, `InitParts`, `SetAutomation`, `Reset` — framed for CAN-bus/serial transport instead of I2C, so a Master device here stays interoperable with other Kosmo modules and song managers in the same rig.

#### Scenario: Master mode sends song-manager commands
- **WHEN** the MODE switch is set to M (Master)
- **THEN** the device sends kosmo song manager commands, from the shared command set above, over the KOSMO connector's kosmo-world link

#### Scenario: Slave mode receives song-manager commands
- **WHEN** the MODE switch is set to S (Slave)
- **THEN** the device receives and executes commands from the shared command set, sent by an external kosmo song manager over the KOSMO connector's kosmo-world link

#### Scenario: Start/Stop commands drive the local playback clock
- **WHEN** a Start or Stop command is received over the kosmo-world link while in Slave mode
- **THEN** the device starts or stops its own playback clock accordingly, the same effect as a local START/STOP button press

#### Scenario: SetPartIndex selects among the current song's 16 parts
- **WHEN** a `SetPartIndex` command is received over the kosmo-world link while in Slave mode
- **THEN** the device makes the specified part (0-15) of the current song active, and its display/Edit mode immediately reflect that part's tempo, trigger-sample assignments, and volumes (see `play-mode-ui`'s Songs Are Divided Into 16 Parts)

### Requirement: Main Output Is a Mixed Mono Signal
MAIN OUT SHALL carry a single mono signal mixing all 4 trigger sample outputs, scaled by each trigger's volume setting and the main volume setting.

#### Scenario: Main out reflects mix
- **WHEN** samples are playing on one or more triggers
- **THEN** MAIN OUT outputs their mono mix, scaled by each trigger's volume and the main volume

### Requirement: Click Output Is a Mono Click Signal
CLICK OUT SHALL carry a mono signal of the click samples, scaled by the click volume setting, independent of MAIN OUT.

#### Scenario: Click out reflects click volume
- **WHEN** the click is on and playing
- **THEN** CLICK OUT outputs the click signal scaled by the current click volume, and this signal is independent of MAIN OUT's content

### Requirement: Ethernet Maintenance Port
The device SHALL provide a dedicated rear-panel Ethernet (RJ45) jack, wired to the Raspberry Pi's onboard Ethernet interface, separate from the KOSMO connector. It SHALL be used for maintenance access (SSH) to update the Pi's own software and to flash new Nano firmware from the Pi.

#### Scenario: Updating the Pi's software
- **WHEN** a maintainer connects over Ethernet and updates the Pi's software (e.g. via SSH + git pull and a service restart)
- **THEN** the device runs the updated software after the restart

#### Scenario: Flashing new Nano firmware
- **WHEN** a maintainer connects over Ethernet, SSHes into the Pi, and flashes new firmware to the Nano over its existing internal USB link
- **THEN** the Nano runs the newly flashed firmware

### Requirement: KOSMO Real-Time Clock Pulse
The device SHALL reserve one twisted pair in the KOSMO cable, separate from the pair carrying the CAN-bus command link (see Master/Slave Mode Switch), to carry a dedicated 24 PPQN (pulses-per-quarter-note) real-time clock signal. In Master mode, the device SHALL output this pulse train, reflecting its live tempo (the active part's current BPM). In Slave mode, the device SHALL derive its real-time playback timing from this pulse signal rather than from CAN command timestamps. The pulse stream SHALL run only while the playback clock is started.

#### Scenario: Master mode outputs clock pulses while running
- **WHEN** the device is in Master mode and the playback clock is started
- **THEN** the device outputs 24 clock pulses per quarter note on the reserved KOSMO pair, matching its current live tempo

#### Scenario: No pulses while stopped
- **WHEN** the device is in Master mode and the playback clock is stopped
- **THEN** no clock pulses are output on the reserved KOSMO pair

#### Scenario: Slave mode derives timing from the pulse signal
- **WHEN** the device is in Slave mode and receiving clock pulses on the reserved KOSMO pair
- **THEN** the device uses those pulses, not CAN command timestamps, as its real-time playback timing source

