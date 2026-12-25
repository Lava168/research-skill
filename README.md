# 科研插图解构 · 可编辑论文案例

把论文插图拆成能单独修改的文字、矢量形状和图片。前 3 例展示论文原图和编辑后的 PowerPoint 局部。**下载的 PPT 每份只有一页，保留原图文字，不含演示选框和额外说明。**

[查看 3 个 MaxGraph 流程图案例](#maxgraph-流程图案例)

## 01　肿瘤学智能体的工具选择

Ferber et al. · *Nature Cancer* (2025) · [Fig. 1](https://www.nature.com/articles/s43018-025-00991-6/figures/1)

![肿瘤学智能体的工具选择，改写工具名、切换底色，再单独缩放终端图标。](examples/01-oncology/edit.gif)

76 个文本框、124 个矢量形状、16 张图片。改写工具名、切换底色，再单独缩放终端图标。

**[下载 PPTX](examples/01-oncology/editable.pptx?raw=true)**　[查看全图](examples/01-oncology/preview.png)　[输入 PDF](examples/01-oncology/input.pdf)　[解构步骤](examples/01-oncology/)

## 02　OpenScientist 的验证流程

Roberts et al. · *Nature Medicine* (2026) · [Extended Data Fig. 3](https://www.nature.com/articles/s41591-026-04808-6/figures/8)

![OpenScientist 的验证流程，把 Output 改为“验证结果”，再分别调整背景和对勾的颜色。](examples/02-openscientist/edit.gif)

95 个文本框、139 个矢量形状。把 Output 改为“验证结果”，再分别调整背景和对勾的颜色。

**[下载 PPTX](examples/02-openscientist/editable.pptx?raw=true)**　[查看全图](examples/02-openscientist/preview.png)　[输入 PDF](examples/02-openscientist/input.pdf)　[解构步骤](examples/02-openscientist/)

## 03　SPARK 的分组统计图

Trost et al. · *Nature Medicine* (2026) · [Fig. 2](https://www.nature.com/articles/s41591-026-04357-y/figures/2)

![SPARK 的分组统计图，换掉两组标签，分别给总数和表头着色，保留原始数值。](examples/03-spark/edit.gif)

273 个文本框、227 个矢量形状、8 张图片。换掉两组标签，分别给总数和表头着色，保留原始数值。

**[下载 PPTX](examples/03-spark/editable.pptx?raw=true)**　[查看全图](examples/03-spark/preview.png)　[输入 PDF](examples/03-spark/input.pdf)　[解构步骤](examples/03-spark/)

在 PowerPoint 的“选择窗格”中展开分组，或先点选一组，再点组内的文字、形状或图片。SPARK 图中的部分曲线、柱形和网络在原 PDF 里是位图，可作为图片替换。

## MaxGraph 流程图案例

每个案例附一段编辑前后对照、一份 PDF 和可在 MaxGraph 打开的 `.maxflow` 工程。图像位置用自绘矢量示意，原论文插图可从来源链接查看。标题、标注和表格统一使用 Arial。

### 04　Flow4DGS-SLAM · 动静态重建

Wang and Lee · *CVPR* (2026) · [Fig. 2](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Flow4DGS-SLAM_Optical_Flow-Guided_4D_Gaussian_Splatting_SLAM_CVPR_2026_paper.pdf)

![Flow4DGS-SLAM · 动静态重建的编辑前后局部对照](examples/04-flow4dgs-maxgraph/edit.gif)

把动态表达分区换成更短的标题并改用蓝色边框。分区内的示意、曲线和连线保持原位。

**[查看案例 PDF](examples/04-flow4dgs-maxgraph/case.pdf)**　[下载 MaxGraph 工程](examples/04-flow4dgs-maxgraph/editable.maxflow?raw=true)　[案例说明](examples/04-flow4dgs-maxgraph/)

### 05　RadFabric · 影像 Agent 协作

Chen et al. · *npj Digital Medicine* (2026) · [Fig. 1](https://www.nature.com/articles/s41746-026-02994-8/figures/1)

![RadFabric · 影像 Agent 协作的编辑前后局部对照](examples/05-radfabric-maxgraph/edit.gif)

把推理模块的名称和底色改为证据整合，并突出通往最终输出的箭头。

**[查看案例 PDF](examples/05-radfabric-maxgraph/case.pdf)**　[下载 MaxGraph 工程](examples/05-radfabric-maxgraph/editable.maxflow?raw=true)　[案例说明](examples/05-radfabric-maxgraph/)

### 06　SPARK · 病理科研工作流

Trost et al. · *Nature Medicine* (2026) · [Fig. 1](https://www.nature.com/articles/s41591-026-04357-y/figures/1)

![SPARK · 病理科研工作流的编辑前后局部对照](examples/06-spark-maxgraph/edit.gif)

将队列数表头缩短并单独改色。表格中三个研究场景的数值仍来自论文原图。

**[查看案例 PDF](examples/06-spark-maxgraph/case.pdf)**　[下载 MaxGraph 工程](examples/06-spark-maxgraph/editable.maxflow?raw=true)　[案例说明](examples/06-spark-maxgraph/)

## 图源与许可

前 3 个 PowerPoint 案例的插图由各论文作者以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可发布。原图链接见各例标题下方，完整署名和改动说明见各示例目录与 PPT 备注。图版已裁边、等比缩放并重建，第一例将渐变箭头转成纯色路径。动图用修改前后的实际渲染结果制作，蓝色选框仅用于标示编辑位置。

## 运行条件

转换需要 Python 及 [requirements.txt](requirements.txt) 中的库、Node.js、运行时提供的 `@oai/artifact-tool`、`@napi-rs/canvas` 和 Presentations 校验工具。仓库未分发这些运行时组件。单独安装 Python 依赖无法完成整条转换流程。添加 `--render` 时还需安装 LibreOffice。

在具备上述组件的环境中，按[运行环境说明](references/runtime.md)指定组件路径，再从仓库根目录运行以下命令。

```bash
python3 scripts/convert.py doctor
python3 scripts/convert.py inspect \
  --input examples/01-oncology/input.pdf --page 1 \
  --work-dir work/inspect-01
python3 scripts/convert.py build \
  --input examples/01-oncology/input.pdf --page 1 \
  --config examples/01-oncology/config.json \
  --work-dir work/build-01 --output results/oncology.pptx --render
```

在 `work/build-01/preview.png` 中检查文字与图片是否对齐。重跑时使用新的工作目录和输出名。每次调用转换一页，大小不同的原图可分别输出，保留各自的宽高比。

## 适用范围

- **纯位图与轮廓字**　PDF 内若只有一张截图，脚本只能提取这张图片。转为路径的文字仍是矢量轮廓。需要可输入的文字时须另行识别和重建。
- **统计图**　可修改颜色和形状。原始数据表与公式需要从数据源获取。
- **字体和透明效果**　文本字号取最近的半磅，源字号保存在对象索引中。复杂渐变、遮罩和透明叠加需要检查提取报告和渲染图。
- **原图尺寸**　页面使用 PDF 的物理尺寸。若只需要论文中的一幅图，请先准备只包含该图且保留文字和矢量路径的 PDF。

更多说明见 [SKILL.md](SKILL.md)、[配置规范](references/configuration.md) 和[重建与检查](references/workflow.md)。

## 测试

```bash
python3 -m unittest discover -s tests -v
```
