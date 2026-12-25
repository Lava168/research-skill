# OpenScientist 的验证流程

Roberts et al. [An open agentic AI co-scientist for clinical and biomedical discovery](https://doi.org/10.1038/s41591-026-04808-6). *Nature Medicine* (2026), [Extended Data Fig. 3](https://www.nature.com/articles/s41591-026-04808-6/figures/8).

**[下载可编辑 PPTX](editable.pptx?raw=true)**　[图版 PDF](input.pdf)　[分区配置](config.json)　[返回首页](../../README.md)

![OpenScientist 的验证流程](preview.png)

## 试着改一处

全图包含 95 个文本框、139 个矢量形状。在“选择窗格”中选中 `c__text_033_Output` 即可重命名第三阶段的输出区。面板底色 `c__path_0056` 和绿色圆形 `c__path_0060` 可以分别设置填充色。最下方的表格由线条与文本框组成。

下载版保留论文中的原文和数值。部分字形在字体替换后会有细微差别。

## 复现

按[运行环境说明](../../references/runtime.md)准备依赖，在仓库根目录执行以下命令。

```bash
python3 scripts/convert.py build \
  --input examples/02-openscientist/input.pdf --page 1 \
  --config examples/02-openscientist/config.json \
  --work-dir work/02-openscientist --output results/02-openscientist.pptx --render
```

## 图源与许可

© The Author(s) 2026 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [期刊原图](https://www.nature.com/articles/s41591-026-04808-6/figures/8)

从论文 PDF 中提取图版，裁边并等比缩放，重建文本、路径和图片。渲染时可能出现字体或间距差异。引用或改编请保留原作者、出处、许可链接及改动说明。
