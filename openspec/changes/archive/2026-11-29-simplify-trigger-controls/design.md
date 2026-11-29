## Context

`front-panel-controls` modeled each trigger with two encoders (a browse/assign push-encoder that also fired when closed, plus a separate plain volume encoder) — three controls plus the LED, four total. The actual hardware is simpler: LED + dedicated fire button + one mode-dependent encoder, three controls total. This also resolves a risk flagged in the original `define-drummer-station-v1` design.md: the old encoder press meant "assign" when the picker was open but "fire" when closed, requiring firmware to track per-trigger picker state precisely to avoid misinterpreting a press. With a dedicated fire button, the encoder's press means exactly one thing (assign), and firing is always the separate button's job, in every context including while actively browsing (preview-before-committing).

## Goals / Non-Goals

**Goals:**
- Correct `front-panel-controls`/`edit-mode-ui` to match the actual intended hardware.
- Recompute `hardware/BOM.md`'s per-trigger part counts and shift-register tally.

**Non-Goals:**
- Changing anything about CLICK's controls — it was never overloaded (no picker concept for click), so it's unaffected.
- Changing the primary selector's behavior — still a single push-encoder with context-dependent short/long press, unaffected by this trigger-specific correction.

## Decisions

- **One mode-dependent encoder per trigger, not two.** Confirmed by the user with an explicit walkthrough of Play/Edit-Page1/Edit-Page2 behavior — not an inference.
- **Fire button works identically whether the picker is open or not** (assigned sample when closed, highlighted candidate when open) — this was the explicit motivating use case ("listen to samples as I scroll through the list when selecting samples").

## Risks / Trade-offs

- [Risk] Previously flagged: encoder press overloaded between assign/fire → **Resolved** by this change, not just mitigated. The encoder's press now only ever means "assign" (and only does anything while the picker is open); firing is unconditionally the dedicated button's job.
