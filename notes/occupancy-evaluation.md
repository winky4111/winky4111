[← Profile](https://github.com/winky4111) · [简体中文](occupancy-evaluation.zh-CN.md)

# Same predictions, different IoU. What changed?

When two evaluations disagree, I start with a single frame. I keep the prediction fixed and check which voxels each evaluator actually counts.

## Ten voxels, two scores

In this illustrative binary example, 1 means occupied in the ground truth (GT) and prediction (Pred). In the mask, 1 means the voxel is included in the evaluation.

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| GT | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| Pred | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| Mask | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |

| Evaluation region | True positives | False positives | False negatives | Occupied IoU |
|---|---:|---:|---:|---:|
| Visible voxels 1–6 | 3 | 1 | 0 | **75.0%** |
| All ten voxels | 3 | 2 | 2 | **42.9%** |

Occupied IoU counts correctly predicted occupied voxels divided by all voxels marked occupied by either side. Including voxels 7–10 adds two misses and one false alarm. The numerator stays at 3 while the denominator grows from 4 to 7.

This example isolates one scoring choice. It does not explain the gap in my [STCOcc reproduction discussion](https://github.com/lzzzzzm/STCOcc/issues/17). Semantic mIoU also depends on which classes are averaged.

## What I record before comparing runs

- **Inputs.** Match sample IDs, camera order, time offsets, grid bounds and voxel size. A reference image used for depth and a stored BEV feature provide different kinds of temporal information.
- **Accuracy.** Record the training mask and evaluation mask separately. Check the class mapping, treatment of free space and whether counts are pooled before computing IoU.
- **Speed.** Record the GPU, precision, batch size, warm-up and timing window. Synchronize CUDA at both boundaries and state whether decoding and transfers are included. Report P95 latency alongside FPS.
- **Forecasting.** Compare the same future timestamps and ego-trajectory inputs. Keep the 1 s, 2 s and 3 s scores visible alongside their mean. Label author-reported scores and independent runs separately.

For a visual check, I put ground truth and predictions side by side with the same camera angle, mask and colors. A single frame can reveal a misalignment that is hard to diagnose from a score alone.
