# hopcap

**Hard-timed FHM hop, hardware-settled and gated capture, hop frequency in VITA 49.2
Context, with VRT49 over UDP, on the ADRV9009-ZU11EG (10G) and the ADRV9361-Z7035 (1G).**

```{admonition} Status
:class: note
Validated on hardware on two boards. The ADRV9009-ZU11EG on `tron` (Talise FHM hop, gated
capture, 10G SFP+ or QSFP, sample-exact VRT timestamps) and the ADRV9361-Z7035 on `lablp`
(Tick-timed AD9361 FastLock RX+TX hops, gated capture, 1G SFP, sample-exact gated timestamps)
both pass their hardware workflows. Talise settle time is still a configured knob, not a
measurement, and one ADRV9361-Z7035 gapless timestamp issue is open
([#20](https://github.com/tfcollins/hopcap/issues/20)). The matrix, prerequisites and commands are
in [Reproduce the hardware results](how-to/reproduce-hardware-results.md); each claim links a
dated report under *Reports*.
```

hopcap composes two upstream projects into one example of the DataX radar-tracking proposal's
dwell loop (close admission, hard-timed profile select, qualified settle, publish Context N+1,
open capture):

- [Tick](https://github.com/tfcollins/tick) fires the Talise frequency-hopping-mode (FHM) GPIO at
  an exact device-time tick.
- [vrt49](https://github.com/tfcollins/vrt49) frames samples as VITA 49.2 over UDP on the SFP+ or QSFP cage.
- A new FPGA block, `vrt49_fhm_hop_ctrl`, watches the same Tick edge, drains and settles, hands
  the hop frequency and a hop epoch to the framer as a hardware Context packet, then opens
  sample admission for a fixed capture length.

```{toctree}
:maxdepth: 1
:caption: The example

example
```

```{toctree}
:maxdepth: 1
:caption: Tutorials

tutorials/dry-run
tutorials/first-hardware-run
```

```{toctree}
:maxdepth: 1
:caption: How-to

how-to/build
how-to/reproduce-hardware-results
how-to/tron-nemo-runbook
how-to/adrv9361-lablp
how-to/decode-and-replay
how-to/measure-settle
```

```{toctree}
:maxdepth: 1
:caption: Reference

reference/cli
reference/hopctrl-registers
reference/manifest-schema
reference/requirements-traceability
```

```{toctree}
:maxdepth: 1
:caption: Explanation

explanation/architecture
explanation/fhm-pipeline
explanation/pps
explanation/loss-accounting
```

```{toctree}
:maxdepth: 1
:caption: Reports

reports/index
```
