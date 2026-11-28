## ADDED Requirements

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
