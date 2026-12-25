# SPARK 的分组统计图

Trost et al. [An agentic framework for autonomous scientific discovery in cancer pathology](https://doi.org/10.1038/s41591-026-04357-y). *Nature Medicine* (2026), [Fig. 2](https://www.nature.com/articles/s41591-026-04357-y/figures/2).

**[下载可编辑 PPTX](editable.pptx?raw=true)**　[图版 PDF](input.pdf)　[分区配置](config.json)　[返回首页](../../README.md)

![SPARK 的分组统计图](preview.png)

## 试着改一处

全图包含 273 个文本框、227 个矢量形状、8 张图片。在“选择窗格”中展开 `Ideas by group`，选中 `d__text_187_Use case 1` 更改标签。数字 500 的底色对应 `d__path_0051`，表头 4–5 的底色对应 `d__path_0054`。

下载版保留论文中的原文和数值。图 d 的数字和底色分开保存。图 c 的部分曲线、图 e 的柱形和图 g 的网络在源 PDF 中为位图，可以整体替换。

## 复现

按[运行环境说明](../../references/runtime.md)准备依赖，在仓库根目录执行以下命令。

```bash
python3 scripts/convert.py build \
  --input examples/03-spark/input.pdf --page 1 \
  --config examples/03-spark/config.json \
  --work-dir work/03-spark --output results/03-spark.pptx --render
```

## 图源与许可

© The Author(s) 2026 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [期刊原图](https://www.nature.com/articles/s41591-026-04357-y/figures/2)

从论文 PDF 中提取图版，裁边并等比缩放，重建文本、路径和图片。渲染时可能出现字体或间距差异。引用或改编请保留原作者、出处、许可链接及改动说明。
