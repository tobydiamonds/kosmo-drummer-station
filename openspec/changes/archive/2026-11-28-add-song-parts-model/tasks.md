## 1. Review

- [x] 1.1 Confirm the Part-0-on-song-entry default in `design.md` is correct, or specify the actual rule if different

## 2. Documentation

- [x] 2.1 Update `firmware/README.md`'s mode-state-machine bullet to mention the Part dimension (active part tracked per song, changed only via remote `SetPartIndex`)
- [x] 2.2 Update `hardware/README.md`'s Storage section to note songs hold 16 parts each

## 3. Close Out

- [x] 3.1 Once approved, run `openspec archive add-song-parts-model` to update the `play-mode-ui`, `edit-mode-ui`, and `rear-panel-io` baseline specs
