# Reproduce the hardware results

This page lists what hopcap has validated, on which board, with what you need to repeat it, the
command that does it, and where the evidence is. The platform status comes from `support.json`,
which CI checks with `datax-support check`.

## What is validated

| Platform | Place | Feature | Status | Workflow | Report |
|---|---|---|---|---|---|
| ADRV9009-ZU11EG | `tron` | `fhm-hop`, `stream-gate`, `vrt-udp-10g` | validated, tier 2 | `hw-test.yml` | [2026-10-23](../reports/2026-10-23-tron-first-run.md) |
| ADRV9009-ZU11EG | `tron` | `timestamps` | validated, tier 2 | `hw-test.yml` | [2026-10-25](../reports/2026-10-25-tron-vrt-timestamps.md) |
| ADRV9009-ZU11EG | `tron` | `timed-capture` | planned: settle time is a configured knob, not a measurement | none | none |
| ADRV9361-Z7035 | `lablp` | `fastlock-hop`, `stream-gate`, `vrt-udp-1g` | validated, tier 2 | `hw-test-adrv9361.yml` | [2026-11-26](../reports/2026-11-26-lablp-hop-timing.md) |
| ADRV9361-Z7035 | `lablp` | `timestamps` | validated, tier 2 | `hw-test-adrv9361.yml` | [2026-11-30](../reports/2026-11-30-lablp-vrt-timestamps.md) |

Exceptions to know before you rely on a row:

