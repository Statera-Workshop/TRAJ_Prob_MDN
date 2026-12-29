# TRAJ_Prob_MDN

**PAI-SG Phase 11 `Mixture Density Network` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI labels (CC BY-NC-SA 3.0): **non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| Mixture Density Network | `prediction.trajectory_forecast` | supervised | from_scratch, S budget | pass | 0.138 | 5 / 5 |

## Method

MLP with 5 trajectory modes (diagonal Gaussians per step); the most likely mode is scored. Reference: constant velocity. The loss in the table is the training ADE in metres.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Bishop, Mixture density networks, Aston University report NCRG/94/004, 1994

## Results

Data: KITTI tracking training labels (label_02 + oxts), world frame, 5 Hz, observe 1.4 s, predict 2.4 s; split by sequence (test 0001 0006 0008 0010 0013 0016 0018); scored agents moved >= 0.5 m while observed.

Value: skill = 1 - ADE / ADE of constant velocity (one prediction per agent; higher is better, 0 = no gain).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `tr_mdn` | 0.138 | 0.000 | 0.000 | 1.020 -> 0.576 | pass |
| 778 | `tr_mdn_s778` | 0.081 | 0.000 | 0.000 | 1.001 -> 0.625 | pass |
| 779 | `tr_mdn_s779` | 0.151 | 0.000 | 0.000 | 1.053 -> 0.578 | pass |
| 780 | `tr_mdn_s780` | 0.124 | 0.000 | 0.000 | 0.928 -> 0.585 | pass |
| 781 | `tr_mdn_s781` | 0.106 | 0.000 | 0.000 | 1.007 -> 0.577 | pass |

All 5 finished seeds: mean 0.120, range 0.081 - 0.151 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| windows_train | 842 |
| windows_test | 331 |
| agents_test | 933 |
| ade_constant_velocity | 0.6354 |
| ade_standing | 7.8572 |
| fde_constant_velocity | 1.4456 |
| params | 52341 |
| ade | 0.5477 |
| fde | 1.2244 |
| train_min | 0.2 |
| peak_vram_gb | 0.03 |

</details>

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `tr_mdn_model.pth` (0.2 MB), SHA-256 `310f297cb3f1452dc6d48e2156aa8e7de87da6e0475e84683f6a748be9d3963a`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_traj.py --model mdn --name tr_mdn
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
