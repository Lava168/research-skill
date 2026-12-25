# Flow4DGS-SLAM · 动静态重建

Wang and Lee · *CVPR* (2026) · [Fig. 2](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Flow4DGS-SLAM_Optical_Flow-Guided_4D_Gaussian_Splatting_SLAM_CVPR_2026_paper.pdf)

**[下载 PPTX](editable.pptx?raw=true)**　[查看全图](preview.png)　[输入 PDF](input.pdf)　[矢量 SVG](editable.svg?raw=true)　[分区配置](config.json)

![Flow4DGS-SLAM · 动静态重建的可编辑图版](preview.png)

## 读图顺序

输入与先验放在左侧，动态表示和静态跟踪分别占据中间的上下两行。右侧交代跨帧传播和新高斯的插入。粗蓝箭头标记模块间的主路径，细箭头保留局部步骤。

## 试着改一处

修改动态分区的标题和边框，保持曲线与相邻分区的位置。

![Flow4DGS-SLAM · 动静态重建局部修改前后](edit.gif)

PowerPoint 文件含 137 个文本框、457 个矢量形状。在“选择窗格”中展开分组找到 `d__text_004_Hybrid Dynamic Gaussians`，将文字改为 `Dynamic Gaussian Model`。将该分区的外框改成蓝色并加粗。在选择窗格中单独选中外框，避免移动里面的图形。

动图来自同一份矢量图修改前后的局部渲染。上方整图由本例的 PPTX 渲染得到。可编辑文件保留修改前的内容。文字采用 Arial，缺失的数学符号由兼容字体补齐。

## 复现

按[运行环境说明](../../references/runtime.md)准备依赖。在仓库根目录执行以下命令。输入 PDF 是为本例重绘的单页图版。

```bash
python3 scripts/convert.py build \
  --input examples/04-flow4dgs/input.pdf --page 1 \
  --config examples/04-flow4dgs/config.json \
  --work-dir work/04-flow4dgs --output results/04-flow4dgs.pptx --render
```

## 来源与改动

本例参考论文的方法结构重新绘制。人物、房间、深度与掩膜均为本例绘制的示意，不能用作算法输出或性能证据。高斯渐变由同心矢量椭圆构成。

[返回全部案例](../../README.md)
