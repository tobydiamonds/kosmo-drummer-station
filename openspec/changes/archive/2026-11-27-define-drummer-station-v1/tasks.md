## 1. Review

- [ ] 1.1 Review `proposal.md`, `design.md`, and the 4 capability specs against the sticky-note board and panel mockups for anything missed or misread
- [ ] 1.2 Resolve the open questions in `design.md` (MODE press during Edit mode, trigger activity LED meaning, what persists across power-cycle, KOSMO Master/Slave wire protocol) with whoever owns firmware/hardware next

## 2. Documentation Handoff

- [x] 2.1 Update `firmware/README.md` to point to `front-panel-controls`, `play-mode-ui`, `edit-mode-ui`, `rear-panel-io`, and `on-device-storage` as the behavioral source of truth for the mode state machine, display rendering, I/O handling, and SD-card persistence
- [x] 2.2 Update `hardware/README.md` to point to `front-panel-controls` and `rear-panel-io`, and flag the front-panel headphone jack (CLICK monitoring) as a new BOM/layout item not yet in the mockup's parts list

## 3. Close Out

- [x] 3.1 Once the specs are approved, run `openspec archive define-drummer-station-v1` to move the 4 capability specs into `openspec/specs/` as the project baseline
