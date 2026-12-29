<div align="center">
  <p><a href="README.md">English</a> · <strong>简体中文</strong></p>
  <p><a href="https://cv-evolution-atlas.pages.dev/?lang=zh-CN"><img src="images/cv-atlas-dark.png" width="245" alt="CV Evolution Atlas 计算机视觉进化图谱" /></a></p>
  <p><strong>从论文到模型，追溯计算机视觉的演变</strong></p>
  <p>
    <a href="https://cv-evolution-atlas.pages.dev/?lang=zh-CN"><strong>打开图谱 ↗</strong></a> ·
    <a href="https://cv-evolution-atlas.pages.dev/?lang=zh-CN#compare/yolo/detr">框架对照</a> ·
    <a href="https://cv-evolution-atlas.pages.dev/?lang=zh-CN#papers">论文库</a>
  </p>
</div>

<p align="center">
  <a href="https://cv-evolution-atlas.pages.dev/?lang=zh-CN&amp;theme=dark"><img src="images/atlas-dark-zh.png" width="860" alt="深色模式下的计算机视觉进化树。八个色系对应八个领域，向外展开为 45 条技术路线，下方是 2012 至 2026 年的时间刻度。" /></a>
</p>

## 从哪里开始

- **[展开 45 条技术路线](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#map/routes)**，浏览 8 个领域的 505 篇论文和 2 项软件发布。
- **[沿着目标检测年表](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#timeline/detection)**，从候选区域一路读到目标查询，了解每次改进解决了什么问题。
- **[追溯 DETR 的谱系](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#map/node/detr)**，悬停在连线上查看设计的沿用与改动。全图整理了 812 条关系，虚线表示对照。
- **[拆开 BiFPN](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#modules/bifpn?model=efficientdet&compare=1)**，查看它的来源和采用它的模型。图谱收录的 444 个模块都可独立查看。
- **[核对评测结果](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#bench/detection)**，查看数据集、指标和测试条件，再回到论文原文查证。

## 并排看两个模型

[打开 YOLOv8 和 YOLOv10 的同层对照](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#compare/yolov8/yolov10?layer=0&step=s32.unit)。两边都先按通道分流，最后再把特征拼接起来。中间的计算有什么不同？

<p align="center">
  <a href="https://cv-evolution-atlas.pages.dev/?lang=zh-CN&amp;theme=dark#compare/yolov8/yolov10?layer=0&amp;step=s32.unit"><img src="images/compare-zh.png" width="860" alt="YOLOv8 与 YOLOv10 在步幅 32 处的对照。两图对齐展示 Bottleneck 和 CIB，赭色线表示旁路连接。" /></a>
</p>

- 点击 **Bottleneck** 或 **CIB**，两张图会同步展开。悬停在一层上，另一侧的对应层会一起高亮，并显示设计差异与取舍。
- 点击任一模型名即可更换对照对象。也可以试试 [SlowFast 与 TimeSformer](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#compare/slowfast/timesformer)，看两种视频模型如何捕捉运动。

## 阅读与分享

- 按 <kbd>Ctrl</kbd> + <kbd>K</kbd> 或 <kbd>⌘</kbd> + <kbd>K</kbd> 搜索论文、作者、模块或技术路线。
- 右上角可以切换中英文和[浅色](https://cv-evolution-atlas.pages.dev/?lang=zh-CN&theme=light)或[深色](https://cv-evolution-atlas.pages.dev/?lang=zh-CN&theme=dark)主题。偏好设置、收藏和阅读进度都保存在当前浏览器中。
- 复制地址栏链接即可分享当前视图，包括已经展开的层级。

发现缺少的论文或需要修正的连线，欢迎[提交 Issue](https://github.com/Openmyeyesxz/cv-evolution-atlas/issues/new)。请附上图谱链接和可供核对的论文、图号或实现。
