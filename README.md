# hopcap — hard-timed FHM hop, settled capture, hop frequency in VRT49 Context

**Status: validated on two boards. ADRV9009-ZU11EG on `tron` (2026-10-26, SFP+ default since 2026-11-05): Tick-timed Talise FHM hop, hardware-gated VRT49 capture over 10G, sample-exact VRT timestamps. ADRV9361-Z7035 on `lablp` (2026-11-26, timestamps 2026-11-30): Tick-timed AD9361 FastLock RX+TX hops, gated capture over 1G, sample-exact gated timestamps. Hardware runs are by workflow (`hw-test.yml` by dispatch, `hw-test-adrv9361.yml` also weekly). Talise settle time is still a configured knob, not a measurement; the ADRV9361-Z7035 gapless post-PPS short step is open ([#20](https://github.com/tfcollins/hopcap/issues/20)). See `STATUS.md`, `CHANGELOG.md` and `docs/how-to/reproduce-hardware-results.md`.**

Composite example for the ADRV9009-ZU11EG (ADRV2CRR-FMC carrier) and, as the `adrv9361` profile,
the ADRV9361-Z7035 (ADRV1CRR-FMC, 1G SFP, hops RX and TX together through AD9361 FastLock pin
select; `docs/how-to/adrv9361-lablp.md`). The numbered flow below is the ZU11EG one. It assembles
[Tick](https://github.com/tfcollins/tick) and [vrt49](https://github.com/tfcollins/vrt49)
into one bitstream plus a host runner so that:

1. Tick fires the Talise A frequency-hopping-mode (FHM) GPIO on a deterministic
   schedule (the validated `gpio_out[0] -> TAL_GPIO_0` path).
2. A new FPGA block, `vrt49_fhm_hop_ctrl`, sees the same edge, closes sample
   admission, waits a configurable settle time, emits a VITA 49.2 Context packet
   carrying the hop RF frequency and a hop epoch, opens admission for a
   configurable capture length, then closes again.
3. IF Data and Context leave over the vrt49 10G UDP path on the SFP+ cage (default) or QSFP
   lane 0, chosen at build time with `--port` (`docs/how-to/build.md`).
4. The host spools the stream, tags each capture with its Context, and writes
   SigMF plus an evidence bundle.

Settle time and capture length are single values for the whole plan.

## Layout

| Path | What |
|---|---|
| `third_party/tick`, `third_party/vrt49` | pinned submodules (`pins.json` is the contract) |
| `hdl/vrt49_fhm_hop_ctrl/` | hop controller RTL + ADI IP packaging |
| `hdl/tick_pps_select/` | Tick `pps_in` selector: qualified external 1PPS, Corundum PTP PPS fallback |
| `hdl/tick_pps_gen/`, `hdl/tap_accept/`, `hdl/system_bd_adrv9361_hop.tcl` | ADRV9361-Z7035 profile: internal 1PPS, time base fed by the beats the tap accepted, block-design fragment |
| `hdl/hopctrl_regmap.json` | single source of truth for the controller register map |
| `hdl/system_bd_fabric_hop.tcl` | block-design fragment wiring Tick -> controller -> framer, and the PPS selector |
| `hdl/sim/cocotb/` | Verilator + cocotb testbenches |
| `scripts/` | workspace assembly, bitstream and boot-artifact builds, evidence verifier |
| `src/hopcap/` | host runner (`hopcap plan|run|decode|evidence|verify`) |
| `tests/unit`, `tests/hardware` | offline tests; labgrid-driven tests on places `tron` and `lablp` |

## Quick start (offline)

```sh
git submodule update --init
pip install -e third_party/tick -e ".[test]"
pytest -q                                                   # 451 unit tests, 2 skipped
hopcap plan --plan examples/plans/band-2400-2500-4slot.json --dry-run
make -C hdl/sim/cocotb TOP=vrt49_fhm_hop_ctrl               # needs hdl/sim/.venv with cocotb 1.9
```

Start with `docs/example.md` (dataflow and sequence diagrams, state machine, and plots from the first
tron run). Build and lab flow: `docs/how-to/build.md`, `docs/how-to/tron-nemo-runbook.md`; ADRV9361-Z7035: `docs/how-to/adrv9361-lablp.md`. Design document:
`docs/superpowers/specs/2026-10-23-hopcap-design.md`. `CLAUDE.md` has the command matrix and invariants.
