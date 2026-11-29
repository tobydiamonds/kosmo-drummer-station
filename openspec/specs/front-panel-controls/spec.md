# front-panel-controls Specification

## Purpose
TBD - created by archiving change define-drummer-station-v1. Update Purpose after archive.
## Requirements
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

### Requirement: Each Trigger Has a Fire Button and Yellow Activity LED
The device SHALL provide 4 trigger control groups (T1-T4), each with a yellow activity LED and a momentary fire button. The fire button SHALL always play a sample for audition: the trigger's currently *assigned* sample when its Sample Picker is not open, or the currently *highlighted* (not-yet-assigned) candidate sample when its Sample Picker is open — letting the user preview a candidate before committing to it.

#### Scenario: Trigger activity LED
- **WHEN** trigger T<n> is triggered, whether via its rear-panel trigger input or its front-panel fire button
- **THEN** T<n>'s yellow activity LED lights momentarily

#### Scenario: Firing the assigned sample for audition
- **WHEN** the user presses trigger T<n>'s fire button while T<n>'s Sample Picker is not open
- **THEN** the device plays T<n>'s currently assigned sample immediately at T<n>'s full VOL setting (a button press carries no intensity/velocity, unlike a rear-panel trigger pulse)

#### Scenario: Previewing a candidate while browsing
- **WHEN** the user presses trigger T<n>'s fire button while T<n>'s Sample Picker is open
- **THEN** the device plays the currently highlighted (not-yet-assigned) sample immediately, without changing T<n>'s assignment

### Requirement: Each Trigger's Encoder Is Mode-Dependent
The device SHALL provide one push-encoder per trigger (T1-T4) whose behavior depends on the current mode/page: in Play mode or while Edit mode Page 2 is displayed, turning it adjusts that trigger's output volume (`T<n> VOL`); while Edit mode Page 1 is displayed, turning it browses that trigger's onboard sample list (opening the Sample Picker, see `edit-mode-ui`) and pressing it assigns the highlighted sample.

#### Scenario: Encoder adjusts volume in Play mode
- **WHEN** the user turns trigger T<n>'s encoder while the device is in Play mode
- **THEN** T<n>'s output volume changes immediately

#### Scenario: Encoder adjusts volume on Edit mode Page 2
- **WHEN** the user turns trigger T<n>'s encoder while Edit mode Page 2 is displayed
- **THEN** T<n>'s output volume changes immediately, and the new value is reflected as T<n> VOL

#### Scenario: Encoder browses samples on Edit mode Page 1
- **WHEN** the user turns trigger T<n>'s encoder while Edit mode Page 1 is displayed
- **THEN** the device opens and scrolls T<n>'s Sample Picker (see `edit-mode-ui`)

