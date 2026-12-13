# 文献组会 PPT · journal-club-ppt

把论文 PDF 交给支持本地 Skill 的 AI 助手，生成可编辑的中文组会 PPT 和逐页讲稿。内置 48 种蓝白版式，按论文内容选用。同一张原表分几次讲，每次都保留全表，只移动红框。

**[下载完整版 journal-club-ppt.zip](https://github.com/kkxtlal-crypto/journal-club-ppt/releases/latest/download/journal-club-ppt.zip)**　·　[快速上手](#第一次用)　·　[查看发布说明](https://github.com/kkxtlal-crypto/journal-club-ppt/releases/latest)

## 第一次用

1. 点击上方的完整版下载链接，解压后保留整个 `journal-club-ppt` 文件夹。里面有 `SKILL.md`、`scripts`、`references`、`assets` 等文件和目录。
2. 用支持读取本地文件和运行脚本的 AI 助手打开该文件夹，发送下面这句话。

   > 请阅读这个文件夹中的 SKILL.md，检查脚本和依赖，帮我把 journal-club-ppt 安装为个人 Skill。在安装目录运行 python scripts/run.py --check，告诉我检查结果。

3. 新开一个任务，上传论文 PDF，按需要附上补充材料和校徽。

   > 请用 journal-club-ppt 帮我做一份文献组会汇报 PPT。

默认中文、约 20 分钟。你可以告诉助手准备讲多久、是否读补充材料、是否加校徽。想换一种讲法，也可以直接说“我只有 10 分钟，重点讲方法和主要结果，其他图表放备查页”。

## 汇报里有什么

- **按研究设计整理方法。** 随机试验讲分组和干预，队列研究讲暴露与结局，混合方法研究会分别梳理调查和访谈发现。
- **保留完整原图原表。** 从论文提取原图，保留表头、脚注、图例和分面。可在 PowerPoint 里移动红框，修改右侧文字。原图表保持截图形式。
- **按内容选页。** 48 种版式包括双语封面、章节过渡、背景、方法、结果、结论与讨论等。可自定义汇报人、单位和校徽。
- **逐页讲稿和检查。** 在 PowerPoint 备注区查看讲稿，对照原文核对关键数字和图表。安装兼容的演示软件后可渲染预览。

## 运行环境

需要 Python 3.11 或更高版本。Windows x64 推荐 CPython 3.12，完整版含 12 个离线依赖包。Python 解释器、AI 助手和演示软件需自行准备。

在 Skill 根目录运行以下命令，检查本机依赖。

```sh
python scripts/run.py --check
```

其他平台如缺少兼容依赖，确认允许联网后可运行 `python scripts/run.py --allow-install --check`。渲染需要 PowerPoint、兼容的 WPS 或 LibreOffice。详见包内 assets/runtime/README.md。


## 包内文件

在 assets/previews 下查看四张模板总览图，直接打开 assets/journal-club-template.pptx 即可浏览 48 页模板。

第三方资料和许可说明随包保留，见 references/bundled/NOTICE.md 和 scripts/vendor/ppt_master/NOTICE.md。
