## Why

`front-panel-controls` modeled each trigger with two separate encoders — a "trigger selector" push-encoder (browse/assign samples, press also doubled as fire-when-closed) and a separate plain volume encoder. The actual intended hardware is simpler: one LED, one dedicated momentary fire button, and **one** push-encoder whose meaning depends on context (volume in Play mode/Edit Page 2, sample-browse-and-select in Edit Page 1). This also resolves a risk already flagged in `openspec/changes/archive/2026-11-27-define-drummer-station-v1/design.md` — the old encoder press was overloaded (assign-when-open, fire-when-closed); with a dedicated fire button, the encoder's press means exactly one thing (assign, only meaningful in the picker) and firing is always the separate button's job.

## What Changes

- Each trigger (T1-T4) has: a yellow activity LED, a momentary fire button, and one push-encoder.
- The fire button always plays that trigger's sample for audition — the *currently assigned* sample normally, or the *currently highlighted* (not-yet-assigned) candidate while the sample picker is open, letting you preview before committing.
- The encoder's meaning depends on mode/page: Play mode or Edit mode Page 2 → turning adjusts volume (`T<n> VOL`); Edit mode Page 1 → turning browses the sample picker, pressing assigns the highlighted sample.
- There is no longer a separate plain "trigger volume encoder" distinct from the sample-browsing encoder — it's the same physical control.

## Capabilities

### New Capabilities
_None._

### Modified Capabilities
- `front-panel-controls`: replaces the two-encoders-per-trigger model with one LED + one fire button + one mode-dependent encoder.
- `edit-mode-ui`: Trigger Sample Picker gains the preview-while-browsing scenario and clarifies that assigning is specifically the encoder's press, not the fire button's.

## Impact

- **Hardware/BOM**: fewer parts than previously estimated — 3 physical controls per trigger instead of 4. `hardware/BOM.md` needs its per-trigger counts and shift-register tally recomputed.
- **Firmware**: simpler state tracking — the fire button's behavior only needs to know "is this trigger's picker open or not" (to decide assigned-sample vs. highlighted-candidate), and the encoder's press only ever means "assign," removing the old overloaded-press disambiguation.
