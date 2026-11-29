# edit-mode-ui Specification

## Purpose
TBD - created by archiving change define-drummer-station-v1. Update Purpose after archive.
## Requirements
### Requirement: Edit Mode Has Two Pages
Edit mode SHALL consist of exactly 2 pages, selectable by short-pressing the selector, with the display showing the current page number out of 2 (e.g. "1/2").

#### Scenario: Switching pages
- **WHEN** the user short-presses the selector while in Edit mode
- **THEN** the device toggles between Page 1 and Page 2, and the page indicator updates accordingly

### Requirement: Edit Mode Page 1 — Song Slot and Trigger Sample Assignment
Edit mode Page 1 SHALL show the current song's index and name, the active part's tempo, and the active part's 4 trigger sample assignments (abbreviated if too long) (see `play-mode-ui`'s Songs Are Divided Into 16 Parts), and SHALL allow changing which song occupies the current slot and which sample is assigned to each trigger on the active part.

#### Scenario: Page 1 display
- **WHEN** the device is in Edit mode on Page 1
- **THEN** the display shows "SONG <index>/<total>: <song name>  1/2", "TEMPO: <bpm> BPM", and the T1-T4 sample names, all from the active part

#### Scenario: Changing the song in the current slot
- **WHEN** the user scrolls the selector while on Page 1 outside the trigger-sample picker
- **THEN** the device changes which song from the song catalog occupies the current slot, as a pending (unsaved) change

### Requirement: Trigger Sample Picker
Turning a trigger's encoder while on Edit mode Page 1 SHALL open a full-list picker view for that trigger, scrollable through all onboard samples, marking the currently-assigned sample and showing a "..." indicator when more entries exist above or below. While the picker is open, the trigger's dedicated fire button plays the currently highlighted candidate for preview (see `front-panel-controls`), without assigning it.

#### Scenario: Opening the picker by scrolling
- **WHEN** the user turns trigger T<n>'s encoder while on Edit mode Page 1 and T<n>'s picker is not yet open
- **THEN** the display switches to a full list of onboard samples for T<n>, with the currently assigned sample marked with "*", and further turning scrolls through the list

#### Scenario: Previewing a candidate while browsing
- **WHEN** the user presses trigger T<n>'s fire button while T<n>'s picker is open
- **THEN** the device plays the currently highlighted sample immediately, without assigning it or closing the picker

#### Scenario: Assigning a sample
- **WHEN** the user scrolls to a sample and presses the trigger's encoder while T<n>'s picker is open
- **THEN** the device assigns that sample to T<n> on the active part, as a pending (unsaved) change, and returns to the Page 1 view

#### Scenario: Leaving the picker unchanged
- **WHEN** the user presses BACK while the picker is open
- **THEN** the device leaves T<n>'s assigned sample unchanged and returns to the Page 1 view

### Requirement: Edit Mode Page 2 — Volume Levels
Edit mode Page 2 SHALL show the active part's click volume, main volume, and each trigger's volume as percentages, updating live as the corresponding encoders are turned.

#### Scenario: Page 2 display
- **WHEN** the device is in Edit mode on Page 2
- **THEN** the display shows "CLICK VOL: <pct>%  2/2", "MAIN VOL: <pct>%", and T1-T4 volume percentages for the active part, showing "(empty)" for a trigger with no sample assigned

### Requirement: Saving and Discarding Edit Mode Changes
Pending song-slot and trigger-sample changes made in Edit mode SHALL only take effect when explicitly saved. Tempo and volume changes take effect immediately as hardware-live controls and are not part of this pending/save state.

#### Scenario: Saving via long-press
- **WHEN** the user long-presses the selector while in Edit mode
- **THEN** all pending song-slot and trigger-sample changes are committed, and the device returns to Play mode

#### Scenario: Discarding via Back
- **WHEN** the user presses BACK while in Edit mode with pending song-slot or trigger-sample changes
- **THEN** those pending changes are discarded, and the device returns to Play mode

