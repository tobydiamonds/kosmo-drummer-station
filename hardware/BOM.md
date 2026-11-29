*KOSMO DRUMMER STATION - Bill of Materials

First pass, derived from `hardware/README.md` and the baselined specs (`openspec/specs/front-panel-controls`, `rear-panel-io`, `on-device-storage`). Quantities marked **Estimated** are computed from the current control/connector counts in those specs — recount if the control list changes. Items marked **TBD** have no decided part yet; don't order those.

## Compute

| Part | Qty | Status | Notes |
|---|---|---|---|
| Raspberry Pi 4B | 1 | Confirmed | RAM variant not yet picked |
| Arduino Nano (ATmega328P) | 1 | Confirmed | Panel-scanning MCU; genuine or clone not yet decided |
| microSD card | 1 | TBD | Capacity not yet decided (settings, samples, songs, setlists) |
| Focusrite Scarlett 2i2 | 1 | Confirmed | Generation (2nd/3rd/4th) not yet decided |

## Logic (panel scanning)

| Part | Qty | Status | Notes |
|---|---|---|---|
| 74HC165 (8-bit parallel-in, serial-out shift register) | 4 | Estimated | 29 digital input lines needed (see tally below) ÷ 8/chip, rounded up → 3 spare lines |
| 74HC595 (8-bit serial-in, parallel-out shift register) | 1 | Estimated | 8 LED output lines needed (see tally below) ÷ 8/chip → exactly fills 1 chip, 0 spare |

**Input line tally (29 total):**
- Push-rotary-encoders (quadrature + push button, 3 lines each) × 5: primary selector, 4× trigger encoder (mode-dependent: volume in Play mode/Edit Page 2, sample-browse+select in Edit Page 1) = 15 lines
- Plain rotary encoders (quadrature only, 2 lines each) × 3: TEMPO, MAIN, CLICK volume = 6 lines
- Momentary buttons (1 line each) × 8: BACK, TAP, START/STOP, CLICK fire, 4× trigger fire = 8 lines

**LED output line tally (8 total):**
- Mode LED (RGB, 3 lines) × 1 = 3 lines
- CLICK BPM LED (green, 1 line) × 1 = 1 line
- Trigger activity LED (yellow, 1 line) × 4 = 4 lines

## Front panel controls

| Part | Qty | Status | Notes |
|---|---|---|---|
| Rotary push-encoder (quadrature + momentary push) | 5 | Confirmed | Primary selector, 4× trigger encoder (one encoder per trigger, mode-dependent: volume in Play mode/Edit Page 2, sample-browse+select in Edit Page 1 — not a separate selector + volume encoder) |
| Rotary encoder (quadrature, no push) | 3 | Confirmed | TEMPO, MAIN, CLICK volume |
| Momentary push button | 8 | Confirmed | BACK, TAP, START/STOP, CLICK fire, 4× trigger fire (always auditions: assigned sample normally, highlighted candidate while that trigger's picker is open) |
| RGB LED | 1 | Confirmed | Mode LED — only red/green used today (Play/Edit), blue + mixed colors reserved for future status indication |
| LED, green | 1 | Confirmed | CLICK BPM-indicator LED |
| LED, yellow | 4 | Confirmed | Trigger activity LEDs (T1-T4) |
| 3.5mm headphone jack | 1 | Estimated | Assumed TRS stereo (standard for headphone jacks); CLICK monitoring |
| Display (character or graphic LCD/OLED) | 1 | TBD | Technology/size not yet chosen — needs to fit the 4-line mockup layout (e.g. "SONG 3/10: PERE UBU", "TEMPO: 133 BPM", 2 lines of T1-T4 data) |

## Rear panel connectors

| Part | Qty | Status | Notes |
|---|---|---|---|
| 1/4" (6.35mm) mono TS jack | 6 | Confirmed | TRIGGERS IN ×4, MAIN OUT, CLICK OUT |
| RJ45 jack | 2 | Confirmed | ETHERNET (maintenance), KOSMO (CAN + clock pairs) |
| SPDT slide switch | 1 | Confirmed | Master/Slave MODE switch |
| Power connector | 1 | TBD | Connector type not yet decided — depends on whether this draws from a shared Kosmo case power bus or has its own dedicated supply |

## Internal / protection circuitry

| Part | Qty | Status | Notes |
|---|---|---|---|
| 470kΩ resistor (piezo loading floor, R1) | 4 | Confirmed | 1 per trigger; fixed floor in series with P1, stops the trim pot from reaching a dead short |
| 1MΩ trim potentiometer (piezo loading trim, P1) | 4 | Confirmed | 1 per trigger; internal PCB-mount trimmer, not a front-panel control. Tuned per channel — this device mixes Roland pads with homemade piezos, which ring differently, so sensitivity isn't a one-size-fits-all value — see `hardware/piezo-protection-circuit.html` |
| 1kΩ resistor (series current-limit, R2) | 4 | Confirmed | 1 per trigger; limits clamp-diode current, keeps ADC source impedance low |
| 100nF ceramic capacitor (filter, C1) | 4 | Confirmed | 1 per trigger; filters high-frequency ringing/noise |
| 1N4148 diode (clamp, D1/D2) | 8 | Confirmed | 2 per trigger (to +5V and to GND); BAT54S dual-Schottky is a tighter-clamping alternative if preferred |
| Internal USB cable (Nano ↔ Pi) | 1 | Confirmed | Runtime serial link |
| Internal USB cable (Scarlett 2i2 ↔ Pi) | 1 | Confirmed | Audio output |
| Power supply | 1 | TBD | Depends on Power connector decision above |
| Enclosure / panel | 1 | TBD | Kosmo-format panel, dimensions not yet decided |

## Open items before this BOM can be finalized

- [ ] Display technology/part (front panel) — nothing chosen yet.
- [ ] Power connector + supply (rear panel) — dedicated jack vs. shared Kosmo case bus not decided.
- [ ] microSD card capacity.
- [ ] Scarlett 2i2 generation.
- [ ] Sanity-check the 29-input / 8-output tally against the final control list before ordering shift-register chip quantities.
- [ ] Mode LED → RGB now uses all 8 outputs of the single 74HC595 (0 spare) — a second chip is needed if any further LED/output is added later.
