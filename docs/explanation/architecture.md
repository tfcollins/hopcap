# Architecture

```
host (nemo)                        tron PL (sys_cpu_clk 100 MHz)                      Talise A
hopcap run ── iio_attr ──► axi_timed_command_scheduler_0 @0x86000000
  │ stage frequency_hopping_mode        │ gpio_out[0] ─────────────────────────────► TAL_GPIO_0 (FHM trigger)
  │ (one hop ahead, readback)           │ gpio_out[3:0] ─► vrt49_fhm_hop_ctrl_0 @0x84AC0000
  │ /dev/mem: slots, SETTLE, CAPTURE          IDLE→DRAIN→SETTLE→PUBLISH→OPEN(capture_ticks)→CLOSED
  │                                           fabric_sample_enable / fabric_context_* ─► axi_vrt49_framer_0
  ◄── UDP 192.0.2.1:4991 ◄── Corundum SFP+ (or QSFP lane 0) ◄── udp_tx ◄── framer (IF Data + Context)
```

The DataX dwell loop maps onto it as:

| DataX step | hopcap |
|---|---|
| close admission at T0 | Tick edge → controller DRAIN (gate shut, framer finishes its owned packet) |
| select profile with a hard edge | the same Tick edge on TAL_GPIO_0 commits the Talise hop |
| qualified settling guard | `SETTLE_TICKS` |
| publish Context N+1 | PUBLISH: slot frequency + epoch handed to the framer; Context leaves before any data |
| open capture at T2 | OPEN for `CAPTURE_TICKS`, then CLOSED |

The controller never generates the FHM pulse; Tick's validated `gpio_out[0]` path is untouched.
Overlapping events use latest-wins semantics with `SUPERSEDED_COUNT`, and `EPOCH` counts every
event so a consumer can see from an epoch gap that a Context was never published.

Capture length is in Tick ticks; the framer finishes packets atomically, so received samples are
checked within one packet (360 samples) of the expected count.

Tick's `pps_in` comes from `tick_pps_select_0`. It uses a qualified external 1PPS on PMOD0_D4
(`gpio_i[16]`) when one is present, and otherwise falls back to Corundum's PTP PPS
(`ptp_pps_str`), the same net vrt49's time base uses. Its state appears on EMIO `gpio_i[20]`
(`sel_ext`) and `gpio_i[21]` (`ext_alive`). The selection rule, the no-spurious-edge
guarantee and what "aligned" means without an external PPS are covered in
[Tick's 1PPS](pps.md).

## The ADRV9361-Z7035 variant

The `adrv9361` profile keeps the same controller but moves the hop to the AD9361: Tick
`gpio_out[2:0]` drives CTRL_IN[3:1] (FastLock profile k for RX and TX together) and `gpio_out[3]`
is the controller's event. Tick runs at 50 MHz, the controller at 100 MHz, and an internal
`tick_pps_gen` replaces the PPS selector. See
[Run on the ADRV9361-Z7035](../how-to/adrv9361-lablp.md).
