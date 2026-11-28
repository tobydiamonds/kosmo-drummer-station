# front-panel-controls Specification

## Purpose
TBD - created by archiving change define-drummer-station-v1. Update Purpose after archive.
## Requirements
### Requirement: Mode LED Indicates Active Mode
The device SHALL provide a Mode LED — not a dedicated button — that is solid green while the device is in Play mode and solid red while in Edit mode. Switching modes is done via the primary selector's long-press (see Primary Selector Navigates and Confirms), not a separate MODE button.

#### Scenario: Mode LED reflects Play mode
- **WHEN** the device is in Play mode
- **THEN** the Mode LED is solid green

#### Scenario: Mode LED reflects Edit mode
- **WHEN** the device is in Edit mode
- **THEN** the Mode LED is solid red

### Requirement: Back Button Discards Unsaved Changes
The device SHALL provide a BACK button that exits the current edit context without committing any pending changes.

#### Scenario: Discarding Edit mode changes
- **WHEN** the user presses BACK while in Edit mode with unsaved changes pending
- **THEN** the device discards the pending changes and exits Edit mode back to Play mode

### Requirement: Primary Selector Navigates, Confirms, and Toggles Mode
The device SHALL provide a single rotary push-encoder ("selector") used to scroll lists/values and, via press, to confirm selections or toggle between Play and Edit mode, with press semantics depending on context (short press vs. long press).

#### Scenario: Long press in Play mode enters Edit mode
- **WHEN** the user long-presses the selector while the device is in Play mode
- **THEN** the device switches to Edit mode and the Mode LED turns solid red

#### Scenario: Short press changes Edit mode page
- **WHEN** the user short-presses the selector while in Edit mode
- **THEN** the device switches between Edit mode Page 1 and Page 2

#### Scenario: Long press saves Edit mode changes and returns to Play mode
- **WHEN** the user long-presses the selector while in Edit mode
- **THEN** the device commits any pending song-slot/trigger-sample changes, exits to Play mode, and the Mode LED turns solid green

### Requirement: Tempo Control Is Live In Any Mode
The device SHALL provide a TEMPO rotary encoder and a TAP button that adjust the current song's tempo (BPM) immediately, regardless of whether the device is in Play mode or Edit mode.

#### Scenario: Turning the tempo knob in Play mode
- **WHEN** the user turns the TEMPO knob while the device is in Play mode
- **THEN** the tempo updates immediately and the new BPM is reflected on the display

#### Scenario: Tapping tempo
- **WHEN** the user presses TAP at a steady interval at least twice
- **THEN** the device computes a BPM from the tap interval and sets it as the current tempo

### Requirement: Start/Stop Controls the Playback Clock
The device SHALL provide a START/STOP button that toggles the playback/click clock between running and stopped.

#### Scenario: Starting playback
- **WHEN** the user presses START/STOP while the clock is stopped
- **THEN** the device starts the playback clock

#### Scenario: Stopping playback
- **WHEN** the user presses START/STOP while the clock is running
- **THEN** the device stops the playback clock

### Requirement: Main Volume Encoder Is Always Live
The device SHALL provide a MAIN rotary encoder that continuously controls the main output mix volume, independent of the active mode or displayed Edit page.

#### Scenario: Adjusting main volume
- **WHEN** the user turns the MAIN encoder
- **THEN** the main output volume changes immediately, and the new value is reflected as MAIN VOL on Edit mode Page 2 if that page is displayed

### Requirement: Click Section Controls Click Output
The device SHALL provide a CLICK section with: a green BPM-indicator LED, a fire/audition button, a rotary encoder that continuously controls click output volume, and a front-panel headphone jack carrying the click signal for private monitoring.

#### Scenario: BPM LED pulses with tempo while running
- **WHEN** the playback clock is started (via START/STOP)
- **THEN** the CLICK section's green LED pulses at the current tempo (BPM)

#### Scenario: BPM LED is idle while stopped
- **WHEN** the playback clock is stopped
- **THEN** the CLICK section's green LED does not pulse

#### Scenario: Firing the click for audition
- **WHEN** the user presses the CLICK fire button
- **THEN** the device plays one click sound immediately, regardless of whether the playback clock is running

#### Scenario: Adjusting click volume
- **WHEN** the user turns the CLICK volume encoder
- **THEN** the click output volume changes immediately, and the new value is reflected as CLICK VOL on Edit mode Page 2 if that page is displayed

#### Scenario: Monitoring click on headphones
- **WHEN** headphones are plugged into the front-panel CLICK headphone jack
- **THEN** the click signal is audible on the headphones, independent of the rear-panel CLICK OUT connector

### Requirement: Each Trigger Has a Selector/Fire Button, Volume Encoder, and Yellow Activity LED
The device SHALL provide 4 trigger control groups (T1-T4), each with: a yellow activity LED, a push-encoder ("trigger selector") that browses and assigns an onboard sample while that trigger's Sample Picker is open and otherwise fires/auditions that trigger's currently assigned sample when pressed, and a rotary encoder that continuously controls that trigger's output volume.

#### Scenario: Trigger activity LED
- **WHEN** trigger T<n> is triggered, whether via its rear-panel trigger input or its front-panel selector fire action
- **THEN** T<n>'s yellow activity LED lights momentarily

#### Scenario: Firing a trigger for audition
- **WHEN** the user presses trigger T<n>'s selector while T<n>'s Sample Picker is not open
- **THEN** the device plays T<n>'s currently assigned sample immediately at T<n>'s full VOL setting (a button press carries no intensity/velocity, unlike a rear-panel trigger pulse), useful for deciding which sample to use

#### Scenario: Adjusting a trigger's volume
- **WHEN** the user turns trigger T<n>'s volume encoder
- **THEN** T<n>'s output volume changes immediately, and the new value is reflected as T<n> VOL on Edit mode Page 2 if that page is displayed

