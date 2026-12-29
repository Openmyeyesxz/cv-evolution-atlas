# CV Evolution Atlas

**English** · [简体中文](README.zh-CN.md)

[**Explore the atlas ↗**](https://cv-evolution-atlas.pages.dev/?lang=en)　·　[Timeline](https://cv-evolution-atlas.pages.dev/?lang=en#timeline/detection)　·　[Compare models](https://cv-evolution-atlas.pages.dev/?lang=en#compare/yolo/detr)　·　[Paper library](https://cv-evolution-atlas.pages.dev/?lang=en#papers)

How did object detection move from region proposals to learned queries? Why do so many models share a feature pyramid? Follow the papers, inspect the connections, and open two architectures side by side.

The atlas covers **505 papers and 2 software releases** across 8 fields and [45 research branches](https://cv-evolution-atlas.pages.dev/?lang=en#map/routes). It traces 812 relationships and 444 modules.

[![The computer vision tree with eight color-coded fields and rings for code and model weights](images/atlas.png)](https://cv-evolution-atlas.pages.dev/?lang=en)

## Start with a question

| Question | Where to look |
| --- | --- |
| How did object detectors change? | [Open the detection timeline](https://cv-evolution-atlas.pages.dev/?lang=en#timeline/detection). Switch from landmarks to a single branch and follow the problem each paper tackled. |
| What did later models borrow from ViT? | [Focus on ViT](https://cv-evolution-atlas.pages.dev/?lang=en#map/node/vit). Hover over an edge to see what changed. Arrows point from the earlier design to the model that uses it. |
| How did feature pyramids evolve? | [Trace BiFPN](https://cv-evolution-atlas.pages.dev/?lang=en#modules/bifpn?model=efficientdet&compare=1). Inspect its inputs, compare it with a predecessor, and see which models use it. |
| How do video models represent motion? | [Compare SlowFast and TimeSformer](https://cv-evolution-atlas.pages.dev/?lang=en#compare/slowfast/timesformer). Follow time through two different architectures. |

## Read two networks together

[Open YOLOv8 and YOLOv10 at the same feature scale](https://cv-evolution-atlas.pages.dev/?lang=en#compare/yolov8/yolov10?layer=0&step=s32.unit). Both paths split the input channels and concatenate features later. Select **Bottleneck** or **CIB** to expand both diagrams and see where the internal operations differ. The rust-colored lines trace bypass connections.

[![Aligned diagrams of the YOLOv8 C2f block and the YOLOv10 C2fCIB block in dark mode](images/compare.png)](https://cv-evolution-atlas.pages.dev/?lang=en#compare/yolov8/yolov10?layer=0&step=s32.unit)

## Reading and sharing

- Use the controls in the upper right to switch between English and Simplified Chinese or change the color theme. The browser remembers these settings.
- Press **Ctrl / ⌘ K** to find a paper, module, author, or branch. Copy the address to share a diagram at its current level of detail.
- The timeline shows publication order. Dashed lines in the relationship view indicate comparisons. Each [benchmark entry](https://cv-evolution-atlas.pages.dev/?lang=en#bench/detection) links to the paper and its evaluation setup.
- Bookmarks and reading progress stay in your browser.

## Corrections

To suggest a missing paper or flag a connection, [open an issue](https://github.com/Openmyeyesxz/cv-evolution-atlas/issues/new). Include the atlas link, the methods involved, and a paper section, figure, or implementation that supports the change.
