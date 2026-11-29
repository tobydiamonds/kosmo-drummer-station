## MODIFIED Requirements

### Requirement: Mode LED Indicates Active Mode
The device SHALL provide a Mode LED — not a dedicated button — that is solid green while the device is in Play mode and solid red while in Edit mode. Switching modes is done via the primary selector's long-press (see Primary Selector Navigates and Confirms), not a separate MODE button. Until the Pi has finished loading and the Nano↔Pi link is established, the Mode LED SHALL blink at a 150ms interval instead of showing a solid mode color.

#### Scenario: Mode LED reflects Play mode
- **WHEN** the device is in Play mode
- **THEN** the Mode LED is solid green

#### Scenario: Mode LED reflects Edit mode
- **WHEN** the device is in Edit mode
- **THEN** the Mode LED is solid red

#### Scenario: Blinking while waiting for the Pi
- **WHEN** the device has powered on and the Pi has not yet finished loading and established its link with the Nano
- **THEN** the Mode LED blinks at a 150ms interval, not a solid color

#### Scenario: Solid color resumes once loaded
- **WHEN** the Pi finishes loading and the Nano↔Pi link is established
- **THEN** the Mode LED stops blinking and shows solid green, matching the device's boot-into-Play-mode behavior (see `play-mode-ui`)
