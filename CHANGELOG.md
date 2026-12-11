# Changelog

Notable changes to hopcap, newest first. Each entry names the pull request that made it.

## Unreleased

### Added

- Gapless VRT timestamps: `stamps.check(..., reanchor_max_beats=)` counts the one post-PPS
  re-anchor step per crossing (whole samples, at most the measured beats-per-PPS excess plus
  `REANCHOR_MARGIN_BEATS`) as `reanchors` / `reanchor_beats` instead of a step error. The
  gapless run sets the bound from `TB_PPS_PERIOD`; gated runs keep it off. This is #20's ruling
  (a): the short step is the nominal-rate carry running ahead of a fast sample clock
  (vrt49 #100). The hardware check stays report-only until the vrt49 pin carries #100's
  borrow-rounding fix.
- Documentation refresh: `docs/how-to/reproduce-hardware-results.md` (validated features per
  board, exceptions, prerequisites, `gh workflow run` commands with the workflows' exact inputs,
  CI evidence), current status in `README.md` and the docs home page, and `STATUS.md` brought up
  to 2026-11-30.
- ADRV9361-Z7035 VRT timestamps: `test_gated_vrt_timestamps_are_sample_exact` makes the ZU11EG
  reference's gated timestamp checks on this board, and `support.json` lists `timestamps` as
  validated on `hw-test-adrv9361.yml`. The gapless post-PPS short step is report-only (#20). (#19)
- ADRV9361-Z7035 hop timing report for the lablp CI runs, and `adrv9361-z7035` rows in
  `support.json`: `fastlock-hop`, `stream-gate` and `vrt-udp-1g` are validated at tier 2 by
  `hw-test-adrv9361.yml` (#17).
- `adrv9361` profile on the ADRV9361-Z7035: Tick-timed AD9361 FastLock RX+TX hops, HOP2 capture
  gating, a `tap_accept` time base, and a hardware workflow that loads the bitstream and overlay
  at runtime on lablp. Hops land 2.2–13.4 µs after their scheduled Tick timestamp, inside the
  1–15 µs window (#16).
- `timed-dma` profile: a Tick DMA gate on the ADRV9009-ZU11EG, with Tick on `core_clk_a` and
  its real period (#15).

### Changed

- labgrid-plugins pinned to `ea0962d`, the same pin as vrt49 and libdatax, for the Zynq-7000
  JTAG bootstrap fix (labgrid-plugins #212). With lablp's SD card booting on power-up, the old pin
  failed `ps7_init` at `0xF8007080` (MMU section translation fault) in the weekly lablp run.
- labgrid-plugins pinned to `53f6235` for the JTAG serial fix (#10).

## 2026-11-06 and earlier

- Tick PPS falls back to Corundum's PTP PPS when there is no external PPS (#9).
- Talise hop settle is measured from a fixed RF reference (#8).
- Physical port parameter, defaulting to tron's SFP+ cage (#7).
- Time-base arm: a latency-tolerant load check and a vrt49 pin with the seconds CDC fix (#5, #6).
- Preflight gates on the effective `rp_filter` (#4).
- `support.json` declares the validated tron features (#3).
- Initial release: a Tick-timed Talise FHM hop with hardware-gated VRT49 capture over QSFP on the
  ADRV9009-ZU11EG (#1, #2).
