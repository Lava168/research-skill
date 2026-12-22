# PDF 科研图转可编辑 PowerPoint

把一页 PDF 拆成与原页同尺寸的 PowerPoint。可选中的文字会转成文本框，矢量线条、箭头和色块会转成可编辑形状，照片会单独嵌入。可按区域命名和分组，方便把某个面板复制到汇报中。

**先试用**　[下载流程图 PPTX](examples/01-workflow/editable.pptx?raw=true) · [查看原始 PDF](examples/01-workflow/input.pdf) · [查看分组配置](examples/01-workflow/config.json)

![横版工作流示例](examples/01-workflow/preview.png)

## 三个可复现示例

所有示例均使用自制图形或模拟数据。每个目录均包含输入 PDF、配置、可编辑 PPTX 和渲染预览。下载成品只需支持 PPTX 的演示软件。

| 示例 | 可尝试的编辑 | 文件 |
| --- | --- | --- |
| [01 横版流程图](examples/01-workflow) | 改写步骤名称，调整反馈回路的颜色。包含 11 个文本框与 17 个矢量对象。 | [PDF](examples/01-workflow/input.pdf) · [PPTX](examples/01-workflow/editable.pptx?raw=true) |
| [02 竖版曲线与热图](examples/02-portrait) | 调整采样点、曲线或任一热图色块。包含 15 个文本框与 79 个矢量对象。 | [PDF](examples/02-portrait/input.pdf) · [PPTX](examples/02-portrait/editable.pptx?raw=true) |
| [03 图片与轨迹](examples/03-mixed) | 单独替换一帧图片，保留标记圈、帧名和轨迹。包含 3 张独立图片、6 个文本框与 7 个矢量对象。 | [PDF](examples/03-mixed/input.pdf) · [PPTX](examples/03-mixed/editable.pptx?raw=true) |

<img src="examples/02-portrait/preview.png" width="31%" alt="竖版热图和曲线"> <img src="examples/03-mixed/preview.png" width="65%" alt="独立图片和轨迹">

在 PowerPoint 中先点选一组，再点击组内的元素。也可以在“选择窗格”展开分组，或使用“取消组合”。修改矢量轮廓时，使用“编辑顶点”。

## 运行条件

转换需要 Python 及 [requirements.txt](requirements.txt) 中的库、Node.js、运行时提供的 `@oai/artifact-tool`、`@napi-rs/canvas` 和 Presentations 校验工具。仓库未分发这些运行时组件。单独安装 Python 依赖无法完成整条转换流程。添加 `--render` 时还需安装 LibreOffice。

在具备上述组件的环境中，按[运行环境说明](references/runtime.md)指定组件路径，再从仓库根目录运行以下命令。

```bash
python3 scripts/convert.py doctor
python3 scripts/convert.py inspect \
  --input examples/01-workflow/input.pdf --page 1 \
  --work-dir work/inspect-01
python3 scripts/convert.py build \
  --input examples/01-workflow/input.pdf --page 1 \
  --config examples/01-workflow/config.json \
  --work-dir work/build-01 --output results/workflow.pptx --render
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
