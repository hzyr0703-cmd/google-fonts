---
name: google-fonts
description: 用 Google Fonts 官方目录筛选、搭配和接入字体，查询简繁中文覆盖、字重、斜体、可变轴和 google/fonts 字体源文件，适用于网页排版、中英混排及本地托管。
---

# Google Fonts

按需检索 [本地索引](references/fonts.tsv)。每行一个字体家族。`styles` 中的 `i` 表示斜体，`axes` 记录最小值、默认值和最大值。`subsets` 标记字集。

在技能目录用 PowerShell 筛选简体中文字体，或将条件换成 `$_.family -eq 'Inter'` 等精确查询。

```powershell
$fonts = Import-Csv -Encoding utf8 -Delimiter "`t" ./references/fonts.tsv
$fonts | Where-Object { ($_.subsets -split ',') -contains 'chinese-simplified' } |
    Select-Object family,category,styles,axes,directory
```

简体和繁体分别查 `chinese-simplified` 和 `chinese-traditional`。中英混排时检查实际文案的生僻字和标点，给出中文回退字体及通用字体族。

网页使用 CSS2 时按实际字重构造请求，族名空格写作 `+`。例如 `https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;700&display=swap`。避免传入私有文案。

自托管时用 `directory` 定位仓库目录，按 `files` 选字体并核对同目录的 `license_file`。保留许可。空字段需回到官方目录确认。索引中的路径相对于下方固定版本。

检查实际交付环境的字体加载、字重和回退。索引仅记录目录信息，字体文件按项目需要获取。

来源为 [Google Fonts 元数据](https://fonts.google.com/metadata/fonts) 和 [google/fonts 文件树](https://github.com/google/fonts/tree/99c71a05dd6b9e1224bd42d3ecef52ad91f72f65)。
