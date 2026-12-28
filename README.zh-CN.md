<p align="right"><a href="https://github.com/winky4111">English</a> &nbsp;|&nbsp; <strong>简体中文</strong></p>

<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/zh-dark.svg">
  <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/zh-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/drive/zh-dark-still.svg">
  <img width="100%" alt="winky4111 · 三维占据预测、高效三维感知与自动驾驶世界模型" src="./assets/drive/zh-light-still.svg">
</picture>

你好，我是 **winky4111**，一名研究生。我研究如何让自动驾驶车辆利用相机图像实时感知周围的三维环境。

### 研究方向

<p><img align="middle" width="32" height="32" src="./assets/focus/0.svg" alt=""> &nbsp; <strong>三维占据预测</strong><br>前车挡住了部分路面。如何从多视角图像判断哪些空间是空的，哪些被车辆或行人占据？</p>

<p><img align="middle" width="32" height="32" src="./assets/focus/1.svg" alt=""> &nbsp; <strong>高效三维感知</strong><br>在车载算力有限的情况下，如何缩短每帧的处理时间，同时保持三维感知的准确性？</p>

<p><img align="middle" width="32" height="32" src="./assets/focus/2.svg" alt=""> &nbsp; <strong>自动驾驶世界模型</strong><br>长期兴趣 · 行人被公交车挡住后，模型能否根据之前的画面，预测行人几秒后可能出现在哪里？</p>

### 从相机到三维占据网格

在此前的研究中，我们利用单帧图像和帧间视差估计深度，再融合不同时刻的鸟瞰特征，判断每个体素是否被占据、被什么物体占据。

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
