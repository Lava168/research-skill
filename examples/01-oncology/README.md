# 肿瘤学智能体的工具选择

Ferber et al. [Development and validation of an autonomous artificial intelligence agent for clinical decision-making in oncology](https://doi.org/10.1038/s43018-025-00991-6). *Nature Cancer* (2025), [Fig. 1](https://www.nature.com/articles/s43018-025-00991-6/figures/1).

**[下载可编辑 PPTX](editable.pptx?raw=true)**　[图版 PDF](input.pdf)　[分区配置](config.json)　[返回首页](../../README.md)

![解构后的完整幻灯片](preview.png)

## 试着改一处

全图包含76 个文本框、124 个矢量形状、16 张图片。点选右上方的工具组，再点一次 `Calculator` 就能改字。在“选择窗格”中展开 `Tool selection`，可以分别找到文本框 `c__text_023_Calculator`、底色 `c__path_0010` 和图标 `c__image_0103_image_50_55`。

![局部对照，改写工具名、切换底色，再单独缩放终端图标。](edit.gif)

动图左侧来自输入 PDF，右侧由修改过的 PPTX 副本逐帧渲染，蓝色选框按对象位置叠加。下载版保留论文中的原文和数值。原图中的渐变箭头已转换为纯色矢量路径。

## 复现

按[运行环境说明](../../references/runtime.md)准备依赖，在仓库根目录执行以下命令。

```bash
python3 scripts/convert.py build \
  --input examples/01-oncology/input.pdf --page 1 \
  --config examples/01-oncology/config.json \
  --work-dir work/01-oncology --output results/01-oncology.pptx --render
```

## 图源与许可

© The Author(s) 2025 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [期刊原图](https://www.nature.com/articles/s43018-025-00991-6/figures/1)

从论文 PDF 中提取图版，裁边并等比缩放，重建文本、路径和图片。渲染时可能出现字体或间距差异。动图另外演示了局部文字、配色或图标尺寸的修改。引用或改编请保留原作者、出处、许可链接及改动说明。
