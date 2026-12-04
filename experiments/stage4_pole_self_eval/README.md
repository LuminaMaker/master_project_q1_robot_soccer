# S-shaped Pole Weaving self-evaluation

The submission pair is the complete 40-episode self-assessment for `robust_push_seed1`. This checkpoint was frozen before the first self-assessment. It succeeded in **34 of 40 episodes** and scored **13.33/15**. [Submission JSON](submission/pole-weaving.json) · [Submission CSV](submission/pole-weaving.csv)

The course requires a single checkpoint selected on independent fixed validation. In the team's earlier stress tests, this checkpoint passed 20/20 nominal-route trials in each of the two strongest disturbance tiers. The two other released policies are included for comparison below. [Course specification](https://github.com/MohismLab/master_project_q1_robot_soccer/blob/2fe66a5867559ad4799e2fab62c4d0431354c37a/openspec/changes/unify-course-evaluation/specs/course-evaluation/spec.md) · [Team stress results](../stage3_pole_stress/stress_table_fixed.md)

## Training variants

The team compared five trained checkpoints. Fast Anchor retains the baseline training settings and speeds up evaluation. Anti-Drift uses an initial Actor learning rate of `5e-6` and cosine decay to `5e-7` over 500 Actor updates. Robust Push builds on Anti-Drift with action noise and increased rollout collection. Across the two Anti-Drift seeds, the mean ratio of final to best held-out RMSE was 1.15×, compared with 17.49× for the Stage 1 baseline. [Hyperparameter summary](../../docs/hyperparams-summary.md) · [Team results](../figures/summary_tables.md)

## Evaluation protocol

The original course evaluator ran all 40 episodes on `nominal-01` using seeds `20261103`–`20261142`. Each seed sets a starting XY displacement within 5 cm and a yaw offset within ±5°. All checkpoints used the same fixed perturbations. The success check requires route completion, an endpoint error and root XY trajectory RMSE of at most 0.5 m each, zero pole collisions, and zero falls.

The score is `10 × success rate + 5 × mean progress`, where each episode's progress is the fraction of the three poles passed correctly. Both terms include all 40 episodes. [Official course instructions](https://github.com/MohismLab/master_project_q1_robot_soccer/blob/2fe66a5867559ad4799e2fab62c4d0431354c37a/courses/pole-weaving/README.md#course-evaluation)

## Official 40-episode results

| Checkpoint | Successful episodes | Score /15 | Mean RMSE | Worst RMSE | Mean endpoint error | Falls |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `anti_drift_seed0` | 40/40 | **15.00** | 3.19 cm | 4.90 cm | 2.20 cm | 0 |
| `fast_anchor_seed0` | 40/40 | **15.00** | 3.17 cm | 6.31 cm | 2.90 cm | 0 |
| `robust_push_seed1` | 34/40 | **13.33** | 3.48 cm | 11.36 cm | 33.06 cm | 6 |

Mean and worst RMSE describe root XY tracking error across the 40 episodes, including episodes that ended early. All three models recorded zero pole collisions. The 95% Wilson intervals for success are 91.2–100.0% for both 40/40 results and 70.9–92.9% for the 34/40 result. Mean progress was 1.000 for both perfect scores and 0.967 for Robust Push. Successful episodes averaged 13.5 s for each policy, based on 40, 40, and 34 completions respectively.

Four of the six Robust Push falls occurred after it cleared all three poles. The other two occurred after it cleared the first pole. This accounts for its 96.7% mean course progress and 85% success rate.

![Official 40-episode scores, successes and tracking error for the three released checkpoints](figures/official-40-run-comparison.png)

- [Anti-Drift complete JSON](comparison/anti_drift_seed0/pole-weaving.json) · [CSV](comparison/anti_drift_seed0/pole-weaving.csv)
- [Fast Anchor complete JSON](comparison/fast_anchor_seed0/pole-weaving.json) · [CSV](comparison/fast_anchor_seed0/pole-weaving.csv)
- [Summary CSV with checkpoint digests and repeatability checks](comparison/results.csv)

All 120 rerun episodes matched their original results. Each local JSON and CSV pair was byte-for-byte identical, including per-seed tracking errors. `robust_push_seed1` fell on seeds `20261111`, `20261112`, `20261120`, `20261121`, `20261134`, and `20261139` in both runs. This establishes repeatability for the fixed set of starting conditions.

## Historical stress tests

The team reported 20/20 earlier acceptance trials for each of the five candidates. The chart below summarizes the team's four-tier stress tests, with 20 episodes per route and 40 per tier. Those tiers include sensor and action noise, domain randomization, and pushes. The `robust_push_seed0` stress points use the update-2025 checkpoint. The team's final selected weight for that seed is from update 2475. [Acceptance summary](../figures/summary_tables.md) · [Stress test methods and results](../stage3_pole_stress/README.md)

![Historical team stress-test results across five Pole Weaving checkpoints](figures/historical-stress-comparison.png)

The official 40-episode scores for `anti_drift_seed1` and `robust_push_seed0` require their original selected checkpoint files. The release includes the three models in the official-results table. [Checkpoint release](https://github.com/weixingWan/master_project_q1_robot_soccer/releases/tag/v1.0-q1-deliverables)

## Perturbed-run demonstration

The four frames show `anti_drift_seed0` at 0, 4.5, 9.0, and 13.5 s, read left to right and top to bottom. This replay uses official seed `20261103`, with a starting offset of +3.04 cm in X, −3.52 cm in Y, and −1.32° of yaw. The robot cleared all three poles in 13.5 s with zero contacts or falls.

![Four frames of the official perturbed Anti-Drift run on nominal-01](figures/perturbed-run-seed-20261103.png)

## Reproduce the assessment

Use the upstream [course evaluator at commit `2fe66a5`](https://github.com/MohismLab/master_project_q1_robot_soccer/tree/2fe66a5867559ad4799e2fab62c4d0431354c37a) and SuperMimic at `118338b19dcd14f768d1e7de5a48d04b78987688`. The reports were generated on CPU with Python 3.11.18, PyTorch 2.9.0+cu128, MuJoCo 3.17.0, and Warp 1.18.0.

The public JSON and CSV replace machine-specific path prefixes with workspace labels. They retain the full 40 episodes, scores, initial conditions, and checkpoint digests. The digest in each report identifies the matching weight in the release.

From the upstream checkout in its course environment, use the desired weight from the release and the default episode count.

```bash
OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 \
  python -m course_evaluation --task pole-weaving --device cpu \
  --checkpoint /path/to/pole_robust_push_seed1_best.pt \
  --output logs/course-evaluation/pole-weaving.json
```
