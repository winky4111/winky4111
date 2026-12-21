<p align="right"><a href="https://github.com/winky4111">English</a> &nbsp;|&nbsp; <strong>简体中文</strong></p>

<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/zh-dark.svg">
  <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/zh-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/drive/zh-dark-still.svg">
  <img width="100%" alt="winky4111 · 占据预测与自动驾驶世界模型" src="./assets/drive/zh-light-still.svg">
</picture>

你好，我是 **winky4111**，一名研究生。我的研究方向是**占据预测**和**自动驾驶世界模型**。

一辆公交车挡住了斑马线上的行人。模型能否根据遮挡前的观测，推断行人此刻的位置，并预测接下来几秒内行人可能占据哪些路面区域？

### 技术栈

![Python](./assets/stack/python.svg) ![PyTorch](./assets/stack/pytorch.svg) ![Linux](./assets/stack/linux.svg) ![Docker](./assets/stack/docker.svg)

### 复现实验

**[STCOcc](https://github.com/lzzzzzm/STCOcc)** &nbsp;·&nbsp; 三维占据预测

复现 STCOcc 时，我从数据加载和可见性掩码入手，排查实测 `mIoU` 与论文报告值之间的差距。

<details>
<summary>实验配置与讨论</summary>

我用 `LoadOccGTFromFileCVPR2023` 加载标注，启用了 `ignore_invisible` 和 `load_mask`。实测 mIoU 为 41.9，论文报告值为 44.6。

[查看我向作者提出的问题 →](https://github.com/lzzzzzm/STCOcc/issues/17)

</details>

### 阅读收藏

**[Paper-Notes](https://github.com/winky4111/Paper-Notes)** &nbsp;·&nbsp; 我复刻的 AI 论文解读合集，按会议和研究方向整理。
