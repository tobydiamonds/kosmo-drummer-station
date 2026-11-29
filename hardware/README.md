*KOSMO DRUMMER STATION - Hardware documentation

For the behavioral spec this hardware must support, see:
- `openspec/specs/front-panel-controls/spec.md`
- `openspec/specs/rear-panel-io/spec.md`
- `openspec/specs/on-device-storage/spec.md`

Full rationale for the decisions below (alternatives considered, trade-offs) is in `openspec/changes/archive/2026-11-27-define-drummer-station-v1/design.md`. Parts list: `hardware/BOM.md`.

## Compute

- **Raspberry Pi 4B**: audio processing (sample playback/mixing), the onboard web server, the WiFi access point (mobile devices connect to it to reach the web app), and renders the front-panel display directly.
- **Arduino Nano (ATmega328P)**: scans the entire front-panel control surface and relays events to the Pi over serial/USB. It does not drive the display. Chosen over a Teensy/STM32 for consistency with the MCU + shift-register pattern already used elsewhere in the Kosmo system.
  - Digital inputs (encoder channels, buttons): cascaded **74HC165** chain.
  - LED outputs (trigger LEDs, BPM LED, Mode LED): cascaded **74HC595** chain.
  - 4x trigger inputs: wired directly to 4 of the Nano's 8 native analog pins (no expansion needed).

## Audio Interface

- **Focusrite Scarlett 2i2** (USB audio interface), embedded inside the enclosure and connected to the Raspberry Pi over USB. Provides the actual DAC/analog output stage for both the trigger sample mix and the click samples — the Pi does the mixing/processing, the 2i2 does the analog conversion.
- **Output wiring** (fixed, not configurable):
  - 2i2 **left** output → rear-panel **MAIN OUT**.
  - 2i2 **right** output → both the rear-panel **CLICK OUT** and the front-panel **CLICK headphone jack**.
  - Since MAIN and CLICK share one stereo interface, the Pi's audio engine must hard-pan the trigger sample mix fully left and the click mix fully right when rendering to the 2i2 — see `firmware/README.md`. Getting this wrong would bleed click into MAIN OUT or vice versa.

## Rear panel

