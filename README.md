# POISE Training Checkpoints

Intermediate checkpoints and training logs for two reference runs in
[POISE v0.1.0-rc1](https://github.com/junxiaolin/Poise/releases/tag/v0.1.0-rc1)
(source commit `abc09601154bf36fc407582e3e5706fb862a3415`).

**All checkpoints and logs stop at the corresponding released reference iteration, inclusive.**
No later training data are included. The main [POISE repository](https://github.com/junxiaolin/Poise)
provides the simulator code, object assets, grasp caches, and environment instructions.

| Setup | GPUs / parallel environments | Released iteration | Checkpoints | TensorBoard |
| --- | --- | ---: | ---: | --- |
| Convex9 · fixed palm up · `manualconvex9_palmup_v1` | 1×A800; 2 ranks × 32,000 = 64,000 | 23,300 | 25 | 47 selected scalar tags, steps 0–23,300 |
| HexHammer · fixed palm up · no tactile · `hexhammer_palmup_fullpose_192k_v1` | 4×A800; 8 ranks × 24,000 = 192,000 | 89,800 | 91 | 11 selected scalar tags, steps 0–89,800 |

Both runs use seed 42 and 8 rollout steps per update. Convex9 uses a global
curriculum frontier minimum of 5,000; HexHammer uses 20,000.

## Download

Get files from the [supplement release](https://github.com/junxiaolin/POISE-training-checkpoints/releases/tag/v0.1.0-rc1).
Large binary files are Release assets; cloning this repository downloads only documentation and metadata.

| File | Contents | Size |
| --- | --- | ---: |
| [manualconvex9_palmup_v1_through_23300.tar.gz](https://github.com/junxiaolin/POISE-training-checkpoints/releases/download/v0.1.0-rc1/manualconvex9_palmup_v1_through_23300.tar.gz) | Checkpoints, clipped TensorBoard log, configurations, manifest, licenses | 207.6 MiB |
| [hexhammer_palmup_fullpose_192k_v1_through_89800.tar.gz](https://github.com/junxiaolin/POISE-training-checkpoints/releases/download/v0.1.0-rc1/hexhammer_palmup_fullpose_192k_v1_through_89800.tar.gz) | Checkpoints, clipped TensorBoard log, configurations, manifest, licenses | 678.9 MiB |
| [Convex9 TensorBoard only](https://github.com/junxiaolin/POISE-training-checkpoints/releases/download/v0.1.0-rc1/events.out.tfevents.manualconvex9_palmup_v1_through_23300) | The same clipped log, without models | 220.0 MiB |
| [HexHammer TensorBoard only](https://github.com/junxiaolin/POISE-training-checkpoints/releases/download/v0.1.0-rc1/events.out.tfevents.hexhammer_palmup_fullpose_192k_v1_through_89800) | The same clipped log, without models | 139.8 MiB |

Download `SHA256SUMS` alongside your selected files, then verify before extraction:

```bash
sha256sum --ignore-missing -c SHA256SUMS
tar -xzf manualconvex9_palmup_v1_through_23300.tar.gz
tar -xzf hexhammer_palmup_fullpose_192k_v1_through_89800.tar.gz
```

Each archive contains a setup directory with `checkpoints/`, `tensorboard/`,
`configs/`, `manifest.json`, and an internal `SHA256SUMS`.

## View training curves

After extracting both archives, run:

```bash
tensorboard --logdir_spec \
  Convex9:manualconvex9_palmup_v1/tensorboard,HexHammer:hexhammer_palmup_fullpose_192k_v1/tensorboard \
  --port 6006
```

Open `http://localhost:6006`. To use only the standalone event files, place each in
a separate subdirectory under `logs/`, then run `tensorboard --logdir logs --port 6006`.

These logs contain selected training scalars at every iteration, with original values
and wall-clock timestamps preserved. They are compact exports, not the complete raw
training logs. Convex9 follows the initial run through iteration 18,100 and its
continuation from 18,101; discarded pre-resume events are excluded.

## Evaluate intermediate policies

Checkpoints are selected every 1,000 iterations starting at 0, plus the exact released
reference checkpoint. Their bytes are unchanged. Iterations are zero-based:
**`model_0.pt` is after the first PPO update**, not an untrained initialization.

The per-run manifests list each file's SHA-256, completed updates, and cumulative
global transitions. With 8 rollout steps, one update corresponds to 512,000 transitions
for Convex9 and 1,536,000 for HexHammer. Use global transitions when comparing sample efficiency.

Training success metrics depend on the current curriculum. An evaluation learning
curve requires evaluating each checkpoint with the same reset/target bank, wrist
distribution, success thresholds, horizon, dynamics/noise settings, and policy mode.
This supplement does not contain newly computed evaluation scores.

See the per-run guides for configuration details and intermediate-policy rollout commands:

- [Convex9](runs/manualconvex9_palmup_v1/README.md)
- [HexHammer](runs/hexhammer_palmup_fullpose_192k_v1/README.md)

Historical intermediate checkpoints predate the release's named-setup checkpoint
contract. The guides use POISE's lower-level `scripts/play.py` entry point with a
recipe matching the released qualitative rollout. Such a rollout is distinct from
a fixed first-target evaluation protocol.

## License and citation

Checkpoints and training logs are distributed under [CC BY 4.0](LICENSE-assets.txt).
Documentation and configuration code are covered by [MIT](LICENSE-code.txt).
Please cite POISE using the citation in the [main repository](https://github.com/junxiaolin/Poise).
Robot and other upstream assets retain their own terms and are obtained separately.
