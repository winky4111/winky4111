<p align="right"><strong>English</strong> &nbsp;|&nbsp; <a href="https://github.com/winky4111/winky4111/blob/main/README.zh-CN.md">简体中文</a></p>

<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/en-dark.svg">
  <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/en-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/drive/en-dark-still.svg">
  <img width="100%" alt="winky4111 · 3D Occupancy Prediction, Efficient 3D Perception and World Models for Autonomous Driving" src="./assets/drive/en-light-still.svg">
</picture>

Hi, I’m **winky4111**, a graduate student working on autonomous driving. I use onboard cameras to study **which parts of the road are clear now and how the scene will change in the next few seconds**.

### Current work

<p><img align="middle" width="32" height="32" src="./assets/focus/0.svg" alt=""> &nbsp; <strong>3D occupancy prediction</strong><br>I compare models on the same drive, viewing each prediction beside the ground truth from a fixed angle. This makes it easier to spot when a pedestrian disappears from a prediction or a parked car blends into the road.</p>

<p><img align="middle" width="32" height="32" src="./assets/focus/1.svg" alt=""> &nbsp; <strong>Efficient 3D perception</strong><br>I build repeatable training, evaluation and timing workflows. Alongside mIoU and FPS, I track how long the slowest frames take and how much GPU memory inference needs at its peak.</p>

<p><img align="middle" width="32" height="32" src="./assets/focus/2.svg" alt=""> &nbsp; <strong>World models for autonomous driving</strong><br>I’m organizing published camera-based forecasts by horizon, starting with 1, 2 and 3 seconds. When the car turns, even parked vehicles move across the image. How can a model tell which objects are actually moving?</p>

### From cameras to a 3D occupancy grid

In earlier work, we combined single-image depth cues with parallax across frames, then fused bird’s-eye features over time to estimate which voxels were occupied and what occupied them.

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/research/drive.webp">
  <img width="100%" alt="A simulated drive above a matching 3D occupancy grid. Orange cars and a coral bus travel along the turquoise road." src="./assets/research/drive.jpg">
</picture>

<sub>Simulation · The driving view and the occupancy grid are rendered from the same 3D scene.</sub>

### Research notes

**[Occupancy prediction · A truck, a car, or empty space?](https://github.com/winky4111/winky4111/blob/main/notes/occupancy-papers.md)**
From FlashOCC to STCOcc, how I separate height, depth and class errors during reproduction.

**[Occupancy world models · Did the parked car move?](https://github.com/winky4111/winky4111/blob/main/notes/world-models.md)**
Reading SparseWorld, SparseWorld-TC and PersistWorld through ego motion, memory and forecasting.

**[Same predictions, different IoU. What changed?](https://github.com/winky4111/winky4111/blob/main/notes/occupancy-evaluation.md)**

A ten-voxel example shows how a visibility mask affects the score. I also share my checklist for comparing accuracy, latency and forecasting horizons.

<details>
<summary>Reproducing STCOcc · 41.9 vs. 44.6 mIoU</summary>

I used `LoadOccGTFromFileCVPR2023` with `ignore_invisible` and `load_mask` enabled. My run reached 41.9 mIoU, compared with 44.6 in the paper. The authors suggested visualizing training labels at each scale to check for excessive loss of valid voxels during downsampling, then comparing checkpoints from different epochs.

[Read the GitHub discussion →](https://github.com/lzzzzzm/STCOcc/issues/17)

</details>

### Tools

![Python](./assets/stack/python.svg) ![PyTorch](./assets/stack/pytorch.svg) ![Linux](./assets/stack/linux.svg) ![Docker](./assets/stack/docker.svg)

### Reading List

**[Paper-Notes](https://github.com/winky4111/Paper-Notes)** &nbsp;·&nbsp; My fork of a collection of AI paper summaries organized by conference and research area.
