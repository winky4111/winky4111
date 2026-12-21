<p align="right"><a href="https://github.com/winky4111">English</a> &nbsp;|&nbsp; <strong>简体中文</strong></p>

<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/zh-dark.svg">
  <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/zh-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/drive/zh-dark-still.svg">
  <img width="100%" alt="winky4111 · 占据预测与自动驾驶世界模型" src="./assets/drive/zh-light-still.svg">
</picture>

你好，我是 **winky4111**，一名研究生。我的研究方向是**占据预测**和**自动驾驶世界模型**。

一辆公交车挡住了斑马线上的行人。模型能否根据遮挡前的观测，推断行人此刻的位置，并预测接下来几秒内行人可能占据哪些路面区域？

### 研究工作 · 三维占据预测

在这项研究中，我们结合单帧图像中的深度线索和连续帧之间的视差，估计物体的远近。随后，我们融合不同时刻的鸟瞰特征，判断三维网格中哪些格子当前被占据，以及占据它们的是车辆、树木还是其他物体。

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/research/drive.webp">
  <img width="100%" alt="上方是模拟驾驶画面，下方是同步的三维占据网格。橙色小汽车和珊瑚色公交车在青色道路上行驶。" src="./assets/research/drive.jpg">
</picture>

<sub>仿真演示 · 上方的驾驶画面和下方的占据网格由同一个三维场景同步渲染。</sub>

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
