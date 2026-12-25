# RadFabric · 影像智能体协作

Chen et al. · *npj Digital Medicine* (2026) · [论文与原图](https://www.nature.com/articles/s41746-026-02994-8/figures/1)

**[下载 PPTX](editable.pptx?raw=true)**　[查看全图](preview.png)　[输入 PDF](input.pdf)　[矢量 SVG](editable.svg?raw=true)　[分区配置](config.json)

![RadFabric · 影像智能体协作的可编辑图版](preview.png)

## 读图顺序

四列依次放置任务、专业工具、可核对的证据和输出。分类与分割结果先按位置合并，再与报告送入推理模块。绿线连接奖励计算，橙色虚线标出训练反馈。

## 试着改一处

修改推理模块的名称和底色，加粗指向结果的箭头。

![RadFabric · 影像智能体协作局部修改前后](edit.gif)

PowerPoint 文件含 20 个文本框、98 个矢量形状。在“选择窗格”中展开分组找到 `d__text_016_Reasoning Agent`，将文字改为 `Evidence synthesis`。选中同一模块的浅黄底框，将填充改为浅蓝色。再调整连接下方结果框的箭头，保留右侧反馈线。

动图来自同一份矢量图修改前后的局部渲染。上方整图由本例的 PPTX 渲染得到。可编辑文件保留修改前的内容。文字采用 Arial，缺失的数学符号由兼容字体补齐。

## 复现

按[运行环境说明](../../references/runtime.md)准备依赖。在仓库根目录执行以下命令。输入 PDF 是为本例重绘的单页图版。

```bash
python3 scripts/convert.py build \
  --input examples/05-radfabric/input.pdf --page 1 \
  --config examples/05-radfabric/config.json \
  --work-dir work/05-radfabric --output results/05-radfabric.pptx --render
```

## 来源与改动

论文标注 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)。本例根据方法描述独立绘制，采用四列布局与自绘图标，未使用论文原图、胸片或热图。

[返回全部案例](../../README.md)
