<p align="right"><a href="https://github.com/winky4111">English</a> &nbsp;|&nbsp; <strong>简体中文</strong></p>

<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/zh-dark.svg">
  <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: no-preference)" srcset="./assets/drive/zh-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/drive/zh-dark-still.svg">
  <img width="100%" alt="winky4111 · 三维占据预测、高效三维感知与自动驾驶世界模型" src="./assets/drive/zh-light-still.svg">
</picture>

你好，我是 **winky4111**，一名研究自动驾驶的研究生。我研究如何从车载相机画面判断**哪里可以通行，以及几秒后周围的场景会怎样变化**。

### 近期工作

<p><img align="middle" width="32" height="32" src="./assets/focus/0.svg" alt=""> &nbsp; <strong>三维占据预测</strong><br>我用同一段驾驶序列对比不同模型，把预测与真值放在相同视角下逐帧查看。这样能看出模型在哪一帧漏掉了行人，或把路边的车辆和路面连成了一片。</p>

<p><img align="middle" width="32" height="32" src="./assets/focus/1.svg" alt=""> &nbsp; <strong>高效三维感知</strong><br>我把训练、验证和测速整理成可重复运行的实验。除了 mIoU 和 FPS，我还看最慢的那部分帧需要多久，以及推理时的显存峰值。</p>

<p><img align="middle" width="32" height="32" src="./assets/focus/2.svg" alt=""> &nbsp; <strong>自动驾驶世界模型</strong><br>自车转弯时，停在路边的车也会在画面中移动。模型如何判断哪些车真的在动？我正在整理基于相机的世界模型的公开评测结果，比较它们对未来 1、2、3 秒的预测。</p>

### 从相机画面到三维占据

在此前的研究中，我们结合单帧图像中的深度线索与帧间视差，再融合不同时刻的鸟瞰特征，估计每个体素是否被占据，以及占据它的物体类别。

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/research/drive.webp">
  <img width="100%" alt="上方是模拟驾驶画面，下方是同步的三维占据网格。橙色小汽车和珊瑚色公交车在青色道路上行驶。" src="./assets/research/drive.jpg">
</picture>

<sub>仿真演示 · 上方的驾驶画面和下方的占据网格由同一个三维场景同步渲染。</sub>

### 实验笔记

**[占据预测｜把车认成卡车，和把车认成空气](https://github.com/winky4111/winky4111/blob/main/notes/occupancy-papers.zh-CN.md)**
从 FlashOCC 到 STCOcc，结合复现看高度、深度和类别错误怎样影响评分。

**[占据世界模型｜车转弯时，路边的车动了吗？](https://github.com/winky4111/winky4111/blob/main/notes/world-models.zh-CN.md)**
对照 SparseWorld、SparseWorld-TC 和 PersistWorld，拆开看自车运动、场景记忆和未来预测。

**[同一份预测，为什么会得到不同的 IoU？](https://github.com/winky4111/winky4111/blob/main/notes/occupancy-evaluation.zh-CN.md)**

用 10 个体素说明可见性掩码如何影响评分，附上我在比较精度、延迟和未来预测时使用的核对清单。

<details>
<summary>复现 STCOcc 时的一个问题 · 41.9 与 44.6 mIoU</summary>

我用 `LoadOccGTFromFileCVPR2023` 加载标注，启用了 `ignore_invisible` 和 `load_mask`。实测 mIoU 为 41.9，论文报告值为 44.6。作者建议先把不同尺度的训练标签可视化，检查降采样后是否丢失了过多有效体素，再比较不同轮次的检查点。

[查看 GitHub 讨论 →](https://github.com/lzzzzzm/STCOcc/issues/17)

</details>

### 常用工具

![Python](./assets/stack/python.svg) ![PyTorch](./assets/stack/pytorch.svg) ![Linux](./assets/stack/linux.svg) ![Docker](./assets/stack/docker.svg)

### 阅读收藏

**[Paper-Notes](https://github.com/winky4111/Paper-Notes)** &nbsp;·&nbsp; 我收藏的 AI 论文解读合集（Fork），按会议和研究方向整理。
