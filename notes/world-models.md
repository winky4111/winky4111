[Profile](https://github.com/winky4111) · [中文](./world-models.zh-CN.md)

# Occupancy world models | Did the parked car move?

As the ego vehicle turns left, a parked car drifts from the edge of the image toward the center. Two seconds later its ego-relative position has changed. A correct forecast could reflect memory of the car, accurate ego motion, or a prediction of how the scene changed. How can we separate those abilities?

All scores below are percentages from the papers or the authors’ follow-up evaluations. Differences are in percentage points. My interpretation draws on reproducing occupancy perception models. I have no independent full validation scores for these forecasts.

## Where does SparseWorld spend its queries?

[SparseWorld](https://arxiv.org/html/2510.17482v1) gives sparse queries both spatial and temporal coordinates. Past ego motion helps shape the perception range. Scene and ego states interact during prediction. Multi-frame occupancy labels extend supervision and help assign query times during training. Inference uses the learned allocation.

Table 1 reports 13.20 mIoU. In Table 3, the ablation baseline scores 11.82 and removing state conditioning gives 11.31. The comparison I would cite for that component is **11.82 − 11.31 = 0.51**. Using 13.20 would fold other differences into the estimate. I apply the same rule when transplanting a loss into an occupancy model.

## What does SparseWorld-TC know in advance?

[SparseWorld-TC](https://arxiv.org/html/2511.22039v3) represents occupancy anchors with groups of 3D points and features. Each trajectory waypoint carries a location and a time. The model combines these with sensor features and occupancy representations to forecast the scene along a given route.

Table 3 keeps the 1–3 second horizon fixed while changing the trajectory available to the model.

| Trajectory input | Mean mIoU | Mean IoU |
|---|---:|---:|
| None | 15.44 | 32.19 |
| Predicted | 21.57 | 44.76 |
| Ground truth | 25.60 | 49.02 |

The gaps between predicted and ground-truth trajectories are **4.03** mIoU points and **4.26** IoU points. A planner-driven system needs a separate result with predicted trajectories.

I trace future poses to the model call. An evaluator can use recorded poses to align labels. Feeding those poses into the predictor gives it additional information about the route.

## What does PersistWorld remember?

[PersistWorld](https://arxiv.org/html/2611.30573v1) maintains a scene-aligned 3D grid. At each observation it advances the previous state to the capture time and writes visible evidence. For forecasting it evolves the state and reads occupancy from a query pose. A cell can be updated long after it was last observed.

Section 4.3 compares forecasting with simply transforming the current prediction into the future ego frame. On previously seen, unchanged space, that baseline reaches **68.60 IoU**, only 2.26 points below the full model at **70.86**. In previously unseen space the reported gain is **37.48** points.

A building revealed around a corner may be perfectly stationary. I would keep observation history and change in world coordinates as separate labels.

## Does the ranking survive a change of evaluation?

[The authors’ follow-up](https://github.com/wangzian828/PersistWorld/issues/3) evaluates the same validation scenes using camera-masked voxel metrics and RayIoU without camera-mask cropping. Scores average the 1, 2 and 3 second horizons. RayIoU also averages distance thresholds of 1, 2 and 4 meters.

| Author evaluation | Camera mIoU | Camera IoU | Uncropped RayIoU |
|---|---:|---:|---:|
| PersistWorld | 28.72 | 67.82 | 19.41 |
| PersistWorld, visibility weighted | 27.69 | 57.45 | 25.50 |
| SparseWorld-TC Small | 25.40 | 48.69 | 28.47 |

Camera IoU falls by 10.37 points for the weighted variant while RayIoU rises by 6.09. The metrics change both the region and the matching rule. The [model card](https://huggingface.co/ZiAnwang/PersistWorld/blob/main/visibility-weighted/MODEL_CARD.md) also documents changes to the training schedule, class priors and auxiliary ray loss weight. This comparison cannot isolate visibility weighting alone.

I keep the original TC Small scores of 25.60 / 49.02 separate from the follow-up scores of 25.40 / 48.69. The latter belong in comparisons within that re-evaluation.

## Back at the intersection

My first baseline would warp the current occupancy prediction using ego motion. With the same starting frame, trajectory and visibility rules, I would inspect three places where the full model might improve on it. A parked car tests alignment, a car pulling out tests change, and a building coming into view tests inference about unseen space.

---

[Occupancy prediction](./occupancy-papers.md) · [Occupancy evaluation](./occupancy-evaluation.md)
