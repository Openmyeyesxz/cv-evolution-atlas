# CV Evolution Atlas · 计算机视觉进化图谱

**[打开交互图谱 ↗](https://cv-evolution-atlas.pages.dev/)**　·　[领域年表](https://cv-evolution-atlas.pages.dev/#timeline/detection)　·　[框架对照](https://cv-evolution-atlas.pages.dev/#compare/yolo/detr)　·　[论文与模型](https://cv-evolution-atlas.pages.dev/#papers)

从一个模型出发，沿着分支找到它借鉴的论文、沿用的模块和后续的改进。CV Atlas 收录 8 个视觉领域、45 条技术路线和 507 项工作。

[![视觉进化树，八个领域从中心向外展开，外圈标出代码与模型权重](images/atlas.png)](https://cv-evolution-atlas.pages.dev/)

## 从一个问题开始

| 想了解什么 | 从哪里看 |
| --- | --- |
| 目标检测为什么会出现不同的技术路线？ | [展开检测分支](https://cv-evolution-atlas.pages.dev/#map/detection)，选一条路线，再到年表查看关键论文。 |
| ViT 和哪些工作有直接联系？ | [聚焦 ViT](https://cv-evolution-atlas.pages.dev/#map/node/vit)，悬停在连线上查看继承、借鉴与改进。 |
| 不同模型怎样融合多尺度特征？ | [查看 BiFPN 谱系](https://cv-evolution-atlas.pages.dev/#modules/bifpn?model=efficientdet&compare=1)，追溯模块来源和采用它的模型。 |
| 视频里的时间信息是怎么建模的？ | [并排看 SlowFast 与 TimeSformer](https://cv-evolution-atlas.pages.dev/#compare/slowfast/timesformer)，展开同一环节，观察两边的数据流。 |

## 沿着连线读网络结构

在 [YOLOv8 与 YOLOv10 的主干对照](https://cv-evolution-atlas.pages.dev/#compare/yolov8/yolov10?layer=0&step=s32.unit)中，两侧都先分流，再拼接。点开左侧的 Bottleneck 或右侧的 CIB，就能同时查看两种内部变换。赭色线标出跨层连接。

[![YOLOv8 和 YOLOv10 的分流、内部变换与特征拼接对照](images/compare.png)](https://cv-evolution-atlas.pages.dev/#compare/yolov8/yolov10?layer=0&step=s32.unit)

用 **Ctrl / ⌘ K** 搜索论文或模块。复制地址栏链接可以分享当前视图，收藏和已读记录保存在当前浏览器中。

## 资料与勘误

论文条目附有原文和可用的项目链接。图中连线表示有资料支持的技术关系，发表顺序本身不代表继承。查看[评测结果](https://cv-evolution-atlas.pages.dev/#bench/detection)时，请留意数据集、模型配置和评价指标。

发现遗漏或有疑问的连线，欢迎[提交 Issue](https://github.com/Openmyeyesxz/cv-evolution-atlas/issues/new)，附上图谱链接、涉及的方法和原文依据。