![Rear panel mockup](https://raw.githubusercontent.com/tobydiamonds/kosmo-drummer-station/main/rear%20panel%20mockup.png)

- **TRIGGERS IN** x4 — 1/4" (6.35mm) mono TS jacks, one per trigger. Piezo-based, velocity-sensitive (hit intensity scales playback volume up to the front-panel T<n> VOL ceiling). Mixes Roland pads (e.g. RT-30H) with homemade piezo triggers across channels — same sensor technology, but different pulse shape/amplitude, so sensitivity has to be tunable per channel, not just per device.
  - **Input conditioning/protection circuit** (identical topology per trigger, ×4; see `hardware/piezo-protection-circuit.html` for the full schematic). Nodes: **P+** (piezo positive terminal), **GND** (piezo negative terminal/ground), **ADC** (signal into the Nano's analog pin, A0-A3).
    - **R1 (470kΩ, fixed)** in series with **P1 (1MΩ trim pot, wired as a 2-terminal variable resistor)**, together across P+ and GND — discharge/loading network. Sets the sensitivity-vs-decay trade-off (lower = faster decay/less sensitive, higher = more sensitive/more ringing risk). P1 is tuned per channel against the pad actually wired to it; R1 is a floor value so P1 can't be turned down to a dead short.
    - **R2 (1kΩ)** in series from P+ to ADC — limits current into the clamp diodes on a hard hit, and keeps source impedance well under the ATmega328P's ~10kΩ recommended max for accurate ADC sampling.
    - **C1 (100nF ceramic)** from ADC to GND — filters high-frequency ringing/noise without meaningfully slowing the peak (τ ≈ 0.1µs with R2, far faster than the sampling cadence).
    - **D1 (1N4148)**, anode at ADC, cathode at +5V — clamps positive spikes.
    - **D2 (1N4148)**, anode at GND, cathode at ADC — clamps negative excursions.
    - Caveat: 1N4148's ~0.6-0.7V forward drop clamps to ~5.7V, slightly above the ATmega328P's strict VCC+0.5V absolute-max rating — standard, widely-survived hobby practice since R2 limits clamp current and the event is microseconds long, but a Schottky pair (e.g. BAT54S, ~0.3-0.4V drop) clamps tighter and stays strictly within spec if preferred.
- **ETHERNET** — dedicated RJ45 jack wired to the Pi's onboard Ethernet (forced to 10/100, not Gigabit), separate from KOSMO. Maintenance access only: SSH in to update the Pi's own software, or to flash new Nano firmware locally on the Pi over the Nano's existing internal USB link. There is no rear USB port — the Pi 4B's USB ports are host-only, so a USB-based "plug in a laptop to flash the Pi" path was never implementable.
- **MODE switch** (Master/Slave slide switch) + **KOSMO connector** — Master sends kosmo song manager commands over the kosmo-world link; Slave receives them. RJ45-shaped, but carries a CAN-bus-style serial protocol, not IP Ethernet — intentionally kept separate from the ETHERNET jack above (sharing one RJ45 between the two was considered and rejected; see `openspec/changes/archive/2026-11-28-replace-usb-port-with-ethernet-maintenance/design.md`). The command set itself (`None`/`SetPartIndex`/`SetParts`/`Start`/`Stop`/`InitPart`/`InitParts`/`SetAutomation`/`Reset`) matches the existing intra-system I2C kosmo protocol from `tobydiamonds/kosmo.teensy41.song-manager` — same commands, different transport.
  - **Real-time clock pulse**: one of the KOSMO cable's twisted pairs, separate from the CAN pair, is reserved to carry a dedicated 24 PPQN clock signal — Master outputs it (reflecting live tempo, only while running), Slave uses it as its real-time timing source instead of deriving timing from CAN packets. Chosen over inferring timing from CAN alone because stage distances between separate Kosmo systems make packet-derived timing too loose, and this avoids running a second cable. Uses 2 of the cable's 4 pairs (CAN + clock); the other 2 are unused by this design.
  - **TODO — not yet designed**: CAN-bus frame-level chunking (CAN's 8-byte frames vs. I2C's 30-byte chunks), how this device's own Song model maps onto the protocol's generic "Part" concept, and the exact KOSMO connector pin assignment (which pins carry CAN vs. clock vs. unused).
- **MAIN OUT** — 1/4" mono jack, mixed mono signal of all 4 trigger outputs scaled by each trigger's effective (velocity-scaled) volume and the main volume.
- **CLICK OUT** — 1/4" mono jack, mono click signal scaled by click volume, independent of MAIN OUT.
- **Power**.

## Front panel

![Front panel mockup](https://raw.githubusercontent.com/tobydiamonds/kosmo-drummer-station/main/front%20panel%20mockup.png)

![Front panel mockup with component types labeled](https://raw.githubusercontent.com/tobydiamonds/kosmo-drummer-station/main/front%20panel%20mockup%20%28components%29.png)

- Primary **selector**: rotary push-encoder. Long-press toggles Play/Edit mode; short-press changes Edit mode page; also used to confirm/save.
- **BACK** button: discards pending Edit mode changes.
- **Mode LED**: RGB (not just bi-color) — status only (solid green = Play, solid red = Edit) today, with blue + mixed colors kept in reserve for future status indication. There is no separate MODE button. Uses 3 of the 74HC595's 8 outputs instead of 2, see `hardware/BOM.md`. Blinks at a 150ms interval until the Pi has finished loading and the Nano↔Pi link is established, instead of showing a solid mode color — matches the pre-handshake blink rate in `kosmo.uno.5-channel-sampler`.
- **TEMPO** encoder + **TAP** button: live in both Play and Edit mode.
- **START/STOP** button: toggles the playback clock.
- **MAIN** encoder: always-live main volume.
- **CLICK** section: green BPM-indicator LED (pulses at tempo, only while running), fire/audition button, volume encoder, and a **3.5mm headphone jack** for private click monitoring — fed from the same 2i2 right-channel output as the rear CLICK OUT (see Audio Interface), not a separate signal path.
- Per-trigger (T1-T4): yellow activity LED, a momentary fire button (always auditions — the assigned sample normally, or the currently-highlighted candidate while that trigger's sample picker is open, for previewing before committing), and one push-encoder whose meaning is mode-dependent: volume (`T<n> VOL`, the velocity ceiling) in Play mode or Edit mode Page 2; browses the sample picker and assigns the highlighted sample (press) in Edit mode Page 1. Not two separate encoders — one encoder, context-dependent.

## Storage

- Settings, onboard samples, songs, and setlists live on the Raspberry Pi's SD card, surviving power cycles. Unsaved Edit mode changes do not persist through a power loss.
- Each song holds 16 parts, each with its own tempo, T1-T4 trigger-sample assignments, and volumes — not one flat record per song. Only one part is active at a time; see `firmware/README.md` for how the active part is selected.

## Outstanding hardware TODOs

- [ ] KOSMO CAN-bus frame-level chunking and Song-to-Part mapping (command set itself is now defined, see Rear panel above).
- [ ] BOM started (`hardware/BOM.md`) with an estimated 74HC165/74HC595 chain length — recount once the control list is final, and resolve the BOM's own open items (display, power connector, microSD capacity, 2i2 generation).
- [ ] Velocity-sensing firmware (threshold + peak-capture-window + dead-time) on the Nano's 10-bit muxed ADC — needs to be designed and tuned, not yet proven for this build.
