*KOSMO DRUMMER STATION - FIRMWARE DOCUMENTATION

For the behavioral spec this firmware must implement, see:
- `openspec/specs/play-mode-ui/spec.md`
- `openspec/specs/edit-mode-ui/spec.md`
- `openspec/specs/front-panel-controls/spec.md`
- `openspec/specs/rear-panel-io/spec.md`
- `openspec/specs/on-device-storage/spec.md`

Full rationale for these decisions (alternatives considered, trade-offs) is in `openspec/changes/archive/2026-11-27-define-drummer-station-v1/design.md`. Hardware context is in `hardware/README.md`.

There are two firmware targets, split along the hardware boundary described in `hardware/README.md`.

## Nano firmware (control-surface scanner)

Pure I/O scanner — no mode logic, no display rendering, no audio. Relays structured events to the Pi over serial/USB and accepts LED/output commands back.

- Reads the 74HC165 chain: decodes the primary selector, TEMPO, MAIN, CLICK, and 4x trigger encoders (quadrature, mode-dependent meaning — see `front-panel-controls`), plus TAP/START-STOP/BACK/CLICK-fire/4x trigger-fire button states (short-press vs. long-press on the primary selector; trigger/CLICK fire buttons are plain momentary, no long-press distinction).
- Reads the 4 trigger inputs on its native analog pins: peak-capture + dead-time velocity sensing (see TODO below — not yet designed).
- Drives the 74HC595 chain for LED outputs: yellow trigger LEDs, green BPM LED, Mode LED — all driven by commands received from the Pi (the Nano has no tempo/mode state of its own), **except the Mode LED's 150ms boot-blink**, which the Nano drives locally until it has heard from the Pi at all (it can't wait for a Pi command to know the Pi isn't ready yet) — matches the pre-handshake blink rate in `kosmo.uno.5-channel-sampler`.
- Sends events upstream: encoder deltas, button edges (with press duration), trigger-hit velocity.

## Raspberry Pi firmware/software

Owns all state and rendering.

- **Mode state machine**: Play mode (setlist/song browsing) and Edit mode (2 pages, save/discard) per `play-mode-ui` and `edit-mode-ui`. Each song has 16 parts (own tempo/T1-T4 samples/volumes each); the display and Edit mode always reflect the one *active* part, which the Pi tracks per song. The active part changes only via a remote `SetPartIndex` command over the KOSMO link (see below) — there is no local front-panel control for it, and entering/switching songs resets it to Part 0.
- **Display rendering**: owns and draws both mockup layouts directly; the Nano never touches the display.
- **Audio engine**: sample playback/mixing, trigger-velocity-to-volume scaling capped at each trigger's `T<n> VOL` ceiling, MAIN OUT and CLICK OUT mixing per `rear-panel-io`. Output renders to the embedded Scarlett 2i2's 2 channels, which are fixed-wired to separate jacks (see `hardware/README.md`) — **the engine must hard-pan the trigger sample mix fully left and the click mix fully right**. This isn't a stylistic mixing choice; getting it wrong bleeds click into MAIN OUT or trigger samples into CLICK OUT.
- **Clock/tempo**: START/STOP, TAP tempo, TEMPO knob input (relayed from the Nano) — tracks current BPM and drives the BPM-synced CLICK LED by commanding the Nano.
- **Storage**: reads/writes settings, samples, songs, and setlists on the SD card per `on-device-storage`.
- **Web server + WiFi AP**: hosts the song-catalog/setlist management app; mobile devices connect to the Pi's own access point to reach it.
- **KOSMO link**: Master/Slave song-manager command exchange over the KOSMO connector. Command set matches the existing intra-system I2C kosmo protocol (`tobydiamonds/kosmo.teensy41.song-manager`'s `Instruction` enum: `None`/`SetPartIndex`/`SetParts`/`Start`/`Stop`/`InitPart`/`InitParts`/`SetAutomation`/`Reset`), framed for CAN-bus/serial instead of I2C. `Start`/`Stop` drive this device's own playback clock, same as a local START/STOP press. `SetPartIndex` selects which of the current song's 16 parts is active (see Mode state machine above). CAN frame-level chunking and how `SetParts` maps onto our Part fields are still open, see TODO.
- **KOSMO real-time clock pulse**: separate from the CAN command pair, one reserved twisted pair in the KOSMO cable carries a dedicated 24 PPQN clock signal. In Master mode, the Pi generates this pulse train from its live tempo (the active part's current BPM), running only while the playback clock is started. In Slave mode, the Pi uses this pulse signal — not CAN command timestamps — as its real-time playback timing source. Exists because stage distances between separate Kosmo systems make CAN-packet-derived timing too loose for tight sync.
- **Maintenance access**: SSH over the rear-panel Ethernet jack. Updating the Pi's own software is `git pull` + service restart on the Pi itself; flashing new Nano firmware is `avrdude`/`arduino-cli upload` run on the Pi, over the Nano's existing internal USB link — no separate Nano-flashing path or protocol needed. See `hardware/README.md`.

## Outstanding firmware TODOs

- [ ] Nano↔Pi serial protocol: exact message format for events (encoder delta, button edge, trigger velocity) and commands (LED state, Mode LED, BPM-synced CLICK LED pulse timing). Nothing decided yet beyond "serial/USB."
- [ ] Velocity-sensing firmware (threshold + peak-capture-window + dead-time) on the Nano's 10-bit muxed ADC — needs to be designed and tuned, not yet proven for this build.
- [ ] KOSMO CAN-bus frame-level chunking, Song-to-Part mapping, and on-SD-card song-catalog/setlist file format (command set itself is now defined, see KOSMO link above).
- [ ] Piezo trigger input conditioning/protection circuit — hardware prerequisite for the Nano's velocity-sensing firmware (see `hardware/README.md`).
