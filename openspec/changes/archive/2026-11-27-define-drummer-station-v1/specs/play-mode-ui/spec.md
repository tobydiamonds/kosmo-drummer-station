## ADDED Requirements

### Requirement: Setlist Selection View
While in Play mode with no setlist entered, the device SHALL display a scrollable list of setlists, each showing its name and song count, with a scroll indicator when more entries exist above or below the visible list. On startup, the device SHALL always boot into this view, regardless of what was displayed before the last power-off.

#### Scenario: Startup shows the setlist list
- **WHEN** the device powers on
- **THEN** the display shows the setlist selection view, not the last-viewed song or setlist

#### Scenario: Browsing setlists
- **WHEN** the device is in Play mode showing the setlist list
- **THEN** the display shows each setlist's name and song count, e.g. "Øllumunati Nov 26 (10)"

#### Scenario: More entries indicator
- **WHEN** the setlist list has entries above or below the currently visible ones
- **THEN** the display shows a "..." indicator at the corresponding edge of the list

#### Scenario: Entering a setlist
- **WHEN** the user presses the selector while a setlist is highlighted
- **THEN** the device enters that setlist and switches to the song view, starting at the setlist's first song

### Requirement: Song View
While in Play mode with a setlist entered, the device SHALL display the current song's index within the setlist, song name, tempo, and the sample name assigned to each of the 4 triggers.

#### Scenario: Song view display
- **WHEN** the device is in Play mode with a setlist entered
- **THEN** the display shows "SONG <index>/<total>: <song name>", "TEMPO: <bpm> BPM", and the T1-T4 sample names, truncated with "..." if too long to fit

#### Scenario: Scrolling to another song
- **WHEN** the user scrolls the selector while in the song view
- **THEN** the device switches playback to the newly selected song's index immediately, without persisting this as a change to the setlist's stored song order

#### Scenario: Returning to the setlist list
- **WHEN** the user presses BACK while in the song view
- **THEN** the device returns to the setlist selection view
