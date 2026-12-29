# CV Evolution Atlas · 计算机视觉进化图谱

[English](README.md) · **简体中文**

[**打开交互图谱 ↗**](https://cv-evolution-atlas.pages.dev/?lang=zh-CN)　·　[领域年表](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#timeline/detection)　·　[框架对照](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#compare/yolo/detr)　·　[论文与模型](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#papers)

目标检测怎样从候选区域走到可学习的查询？特征金字塔为什么会出现在不同模型里？从一篇论文出发，沿连线追溯设计来源，再把两个模型放在一起，逐层查看改动。

图谱覆盖 **8 个领域**和 [45 条技术路线](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#map/routes)，收录 505 篇论文和 2 项软件发布，并整理了 812 条技术关系和 444 个模块节点。

[![八个视觉领域从中心展开，外圈标记代码与权重](images/atlas-zh.png)](https://cv-evolution-atlas.pages.dev/?lang=zh-CN)

## 从一个问题开始

| 想了解什么 | 从哪里看 |
| --- | --- |
| 目标检测经历了哪些关键变化？ | 打开[目标检测年表](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#timeline/detection)，先看主线，再选一条路线，了解每篇论文解决的问题。 |
| 后来的模型借鉴了 ViT 的哪些设计？ | [聚焦 ViT](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#map/node/vit)，悬停在连线上查看具体改动。箭头从技术来源指向使用方。 |
| 多尺度特征融合是怎么演化的？ | [追溯 BiFPN](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#modules/bifpn?model=efficientdet&compare=1)，对照上游结构，再查看采用它的模型。 |
| 视频模型如何处理运动？ | [并排看 SlowFast 与 TimeSformer](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#compare/slowfast/timesformer)，跟随两种架构中的时间信息流。 |

## 并排读两张网络图

在 [YOLOv8 和 YOLOv10 的同尺度主干对照](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#compare/yolov8/yolov10?layer=0&step=s32.unit)里，两边都先按通道分流，再把特征拼回去。点开任一侧的 **Bottleneck** 或 **CIB**，就能同步查看两边的内部变换。赭色线表示绕过中间模块的连接。

[![深色模式下对照 YOLOv8 的 C2f 和 YOLOv10 的 C2fCIB](images/compare-zh.png)](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#compare/yolov8/yolov10?layer=0&step=s32.unit)

## 阅读与分享

- 右上角可切换简体中文与英文，或切换深浅主题。浏览器会记住选择。
- 按 **Ctrl / ⌘ K** 查找论文、模块、作者或路线。复制地址栏链接可以分享当前展开的层级。
- 年表按发表时间排列，技术关系图中的虚线表示对照。[评测记录](https://cv-evolution-atlas.pages.dev/?lang=zh-CN#bench/detection)附有论文出处和对应的评测条件。
- 收藏与已读记录保存在当前浏览器中。

## 补充与勘误

发现缺少的论文或需要修正的连线，欢迎[提交 Issue](https://github.com/Openmyeyesxz/cv-evolution-atlas/issues/new)。请附上图谱链接、涉及的方法，以及可供核对的论文小节、图号或实现。
