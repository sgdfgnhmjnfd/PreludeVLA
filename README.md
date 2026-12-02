<div align="center">

# PreludeVLA

### Spatio-Temporal Video Representations for Early Human Intention Recognition in Instruction-Free Vision–Language–Action Policies

[![Policy](https://img.shields.io/badge/policy-SmolVLA-8a2be2?style=flat-square)](#intention-token-on-libero-10)
[![Encoders](https://img.shields.io/badge/readers-SigLIP%20%2B%20VideoMAE-orange?style=flat-square)](#five-dataset-visual-reader-comparison)
[![Protocol](https://img.shields.io/badge/protocol-pre--registered-informational?style=flat-square)](#evaluation-protocol)
[![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](LICENSE)

</div>

---

## Overview

A collaborative robot that assists before being spoken to faces two coupled questions:
1. **Which frozen visual reader recognises the human's task early — and is it reading motion or just the scene?**
2. **How can a recognised goal enter a Vision–Language–Action (VLA) policy when the instruction slot is empty?**

**PreludeVLA** positions **spatio-temporal video representation (`VideoMAE-SSv2`)** from an **egocentric (`ego`) viewpoint** as the primary candidate for early human manipulation intention recognition in human–robot collaboration, evaluated systematically against:
- **Baseline & Scene Control:** Per-frame image features (**SigLIP so400m**, `S+M`) and strict **scene-only (`S`)** controls across **six datasets**.
- **Viewpoint & Timing Ablations:** Top-down (`exo`) and dual-view (`exo+ego`) vs. primary `ego`, plus causal observation windows (`S`, `Pre`, `On+0.5 s`, `On+1 s`, `p25–p100`) on our new **120-clip ego–exo LIBERO-Goal dataset** (`data/libero_goal_ego_exo/labels.csv`).
- **Fusion Controls (comparative controls, not the primary claim):** Direct concatenation, late fusion, `I3D`, end-to-end `ACF`, and `ACF-stack`.
- **Stage 2 (Intention-Token Policy):** A single linear **Intention Adapter** (`1152 → 960`, ~0.25% of policy parameters) injecting the recognised goal into **SmolVLA** when the instruction is empty.

> *Methodological note:* Because the initial LIBERO-Goal pre-registration locked its primary gates (`R0`, `H1`) on `Concat (exo)`, `VideoMAE-SSv2 + ego` is reported transparently as an empirically identified primary candidate pending independent cross-participant and closed-loop (Part B) confirmation.

<p align="center">
  <img src="docs/assets/fig_pipeline.png" width="98%" alt="PreludeVLA two-stage architecture pipeline">
  <br><em>Overview of PreludeVLA: complementary frozen visual readers (SigLIP + VideoMAE) recognise the task early from a human video prefix, and a linear adapter passes the predicted goal as a single intention token into SmolVLA when the instruction is empty.</em>
</p>

---

## Key Results

### 1. Six-Dataset Visual Reader Comparison

Frozen features + inner-CV linear classifier, held-out people/scenes/sessions/blocks, balanced accuracy (%) for EgoIntent/Breakfast/HABIT and accuracy (%) for LIBERO-10, Shared-Table Human videos, and LIBERO-Goal (causal `[t_on, t_end]` LOSO).

| Reader | LIBERO-10 (`p=25`) | Shared Tables (`p=25` / `p=50`) | EgoIntent (`p=50`) | Breakfast (`p=25`) | HABIT Donut (`end-1s`, robot / head) | LIBERO-Goal (`p=25` / `p=50`, ego / exo) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Chance | 10.0 | 44.4 | 10.0 | 10.0 | 25.0 | 10.0 |
| Scene only (SigLIP S) | 91.0 | 42.0 | 11.2 | 30.4 | 27.8 / 27.4 | 13.3 / 12.5 |
| SigLIP per-frame (S+M) | **99.5** | 71.6 (74.1) | 10.4 | 40.9 | 26.3 / 47.0 | 28.3 / 17.5 (33.3 / 21.7) |
| VideoMAE-SSv2 | — | 79.0 (75.3) | **11.9** | 34.0 | 66.7 / **73.3** | **50.8** / 29.2 (**65.8** / 41.7) |
| I3D | — | — | — | 25.8 | — | — |
| Concat (SigLIP + I3D) | — | — | — | 37.4 | — | — |
| **Concat (SigLIP + VideoMAE)** | — | 77.8 (76.5) | — | 43.1 (53.5) | 58.6 / 69.4\* | 46.7 / 20.8 (58.3 / 30.0) |
| Late fusion (SigLIP + VideoMAE) | — | **80.2** (**79.0**) | — | 41.8 (44.2) | 69.1\* | — |
| ACF (end-to-end learned gate) | — | — | — | 38.5 (36.7) | 31.2 / 44.8\* | — |
| ACF-stack (OOF probability gating) | — | 71.6 (74.1) | — | **45.0** (48.2) | 50.1 / 69.4\* | — |

*\*Right-hand HABIT cell uses both robot and head cameras; Breakfast values in parentheses are at `p=50`. Sources: [`stage18_scene_motion_ego`](results/stage18_scene_motion_ego/bang_3x3.md), [`stage19_temporal`](results/stage19_temporal/bang_so_sanh.md), [`stage21a_goal_recog`](results/stage21a_goal_recog/summary.md), [`stage23b_siglip`](results/stage23b_siglip/bang_so_sanh.md), [`stage24_videomae_breakfast`](results/stage24_videomae_breakfast/summary.md), [`stage26_acf_breakfast`](results/stage26_acf_breakfast/summary.md), [`stage27_acf_donut`](results/stage27_acf_donut/summary.md), [`stage27b_acf`](results/stage27b_acf/summary.md).*

<p align="center">
  <img src="docs/assets/fig_results.png" width="98%" alt="Early causal recognition on LIBERO-Goal and cross-dataset visual reader comparison">
  <br><em>(a) Strictly causal early recognition on ego–exo LIBERO-Goal (120 clips, LOSO). (b) Cross-dataset reader and fusion comparison across four human benchmarks.</em>
</p>

**Takeaways:**
- **No single encoder wins everywhere.** VideoMAE dominates fixed-scene benchmarks (HABIT: 73.3% vs. 47.0% for SigLIP; LIBERO-Goal chest ego view at `p=50`: 65.8% vs. 33.3%, reaching 89.2% at `p=100`, with scene-only at 8.3–15.0% and negative control at 10.3%), whereas SigLIP outperforms VideoMAE on Breakfast where objects cue the dish (40.9% vs. 34.0%, `−7.0 [−12.1, −1.7]`).
- **Egocentric view strongly outperforms overhead exo on a fixed scene.** On LIBERO-Goal (LOSO, causal `[t_on, t_end]`), chest-mounted ego beats top-down exo across every reader (`VideoMAE` at `p=50`: 65.8% vs. 41.7%; `Concat`: 58.3% vs. 30.0%; pre-registered gates `R0` PASS at 10.0% and `H1` PASS at `+20.0 pp [+12.9, +27.4]`). At `On+0.5 s`, VideoMAE ego reaches 60.0% on the 5 contact-separable goals vs. 35.0% on the 5 transport-dependent goals.
- **Direct concatenation (SigLIP + VideoMAE) is the most stable choice; learned gating does not beat it.** End-to-end ACF overfits small data (44.8% on HABIT). Even after fixing overfitting via OOF probability stacking (`ACF-stack`: 69.4% HABIT, 74.1% shared tables) or heavier regularization (`ACF-neural-reg`: 69.8% HABIT), all three Bonferroni-corrected pre-registered tests (`H1–H3`) fail against direct concatenation and VideoMAE ([`stage27b_acf`](results/stage27b_acf/summary.md)).
- **Post-contact recognition, not pre-contact anticipation.** On our shared-table human videos, all tested inputs stay near chance (42–49% vs. 44.4% chance) before first hand–object contact; predictions stabilize `0.5–1.25 s` after contact ([`stage16_scene_motion`](results/stage16_scene_motion/accuracy.csv)).

---

### 2. Intention Token on LIBERO-10

All rows evaluated on the exact same **300 paired units** (10 tasks × 30 initial states, seeds `1000 + e`, 520 max steps). Under the **official training recipe** (40 LIBERO tasks, 1,693 demos, 8-D state, 2 cameras, frozen SmolVLM2, 25k steps, batch 32; [`train_official`](results/train_official/summary.md)):

| Policy | Goal Input | Official Recipe (25k) | Old Config (25k) |
|---|---|:-:|:-:|
| SmolVLA (baseline) | Exact instruction | **119 / 300** (39.7%) | 55 / 300 (18.3%) |
| SmolVLA (baseline) | Empty instruction | 0 / 300 (0.0%) | 0 / 300 (0.0%) |
| SmolVLA (baseline) | Paraphrased instruction | 13 / 300 (4.3%) | 1 / 300 (0.3%) |
| SmolVLA (baseline) | Goal-state phrasing (`"I want ..."`) | 17 / 300 (5.7%) | 1 / 300 (0.3%) |
| **PreludeVLA** (empty instruction) | **Token: exact task** | **97 / 300** (32.3%) | 52 / 300 (17.3%) |
| **PreludeVLA** (empty instruction) | **Token: paraphrased** | **85 / 300** (28.3%) | 52 / 300 (17.3%) |
| **PreludeVLA** (empty instruction) | **Token: goal-state phrasing** | **76 / 300** (25.3%) | 44 / 300 (14.7%) |
| **PreludeVLA** (empty instruction) | Token: wrong task | 0 / 300 (0.0%) | 3 / 300 (1.0%) |
| Public `lerobot/smolvla_libero` | Exact instruction | 145 / 300 (48.3%) | — |

**Paired comparisons (official recipe, 10,000-bootstrap 95% CI):**
- Correct token vs. wrong token: **`+32.3 pp [+27.0, +37.7]`** (97 / 0, PASS).
- Correct token vs. exact instruction: **`−7.3 pp [−13.0, −1.7]`** (26 / 48) — the token does **not** replace an exact instruction when the user speaks the trained wording.
- Paraphrased goal via token vs. via instruction slot: **`+24.0 pp [+18.7, +29.3]`** (77 / 5); goal-state phrasing: **`+19.7 pp [+14.0, +25.3]`** (74 / 15).

Closed-loop video → intention → token → robot evaluation (299 episodes, old 25k config; [`stage12_end_to_end`](results/stage12_end_to_end/)): supervised classifier `C` reaches **51/299**, training-free matcher `F` reaches **35/299** (and **50/299** with simulated confidence-based clarification on 17.1% of episodes), while wrong token gives **3/299**.

---

### 3. Ego–Exo LIBERO-Goal Dataset

<p align="center">
  <img src="docs/assets/fig_goal_ego_exo.jpg" width="95%" alt="Ego-exo LIBERO-Goal examples (G04 vs G03)">
  <br><em>Top: G04 (bowl on stove). Bottom: G03 (bowl on plate). Each cell shows synchronized top-down (left) and chest-mounted (right) views at idle, contact, disambiguation, and completion.</em>
</p>

See [`data/libero_goal_ego_exo/README.md`](data/libero_goal_ego_exo/README.md) and [`data/libero_goal_ego_exo/labels.csv`](data/libero_goal_ego_exo/labels.csv) for the full 120-clip metadata and manual contact/disambiguation timestamps.

---

## Repository Structure

```text
PreludeVLA/
├── policies/
│   ├── intention/         # Linear Intention Adapter (1152 → 960)
│   └── smolvla/           # SmolVLA extended with optional prefix intention token
├── datasets/              # Dataset adapters (EgoIntent, LIBERO helpers)
├── vlia_data/             # LIBERO intention-token dataset wrappers
├── envs/                  # LIBERO evaluation environment wrappers
├── config/                # Task and suite YAML/JSON configs
├── data/
│   └── libero_goal_ego_exo/   # 120-clip ego–exo LIBERO-Goal labels & schema
├── scripts/               # Reproducible experiment & analysis scripts + unit tests
├── results/               # Pre-registrations, summary tables, CSVs, and configs
└── docs/assets/           # Paper & README figures
```

---

## Installation & Quick Check

```bash
pip install -e .
# For LIBERO training and rollouts, install LeRobot with SmolVLA extras:
# git clone https://github.com/huggingface/lerobot.git && pip install -e "lerobot[smolvla]"
```

Run the data-free self-test:
```bash
python scripts/test_stage12.py
```

---

## Evaluation Protocol

Every main experiment follows a pre-registered protocol (`results/prereg_*.md` and `results/*/PREREG.md`):
- **Grouped splits only:** split by video, person, scene, or recording block — never by frame.
- **Nested cross-validation:** all hyperparameters and model configurations are selected inside training folds only.
- **Clustered / paired bootstrap:** 10,000 resamples at the person, video, block, or paired-episode level.
- **Scene-only controls:** every visual reader benchmark is paired with a scene-only baseline (`S`).

---

## Citation

```bibtex
@misc{preludevla2026,
  title  = {PreludeVLA: Spatio-Temporal Video Representations for Early Human Intention Recognition in Instruction-Free Vision--Language--Action Policies},
  author = {Vu Thi Thu Trang and Xiem HoangVan and Phong C. H. Nguyen},
  year   = {2026},
  url    = {https://github.com/sgdfgnhmjnfd/PreludeVLA}
}
```

## License

[MIT](LICENSE)
