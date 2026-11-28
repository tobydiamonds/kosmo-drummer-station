## MODIFIED Requirements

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
