## MODIFIED Requirements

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
