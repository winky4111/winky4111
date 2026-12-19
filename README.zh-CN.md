<p align="right"><a href="https://github.com/winky4111">English</a> &nbsp;|&nbsp; <strong>简体中文</strong></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/vision-zh-dark.svg">
  <img width="100%" alt="winky4111 · 占据预测与世界模型" src="./assets/vision-zh-light.svg">
</picture>

你好，我是 **winky4111**。我的研究方向是**占据预测**和**世界模型**。

场景中有遮挡时，模型如何判断哪些空间已被占据？当物体移动时，模型能否预测哪些区域将被占据，哪些会空出来？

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
