[Profile](https://github.com/winky4111) · [中文](./occupancy-papers.zh-CN.md)

# Occupancy prediction | A truck, a car, or empty space?

Imagine a parked car. Model A labels it as a truck. Model B says the space is empty. Both miss the car class, but only B misses the obstacle. That distinction is why I track semantic mIoU, binary occupancy IoU and per-class IoU together when reproducing a model.

## Where does height enter the model?

[BEVDet](https://arxiv.org/abs/2112.11790) separates image encoding, view transformation, bird’s-eye view (BEV) processing and detection. I use that breakdown to read occupancy papers. A detection box can enclose the car. Occupancy prediction has to describe the road, the car body and the air above it in the same vertical column.

[FlashOCC](https://arxiv.org/abs/2311.12058) keeps much of the computation in 2D BEV and rearranges channels into height bins. A roof that extends too high and a gap beneath the car that gets filled in can look identical from above. I would cut a vertical slice through the car to tell them apart.

[DHD](https://arxiv.org/html/2409.07972v1) brings height into the projection step. HeightNet estimates height information and mask-guided sampling separates features at different heights. When I port only the loss terms, I label the comparison accordingly. To isolate the height branch, I would hold the loss fixed and switch that branch on and off.

## Which image evidence supports a voxel?

[ALOcc](https://arxiv.org/html/2411.07725v1) follows features along a camera ray. The visible surface supplies a strong depth cue, while the space behind it is occluded. Adaptive lifting adjusts the distribution of features along depth, with depth denoising during training. The paper also explores semantic prototypes and scene flow. Testing the occupancy branch alone leaves flow quality unresolved.

[CausalOcc](https://openaccess.thecvf.com/content/ICCV2025/papers/Chen_Semantic_Causality-Aware_Vision-Based_3D_Occupancy_Prediction_ICCV_2025_paper.pdf) asks which pixels influence a 3D class response. The authors approximate that influence using gradients of aggregated class features with respect to image features, then supervise the result with 2D semantic labels. The causal question here concerns information flow inside the perception network.

I use two views of the same failure. A side slice reveals a surface misplaced along the ray. A class confusion matrix helps explain a correctly placed surface carrying the wrong label.

## Which features deserve another update?

[ProtoOcc](https://arxiv.org/html/2412.08774v1) combines local voxel features with broader BEV context. Its decoder draws on both scene-specific and cross-scene class prototypes. I would inspect the first frame in which a rare object appears. Does a cross-scene prototype help the model recognize it with little evidence? How often does it trigger a false alarm before the object arrives?

[STCOcc](https://openaccess.thecvf.com/content/CVPR2025/papers/Liao_STCOcc_Sparse_Spatial-Temporal_Cascade_Renovation_for_3D_Occupancy_and_Scene_CVPR_2025_paper.pdf) uses explicit occupancy states to guide sparse updates across scales and time. If a pedestrian disappears at the coarse scale, where can the finer stages recover it?

In [my discussion with the authors](https://github.com/lzzzzzm/STCOcc/issues/17#issuecomment-3201177150), they suggested visualizing camera-masked labels at each scale and comparing checkpoints across epochs. I now count valid and occupied voxels after each downsampling step. This can expose lost supervision, though it cannot establish the cause of a score gap on its own.

## How I read a comparison

| Observation | What I check next | What remains uncertain |
|---|---|---|
| Semantic mIoU rises while occupancy IoU holds steady | Misses, false alarms and confusion among occupied classes | Whether boundaries improved |
| Reference images improve accuracy | Frame count, feature history, depth supervision and inference cost | How much temporal memory contributed |
| Mean FPS is similar | P95 latency, peak memory and timing boundaries | Whether both pipelines meet the same deadline consistently |

I keep predictions paired by voxel. Two runs with the same total error count might disagree on every error. Counting fixes and new mistakes separately tells me what changed. I then check whether a pattern from a short clip holds across validation.

---

[Occupancy world models](./world-models.md) · [Occupancy evaluation](./occupancy-evaluation.md)
