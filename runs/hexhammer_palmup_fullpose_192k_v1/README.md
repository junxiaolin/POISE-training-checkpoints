# POISE training trajectory: hexhammer_palmup_fullpose_192k_v1

This supplement accompanies POISE v0.1.0-rc1 (source commit `abc0960`).
All checkpoint and TensorBoard data stop at the released reference checkpoint,
**iteration 89,800, inclusive**. No later training data are included.

- 91 original checkpoints: every 1,000 iterations from iteration 0, plus
  the exact released reference checkpoint. Checkpoint bytes are unchanged.
- Iterations are zero-based: `model_0.pt` follows the first PPO update, not an
  untrained policy. The manifest provides completed updates and global transitions.
- TensorBoard includes 11 selected training scalar tags at every iteration
  from 0 through 89,800. Values and original timestamps are preserved.
- For Convex9, the original trajectory through 18,100 is followed by the resumed
  trajectory from 18,101. Duplicate/discarded pre-resume events are not included.
- Configurations are copied from the public release; `qualitative_rollout_recipe.json`
  merges its training recipe with its pinned qualitative rollout overrides.

## Inspect the learning logs

```bash
sha256sum -c SHA256SUMS
tensorboard --logdir tensorboard --port 6006
```

These are curriculum-dependent **training** metrics. Success rates here are not
scores on a fixed evaluation target bank. To report an evaluation learning curve,
evaluate each checkpoint with the same reset/target bank, wrist distribution,
success thresholds, horizon, dynamics/noise settings and deterministic policy.
This supplement does not contain newly computed evaluation success rates.

## Load an intermediate policy

The release's named setup command validates the fixed reference checkpoint or a
matching setup-bound checkpoint. Historical intermediate files predate that setup
contract. Do not relabel them as the final reference or change their hashes.
After fetching this setup's assets, the lower-level entry supports them. Run from
the public POISE source checkout in the configured Isaac environment:

```bash
python scripts/play.py \
  --recipe /path/to/hexhammer_palmup_fullpose_192k_v1/configs/qualitative_rollout_recipe.json \
  --checkpoint /path/to/hexhammer_palmup_fullpose_192k_v1/checkpoints/model_1000.pt \
  --num-envs 4 --steps 400 --headless \
  --output outputs/rollout/intermediate_1000
```

This is the released qualitative continuous-target rollout, **not** the fixed
first-target evaluation protocol. TensorBoard iteration is the appropriate x-axis
for update count; use the manifest's global transitions for sample-efficiency plots.

## Attribution and terms

Checkpoint and training-data supplement: CC BY 4.0, Poise contributors.
Configuration/documentation code: MIT. See the included license texts and cite
POISE. Required robot and grasp-generation assets retain their separate upstream
terms; they are downloaded separately from the original release.
