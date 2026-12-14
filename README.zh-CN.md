<p align="right"><a href="https://github.com/winky4111">English</a> &nbsp;|&nbsp; <strong>简体中文</strong></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/vision-zh-dark.svg">
  <img width="100%" alt="winky4111 · 三维视觉与占用预测" src="./assets/vision-zh-light.svg">
</picture>

你好，我是 **winky4111**。我对**三维场景理解**感兴趣。<br>
模型怎样区分「这里是空的」和「这里看不见」？

### 复现实验

**[STCOcc](https://github.com/lzzzzzm/STCOcc)** &nbsp;·&nbsp; 三维占用预测

复现 STCOcc 时，我关注数据加载和可见性掩码对 `mIoU` 的影响。

<details>
<summary>实验配置与讨论</summary>

我用 `LoadOccGTFromFileCVPR2023` 加载标注，启用了 `ignore_invisible` 和 `load_mask`。实测 mIoU 为 41.9，论文报告值为 44.6。

[查看我向作者提出的问题 →](https://github.com/lzzzzzm/STCOcc/issues/17)

</details>

### 阅读收藏

**[Paper-Notes](https://github.com/winky4111/Paper-Notes)** &nbsp;·&nbsp; 我收藏的 AI 论文解读合集，按会议和研究方向整理。
