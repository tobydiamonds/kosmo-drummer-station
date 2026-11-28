## MODIFIED Requirements

### Requirement: Song View
While in Play mode with a setlist entered, the device SHALL display the current song's index within the setlist, song name, and the active part's tempo and the sample name assigned to each of the 4 triggers (see Songs Are Divided Into 16 Parts).

#### Scenario: Song view display
- **WHEN** the device is in Play mode with a setlist entered
- **THEN** the display shows "SONG <index>/<total>: <song name>", "TEMPO: <bpm> BPM", and the T1-T4 sample names from the active part, truncated with "..." if too long to fit

#### Scenario: Scrolling to another song
- **WHEN** the user scrolls the selector while in the song view
- **THEN** the device switches playback to the newly selected song's index immediately, without persisting this as a change to the setlist's stored song order

#### Scenario: Returning to the setlist list
- **WHEN** the user presses BACK while in the song view
- **THEN** the device returns to the setlist selection view

## ADDED Requirements

### Requirement: Songs Are Divided Into 16 Parts
Each song SHALL consist of 16 parts, each holding its own tempo, T1-T4 trigger-sample assignments, and click/main/trigger volume levels. At any time, exactly one part is active; the device's display and any Edit mode changes always reflect the active part, never a flat per-song value. The active part index SHALL change only remotely, via a `SetPartIndex` command received over the KOSMO connector's kosmo-world link (see `rear-panel-io`) — there is no local front-panel control for browsing a song's parts.

#### Scenario: Default active part on song entry
- **WHEN** a song is selected, whether by entering a setlist or by scrolling to a different song in the song view
- **THEN** the active part resets to Part 0 until a `SetPartIndex` command says otherwise

#### Scenario: No local part-browsing control
- **WHEN** the device is in Play mode or Edit mode
- **THEN** no front-panel control changes which of the current song's 16 parts is active — that only happens via a remote `SetPartIndex` command
