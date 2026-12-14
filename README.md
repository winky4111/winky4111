<p align="right"><strong>English</strong> &nbsp;|&nbsp; <a href="https://github.com/winky4111/winky4111/blob/main/README.zh-CN.md">简体中文</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/vision-dark.svg">
  <img width="100%" alt="winky4111 · 3D Vision and Occupancy Prediction" src="./assets/vision-light.svg">
</picture>

Hi, I’m **winky4111**. I’m interested in **3D scene understanding**.<br>
How can a model tell empty space from space it can’t see?

### Reproduction Notes

**[STCOcc](https://github.com/lzzzzzm/STCOcc)** &nbsp;·&nbsp; 3D Occupancy Prediction

While reproducing STCOcc, I looked into how data loading and visibility masks affect `mIoU`.

<details>
<summary>Setup and discussion</summary>

I used `LoadOccGTFromFileCVPR2023` with `ignore_invisible` and `load_mask` enabled.
My run reached 41.9 mIoU, compared with 44.6 in the paper.

[Read my question on GitHub →](https://github.com/lzzzzzm/STCOcc/issues/17)

</details>

### Reading List

**[Paper-Notes](https://github.com/winky4111/Paper-Notes)** &nbsp;·&nbsp; A collection of AI paper summaries I bookmarked, organized by conference and research area.
