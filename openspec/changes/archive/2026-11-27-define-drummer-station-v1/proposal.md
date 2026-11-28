## Why

The KOSMO Drummer Station has no written specification yet — only sticky-note UX notes and front/rear panel mockups. The device needs a baseline spec covering its physical controls, Play mode, Edit mode, and rear-panel I/O so firmware and hardware work can proceed from a shared, unambiguous definition instead of the mockups alone.

## What Changes

- Define the physical front-panel control surface: selector, MODE/BACK, TEMPO/TAP, START/STOP, MAIN volume, CLICK (LED + select + volume + front headphone jack), and 4x TRIGGERS (LED + selector + volume).
- Define Play mode: setlist browsing, song browsing within a setlist, live (non-persistent) navigation, solid-green mode LED.
- Define Edit mode: 2 pages (song/tempo/trigger-sample assignment; click/main/trigger volume levels), page switching, trigger-sample picker sub-view, long-press save / back-to-discard, solid-red mode LED.
- Define rear-panel I/O: 4x trigger inputs, USB (firmware update only), power, Master/Slave mode switch with KOSMO link, mono MAIN OUT mix, mono CLICK OUT mix.
- Tempo (TEMPO knob + TAP button) is live-adjustable in both Play and Edit mode, not gated to Edit mode.
- Play/Edit mode switching is done entirely via the primary selector's long-press — there is no separate MODE button, only a Mode LED.
- Each trigger's selector, and the CLICK section, double as manual "fire" buttons to audition a sample/click sound directly from the front panel, outside of the sample-picker flow.
- Rear-panel trigger inputs are velocity-sensitive: hit intensity scales playback volume up to the trigger's front-panel VOL setting as a ceiling; a manual front-panel fire always plays at that ceiling, since a button press has no intensity signal.
- The device runs on a Raspberry Pi; settings, samples, songs, and setlists persist on its SD card.
- Out of scope for this device: song catalog and set list authoring happen on an external, internally-hosted web management app. The device only consumes catalog/setlist data; it does not create or rename songs/setlists itself.

## Capabilities

### New Capabilities
- `front-panel-controls`: Inventory and behavior of every physical front-panel control (knobs, buttons, LEDs, jacks) and what each one does, independent of which mode is active.
- `play-mode-ui`: Play mode behavior — setlist selection, song selection within a setlist, what the display shows, and which changes are live-but-unsaved.
- `edit-mode-ui`: Edit mode behavior — the 2 pages, page switching, trigger-sample picker, tempo editing, volume editing, and the save/discard model (long-press to save, back to discard).
- `rear-panel-io`: Rear-panel connectors and their signal/behavior semantics (trigger inputs, USB, power, Master/Slave + KOSMO link, MAIN OUT, CLICK OUT).
- `on-device-storage`: The device runs on a Raspberry Pi and persists settings, samples, songs, and setlists on its SD card across power cycles.

### Modified Capabilities
_None — this is the initial spec for the device; no existing specs to modify._

## Impact

- **Firmware**: implements mode state machine (Play/Edit), display rendering for both mockup layouts, encoder/button handling for all front-panel controls, Master/Slave link protocol over the KOSMO connector, and audio mixing for MAIN OUT / CLICK OUT.
- **Hardware**: front panel silkscreen/control layout and rear panel connector layout as mocked up; front panel gains a headphone jack in the CLICK group (click-out monitoring), separate from the rear CLICK OUT. Raspberry Pi 4B handles audio processing, the onboard web server, and the WiFi access point; an Arduino Nano with 74HC165 (input)/74HC595 (output) shift-register chains scans the front-panel control surface and relays events to the Pi, which renders the display.
- **External dependency**: an internally-hosted web server/management application owns song catalog and set list CRUD; the device's `kosmo song manager` link (Master mode) or incoming commands (Slave mode) are the integration point, not specified further here.
- No existing specs are changed since this is the project's first OpenSpec change.
