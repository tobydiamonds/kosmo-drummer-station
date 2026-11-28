## 1. Review

- [ ] 1.1 Confirm the "pulses only while started" default in `design.md` is correct

## 2. Documentation

- [x] 2.1 Update `hardware/README.md`'s KOSMO entry: note the reserved clock pair alongside the CAN pair, and add the pin-assignment TODO
- [x] 2.2 Update `firmware/README.md`'s KOSMO link bullet: Master generates the 24 PPQN pulse from live tempo, Slave uses it as its real-time timing source instead of CAN timestamps

## 3. Close Out

- [ ] 3.1 Once approved, run `openspec archive add-kosmo-realtime-clock-pulse` to update the `rear-panel-io` baseline spec
