# IBI-Bench

COMP 3000 project: Benchmarking pairing-free identity-based identification (IBI) schemes
on constrained devices.

## Vision

For IoT security engineers, researchers and students who need
certificate-free authentication on low-power devices, IBI-Bench is an
open-source benchmark and reference implementation suite that shows,
on real hardware, how practical pairing-free IBI is for IoT
authentication.

## Aim

Establish, by measurement on real constrained devices, how practical
pairing-free IBI schemes are for IoT authentication.

## Schemes

- Tight-Schnorr IBI (Chia, Chin and Yip, 2021)
- OrBit (Chia, Chin and Yip, 2021)
- Twin-Schnorr (Chin et al., 2015)

Baselines: Schnorr-IBI and Ed25519.

## Platforms (planned)

- ARM Cortex-M board (STM32 or nRF52)
- ESP32
- Raspberry Pi (gateway reference)

## Metrics

Execution time, peak RAM, flash footprint, energy, message size,
and timing leakage.

## Plan

About 20 weeks: literature and scheme study, toolchain and baseline,
scheme implementations, benchmarks, timing-leakage tests, write-up.

## Status

- [x] Topic and schemes confirmed
- [x] Proposal drafted
- [ ] Original papers read in full
- [ ] Lab and equipment access confirmed
- [ ] Toolchain and baseline
- [ ] Scheme implementations
- [ ] Benchmarks
- [ ] Timing-leakage tests
- [ ] Write-up

## Repository structure

Documents and notes are in this repository. Code will be added as
implementation begins.

## Licence

To be decided once the code and its dependencies are chosen.

## Author

Aarju Shrestha
