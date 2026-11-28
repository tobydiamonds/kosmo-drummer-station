# on-device-storage Specification

## Purpose
TBD - created by archiving change define-drummer-station-v1. Update Purpose after archive.
## Requirements
### Requirement: Raspberry Pi SD Card Holds Device Data
The device SHALL run on a Raspberry Pi and SHALL persist settings, onboard samples, songs, and setlists on its SD card, surviving power loss and power cycling.

#### Scenario: Data survives a power cycle
- **WHEN** the device is powered off and powered back on
- **THEN** previously saved settings, samples, songs, and setlists are available unchanged

#### Scenario: Saved Edit mode changes are written to the SD card
- **WHEN** the user saves Edit mode changes (long-press selector)
- **THEN** the updated song-slot and/or trigger-sample assignment is persisted to the SD card

#### Scenario: Unsaved Edit mode changes do not persist
- **WHEN** the device loses power while Edit mode has pending (unsaved) changes
- **THEN** those pending changes are lost and the SD card retains the last saved state

