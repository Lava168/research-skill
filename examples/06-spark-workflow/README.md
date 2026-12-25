# SPARK · 病理科研工作流

Trost et al. · *Nature Medicine* (2026) · [Fig. 1](https://www.nature.com/articles/s41591-026-04357-y/figures/1)

**[下载 PPTX](editable.pptx?raw=true)**　[查看全图](preview.png)　[输入 PDF](input.pdf)　[矢量 SVG](editable.svg?raw=true)　[分区配置](config.json)

![SPARK · 病理科研工作流的可编辑图版](preview.png)

## 读图顺序

上方并列展示智能体工作流和研究人员的输入。中部串联整张切片、组织分割、区域筛选与单细胞分类。下方单列研究场景和队列数。可与 [案例 03 的分组统计](../03-spark/) 配套阅读。

## 试着改一处

修改队列表头与底色，核对三个研究场景的队列数仍为 18、18 和 1。

![SPARK · 病理科研工作流局部修改前后](edit.gif)

PowerPoint 文件含 113 个文本框、233 个矢量形状、6 张独立图片。在“选择窗格”中展开分组找到 `d__text_089_Patient cohorts`，将文字改为 `Cohort count`。将最右列表头的底色改为浅蓝色。正文数字保留原值。双击病理图区的图片可单独选中对应的图像组件。

动图来自同一份矢量图修改前后的局部渲染。上方整图由本例的 PPTX 渲染得到。可编辑文件保留修改前的内容。文字采用 Arial，缺失的数学符号由兼容字体补齐。

## 复现

按[运行环境说明](../../references/runtime.md)准备依赖。在仓库根目录执行以下命令。输入 PDF 是为本例重绘的单页图版。

```bash
python3 scripts/convert.py build \
  --input examples/06-spark-workflow/input.pdf --page 1 \
  --config examples/06-spark-workflow/config.json \
  --work-dir work/06-spark-workflow --output results/06-spark-workflow.pptx --render
```

## 来源与改动

© The Author(s) 2026 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [论文](https://doi.org/10.1038/s41591-026-04357-y)。裁取原图中的六张病理图像，重新绘制流程、图标和图例，重排队列表。图像为论文示例，未引入新的患者资料。

[返回全部案例](../../README.md)
