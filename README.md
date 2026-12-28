<p align="right"><strong>English</strong> &nbsp;|&nbsp; <a href="https://github.com/winky4111/winky4111/blob/main/README.zh-CN.md">简体中文</a></p>

<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/en-dark.svg">
  <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/en-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/drive/en-dark-still.svg">
  <img width="100%" alt="winky4111 · 3D Occupancy Prediction, Efficient 3D Perception and World Models for Autonomous Driving" src="./assets/drive/en-light-still.svg">
</picture>

Hi, I’m **winky4111**, a graduate student studying how self-driving vehicles can build a 3D picture of their surroundings from cameras in real time.

### Research Interests

<p><img align="middle" width="32" height="32" src="./assets/focus/0.svg" alt=""> &nbsp; <strong>3D Occupancy Prediction</strong><br>When a car blocks part of the road, how can multiple cameras help distinguish free space from areas occupied by vehicles or pedestrians?</p>

<p><img align="middle" width="32" height="32" src="./assets/focus/1.svg" alt=""> &nbsp; <strong>Efficient 3D Perception</strong><br>A moving car needs timely updates. I study how to maintain accurate 3D perception with limited compute and low latency.</p>

<p><img align="middle" width="32" height="32" src="./assets/focus/2.svg" alt=""> &nbsp; <strong>World Models for Autonomous Driving</strong><br>Long-term interest · If a bus hides a pedestrian, can earlier observations help predict where they might reappear in the next few seconds?</p>

### From Cameras to a 3D Occupancy Grid

In earlier work, we combined single-image depth cues with parallax across frames, then fused bird’s-eye features over time to estimate whether each cell was occupied and by what.

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/research/drive.webp">
  <img width="100%" alt="A simulated drive above a matching 3D occupancy grid. Orange cars and a coral bus travel along the turquoise road." src="./assets/research/drive.jpg">
</picture>

<sub>Simulation · The driving view and the occupancy grid are rendered from the same 3D scene.</sub>

### Tech Stack

![Python](./assets/stack/python.svg) ![PyTorch](./assets/stack/pytorch.svg) ![Linux](./assets/stack/linux.svg) ![Docker](./assets/stack/docker.svg)

### Reproduction Notes

**[STCOcc](https://github.com/lzzzzzm/STCOcc)** &nbsp;·&nbsp; 3D Occupancy Prediction

While reproducing STCOcc, I looked into whether data loading and visibility masks could explain the gap between my `mIoU` and the reported result.

<details>
<summary>Setup and discussion</summary>

I used `LoadOccGTFromFileCVPR2023` with `ignore_invisible` and `load_mask` enabled.
My run reached 41.9 mIoU, compared with 44.6 in the paper.

[Read my question on GitHub →](https://github.com/lzzzzzm/STCOcc/issues/17)

</details>

### Reading List

**[Paper-Notes](https://github.com/winky4111/Paper-Notes)** &nbsp;·&nbsp; My fork of a collection of AI paper summaries organized by conference and research area.
