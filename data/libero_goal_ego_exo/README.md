# Ego–Exo LIBERO-Goal Human Video Dataset

120 synchronized top-down (`exo`) and chest-mounted (`ego`) recordings of one person performing the 10 LIBERO-Goal manipulation tasks (`G01`–`G10`) on a single shared tabletop with identical initial object placement, so that the initial scene carries no goal information.

## Summary

- **Clips:** 120 valid dual-view recordings (3 sessions `s1`, `s2`, `s3` × 40 clips/session = 12 clips per goal).
- **Order:** Randomized per session (`seed = 20261127`).
- **Timing statistics (`labels.csv`):**
  - Median idle rest before movement (`tay_nghi_s`): **2.5 s**
  - Median first-contact time (`t_on_s`): **3.0 s**
  - Median disambiguation lag (`t_disamb_s - t_on_s`): **1.0 s** (`0.0 s` on 50/120 clips — the 5 goals distinguishable on first contact: `G01`, `G02`, `G06`, `G09`, `G10`)
  - Shared-onset groups requiring transport direction: bowl (`G03`–`G05`) and bottle (`G07`–`G08`)

## Columns in `labels.csv`

| Column | Description |
|---|---|
| `clip_id` | Unique clip identifier (`{session}_{idx}_{goal}`) |
| `session` | Recording session (`s1`, `s2`, `s3`) |
| `goal` | LIBERO-Goal task ID (`G01`–`G10`) |
| `order_idx` | Randomized execution index within the session |
| `file_front` | Top-down (`exo`) source clip / timestamp range |
| `file_chest` | Chest-mounted (`ego`) source clip |
| `t_on_s` | Manual timestamp of first hand–object contact (seconds) |
| `t_disamb_s` | Manual timestamp when the goal becomes unambiguous (seconds) |
| `t_end_s` | Manual timestamp of task completion (seconds) |
| `tay_nghi_s` | Duration hands remain still at start of clip (seconds) |
| `valid` | Validity flag (`1` for all 120 released clips) |

Raw video archives are hosted separately due to file size; contact the author or see the release link once published.
