<div align="center">
  <p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>
  <p><a href="https://cv-evolution-atlas.pages.dev/?lang=en"><img src="images/cv-atlas-dark.png" width="245" alt="CV Evolution Atlas" /></a></p>
  <p><strong>How computer vision models evolve</strong></p>
  <p>
    <a href="https://cv-evolution-atlas.pages.dev/?lang=en"><strong>Open atlas ↗</strong></a> ·
    <a href="https://cv-evolution-atlas.pages.dev/?lang=en#compare/yolo/detr">Compare</a> ·
    <a href="https://cv-evolution-atlas.pages.dev/?lang=en#papers">Paper library</a>
  </p>
</div>

<p align="center">
  <a href="https://cv-evolution-atlas.pages.dev/?lang=en&amp;theme=dark"><img src="images/atlas-dark.png" width="860" alt="The CV Atlas tree in dark mode. Eight color-coded fields branch into 45 research directions, with a timeline from 2012 to 2026." /></a>
</p>

## Inside the atlas

- **[Browse 45 branches](https://cv-evolution-atlas.pages.dev/?lang=en#map/routes)** across eight fields, with 505 papers and two software releases.
- **[Follow object detection over time](https://cv-evolution-atlas.pages.dev/?lang=en#timeline/detection)** from region proposals to learned object queries.
- **[Trace DETR’s lineage](https://cv-evolution-atlas.pages.dev/?lang=en#map/node/detr)** or explore any of the atlas’s 812 connections. Hover to see what changed. Dashed links mark comparisons.
- **[Inspect BiFPN](https://cv-evolution-atlas.pages.dev/?lang=en#modules/bifpn?model=efficientdet&compare=1)** and see which models use it. Each of the 444 modules has its own history.
- **[Read benchmark results](https://cv-evolution-atlas.pages.dev/?lang=en#bench/detection)** alongside their datasets, metrics and test conditions.

## Compare two architectures

[Open YOLOv8 and YOLOv10 side by side](https://cv-evolution-atlas.pages.dev/?lang=en#compare/yolov8/yolov10?layer=0&step=s32.unit). Both blocks split the input channels. Follow the two paths to see what changes before the features rejoin.

<p align="center">
  <a href="https://cv-evolution-atlas.pages.dev/?lang=en&amp;theme=dark#compare/yolov8/yolov10?layer=0&amp;step=s32.unit"><img src="images/compare.png" width="860" alt="YOLOv8 and YOLOv10 at stride 32. The two diagrams align the Bottleneck and CIB blocks and show their bypass connections." /></a>
</p>

- Select **Bottleneck** or **CIB** to expand both diagrams. Hover over a layer to highlight its counterpart and read the trade-offs.
- Choose either model name to change the pair. Try [SlowFast vs. TimeSformer](https://cv-evolution-atlas.pages.dev/?lang=en#compare/slowfast/timesformer) to compare how two video models capture motion.

## Reading and sharing

- Press <kbd>Ctrl</kbd> + <kbd>K</kbd> or <kbd>⌘</kbd> + <kbd>K</kbd> to find a paper, author, module or branch.
- Choose English or Simplified Chinese and a [light](https://cv-evolution-atlas.pages.dev/?lang=en&theme=light) or [dark](https://cv-evolution-atlas.pages.dev/?lang=en&theme=dark) theme. Your preferences, bookmarks and reading progress stay in your browser.
- Copy the URL to share a diagram at the exact layer you’re viewing.

Found a missing paper or an incorrect connection? [Open an issue](https://github.com/Openmyeyesxz/cv-evolution-atlas/issues/new) with the atlas link and a supporting paper, figure or implementation.
