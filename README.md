<p align="right"><strong>English</strong> &nbsp;|&nbsp; <a href="https://github.com/winky4111/winky4111/blob/main/README.zh-CN.md">简体中文</a></p>

<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/en-dark.svg">
  <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/en-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/drive/en-dark-still.svg">
  <img width="100%" alt="winky4111 · Occupancy Prediction and World Models for Autonomous Driving" src="./assets/drive/en-light-still.svg">
</picture>

Hi, I’m **winky4111**, a graduate student researching **occupancy prediction** and **world models for autonomous driving**.

Imagine a bus blocking the view of a pedestrian at a crosswalk. Can a model use earlier observations to infer where the pedestrian is now and predict which parts of the road they might occupy over the next few seconds?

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
