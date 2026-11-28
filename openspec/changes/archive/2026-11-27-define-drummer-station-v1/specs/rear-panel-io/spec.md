## ADDED Requirements

### Requirement: Trigger Inputs Are Velocity-Sensitive
The device SHALL provide 4 rear-panel trigger input jacks (TRIGGERS IN), one per trigger (T1-T4), accepting an external analog trigger signal whose intensity (velocity) scales the playback volume of that trigger's assigned sample, up to a ceiling of that trigger's front-panel volume setting (T<n> VOL). T<n> VOL is never exceeded, regardless of hit intensity.

#### Scenario: Soft hit plays quieter than the ceiling
- **WHEN** a low-intensity trigger pulse arrives on TRIGGERS IN T<n>
- **THEN** the device plays T<n>'s assigned sample at a volume scaled down from T<n> VOL, proportional to the hit's intensity

#### Scenario: Hard hit plays at the ceiling, never above it
- **WHEN** a high-intensity trigger pulse arrives on TRIGGERS IN T<n>
- **THEN** the device plays T<n>'s assigned sample at T<n> VOL, and never louder than T<n> VOL regardless of how hard the hit was

### Requirement: USB Port Is Firmware-Update Only
The rear-panel USB port SHALL be used exclusively for firmware updates; it SHALL NOT be used for audio, MIDI, or song-catalog data transfer.

#### Scenario: Firmware update over USB
- **WHEN** a firmware update is initiated over the USB port
- **THEN** the device accepts and applies the new firmware image

### Requirement: Master/Slave Mode Switch
The device SHALL provide a rear-panel MODE switch selecting Master (M) or Slave (S) operation over the KOSMO connector's kosmo-world link.

#### Scenario: Master mode sends song-manager commands
- **WHEN** the MODE switch is set to M (Master)
- **THEN** the device sends kosmo song manager commands over the KOSMO connector's kosmo-world link

#### Scenario: Slave mode receives song-manager commands
- **WHEN** the MODE switch is set to S (Slave)
- **THEN** the device receives commands from a kosmo song manager over the KOSMO connector's kosmo-world link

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