- **Gapless post-PPS short step (ADRV9361-Z7035).** In a gapless run, the packet after a PPS edge
  is stamped short of its sample count. Gated windows never cross a PPS edge, so the gated
  timestamp assertion is not affected. The gapless check is report-only until
  [#20](https://github.com/tfcollins/hopcap/issues/20) is fixed.
- **`timed-dma` profile (ZU11EG).** Built with `assemble_workspace.py --profile timed-dma` and
  booted on `tron` (2026-11-24): the libdatax P3b hardware suite passed 33/33 on the image built
  from `daebc81` (PR #15; libdatax pins it in `tests/hardware/images.json`). Its validation belongs
  to libdatax's `hw-test.yml` (`-f place=tron -f image=timed-dma`), so hopcap's `support.json` has
  no row for it.
- **ZU11EG hardware runs are by dispatch only.** The nightly `hw-test.yml` schedule runs the
  read-only preflight job; its `hardware` job is skipped unless the workflow is dispatched (for
  example [run 46387935335](https://github.com/tfcollins/hopcap/actions/runs/46387935335)). The
  most recent dispatched hardware runs are listed under Evidence.
- **QSFP lane 0 on `tron`** needs the DAC moved back into the QSFP cage first (see the
  [runbook](tron-nemo-runbook.md)). The SFP+ cage is the default.
- Talise settle time is a plan value, not a measured one. The analysis is `hopcap settle`
  ([how-to](measure-settle.md)); no hardware measurement is recorded.

## Prerequisites

Both hardware workflows run on the self-hosted runner labelled `hw-nemo` and need the
`SUBMODULES_TOKEN` secret (Tick and vrt49 are cloned as submodules).

| | ADRV9009-ZU11EG (`hw-test.yml`) | ADRV9361-Z7035 (`hw-test-adrv9361.yml`) |
|---|---|---|
| Board | ADRV9009-ZU11EG on ADRV2CRR-FMC, labgrid place `tron` | ADRV9361-Z7035 on ADRV1CRR-FMC, labgrid place `lablp` |
| Link | SFP+ (default) or QSFP lane 0 to the nemo NIC, 10G | 1G SFP to the nemo NIC `enp7s0` |
| Bitstream | you supply a built `system_top.xsa` (JTAG boot) or `BOOT.BIN` (SD boot) | built by the workflow (Vivado 2025.1 on the runner) |
| Linux | you supply a kernel `Image` and `system.dtb` | stock Kuiper 2023_R2_P1 SD card, never written; the workflow cross-builds the Tick and vrt49 modules against ADI Linux `2023_r2_p1` (`2e8908932dfd`) with Docker |
| Boot | JTAG or SD, chosen by the place's `boot-mode` tag (`auto`) | bitstream loaded at runtime through the FPGA manager, three cold boots |
| PL reprogram at runtime | never (kills JESD) | yes, safe: the AD9361 has no JESD link |

Build the ZU11EG inputs with [Build the bitstream and boot set](build.md). Serve the XSA, `Image`
and `system.dtb` over HTTP and note each file's SHA-256 (`SHA256SUMS` in the evidence directory
lists them).

## Run it

### ADRV9009-ZU11EG, `hw-test.yml`

Inputs, exactly as the workflow declares them:

| Input | Required | Default | Meaning |
|---|---|---|---|
| `boot` | no | `auto` | `auto` (the place's `boot-mode` tag, jtag if unset), `jtag` or `sd` |
| `port` | no | `sfp` | `sfp` or `qsfp` |
| `xsa_url`, `xsa_sha256` | with jtag boot | none | `system_top.xsa` URL and SHA-256 |
| `boot_bin_url`, `boot_bin_sha256` | with sd boot | none | `BOOT.BIN` URL and SHA-256 |
| `kernel_url`, `kernel_sha256` | yes | none | kernel `Image` URL and SHA-256 |
| `dtb_url`, `dtb_sha256` | yes | none | `system.dtb` URL and SHA-256 |
| `plan` | no | `examples/plans/band-2400-2500-4slot-slow.json` | plan JSON path |

```sh
gh workflow run hw-test.yml -R tfcollins/hopcap --ref main \
  -f boot=jtag -f port=sfp \
  -f xsa_url=<url>/system_top.xsa -f xsa_sha256=<sha256> \
  -f kernel_url=<url>/Image -f kernel_sha256=<sha256> \
  -f dtb_url=<url>/system.dtb -f dtb_sha256=<sha256>
```

Keep the default `-slow` plan: the 50 ms plan is below the staging floor on `tron`'s serial
control path. A jtag boot without `xsa_url` and `xsa_sha256` fails in the staging step.

By hand from nemo, see [tron / nemo runbook](tron-nemo-runbook.md) (`scripts/run-tron-hopcap.sh`).

### ADRV9361-Z7035, `hw-test-adrv9361.yml`

| Input | Default | Meaning |
|---|---|---|
| `boots` | `3` | independent lablp boots |
| `plan` | `examples/plans/adrv9361-loopback-8slot.json` | FastLock plan |

```sh
gh workflow run hw-test-adrv9361.yml -R tfcollins/hopcap --ref main -f boots=3
```

The workflow builds everything itself, so it takes about an hour (the timeout is 300 minutes). It
also runs weekly (Mondays 11:00 UTC) and on a pull request from a branch of this repository
carrying the `hw-test` label. The step by step version is in
[Run on the ADRV9361-Z7035](adrv9361-lablp.md).

### Bitstream only, `hdl-build.yml`

```sh
gh workflow run hdl-build.yml -R tfcollins/hopcap --ref main -f port=sfp [-f release=true]
```

It runs on a runner labelled `vivado` and builds the default profile only. The `timed-dma` and
`adrv9361` profiles are assembled with `scripts/assemble_workspace.py --profile ...`
([build how-to](build.md)); `hw-test-adrv9361.yml` does that for `adrv9361`.

### Offline checks (no board)

```sh
git submodule update --init
pip install -e third_party/tick -e ".[test]"
pytest -q                                  # tests/unit
pytest tests/hardware -q --collect-only    # the hardware suite must collect without a board
hopcap plan --plan examples/plans/adrv9361-loopback-8slot.json --dry-run
make -C hdl/sim/cocotb TOP=vrt49_fhm_hop_ctrl   # needs hdl/sim/.venv with cocotb 1.9.x
```

## Evidence

ADRV9361-Z7035 (`hw-test-adrv9361.yml`, all jobs `success`):

- [Run 45842846376](https://github.com/tfcollins/hopcap/actions/runs/45842846376): the PR run that
  gated #16 (hopcap `4ff0be8`); the hop timing report is built on it.
- [Run 46372757213](https://github.com/tfcollins/hopcap/actions/runs/46372757213): the PR run of
  #19 (hopcap `9bdbba5`); the timestamps report is built on it.
- [Run 46405892854](https://github.com/tfcollins/hopcap/actions/runs/46405892854): the scheduled
  run on `main` at `d724b57` (2026-11-30), after #19 merged.

ADRV9009-ZU11EG (`hw-test.yml`, dispatched, `success`):

- [Run 42171590634](https://github.com/tfcollins/hopcap/actions/runs/42171590634), `main`
  (2026-11-06): the run after Tick's PPS fallback (#9).
- [Run 42072932538](https://github.com/tfcollins/hopcap/actions/runs/42072932538) (2026-11-05):
  first 4/4 on the SFP+ cage.

Dated reports with their numbers are under [Reports](../reports/index.md).
