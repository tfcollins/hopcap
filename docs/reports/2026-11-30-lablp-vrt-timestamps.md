# ADRV9361-Z7035 VRT timestamps are sample-exact in every gated window — 2026-11-30

**Result:** 22/22 hardware tests pass over 3 fresh boots on place `lablp`. On every boot the
vrt49 time base was LOCKED before the stream and still LOCKED after it, no PPS was missed and
nothing resynced, and every timestamp step inside the gated capture windows was sample-exact:
3,936 steps per boot, 0 errors. This is the same check the ADRV9009-ZU11EG reference makes on
its gated run ([2026-10-25 report](2026-10-25-tron-vrt-timestamps.md)), and it is what moves
`timestamps` on this board to validated in `support.json`.

**Image and plan:** the `adrv9361` profile built by `hw-test-adrv9361.yml` on the nemo runner
from hopcap `9bdbba5`, loaded at runtime on the stock Kuiper card; plan
`examples/plans/adrv9361-loopback-8slot.json` (15.36 MSPS). **CI:**
[run 46372757213](https://github.com/tfcollins/hopcap/actions/runs/46372757213), the PR run of
[#19](https://github.com/tfcollins/hopcap/pull/19) that added
`test_gated_vrt_timestamps_are_sample_exact`.

## What is checked

The framer stamps each IF Data packet `floor(k × q / 2^32)` ps after the last PPS edge, where
`k` counts samples since that edge and `q` is `v49_tb_ps_per_sample_q32`. Between two
consecutive packets `n` samples apart the step must be `floor(n × q / 2^32)` ps or one more;
`src/hopcap/stamps.py` judges every such step, and the test asserts:

- the time base is LOCKED after arming and still LOCKED after the run, with the same `missed`
  count and no `resync_sticky`;
- at least one step was checked, no stamp is zero, none decreases, and no step is wrong.

## Results

| Boot | Gated packets | Steps checked | Step errors | Zero / non-increasing | PPS crossings |
|---|---|---|---|---|---|
| 1 | 3,952 | 3,936 | 0 | 0 / 0 | 0 |
| 2 | 3,952 | 3,936 | 0 | 0 / 0 | 0 |
| 3 | 3,952 | 3,936 | 0 | 0 / 0 | 0 |

The time base was LOCKED before and after on all three boots, `missed` stayed at 2 across the
run, and `resync_sticky` stayed clear.

## Known issue: the packet after a PPS edge in gapless capture

The gapless run is report-only, and it shows why. In it, the packet after one whose seconds
field advanced is stamped short of its sample count:

| Boot | Gapless steps checked | Short steps | PPS crossings | Crossing residual |
|---|---|---|---|---|
| 1 | 1,524,433 | 5 | 25 | −3.84 µs … +1 ps |
| 2 | 1,555,596 | 10 | 25 | −6.84 µs … +1 ps |
| 3 | 1,457,035 | 10 | 23 | −7.75 µs … +1 ps |

Gated windows are 4 ms and never cross a PPS edge, and neither does the reference's gated run,
so neither sees it. It is tracked in
[#20](https://github.com/tfcollins/hopcap/issues/20); the gapless check becomes an assertion
when that is fixed.
