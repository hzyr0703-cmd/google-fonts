# google-fonts

> 用 Google Fonts 官方目录筛选、搭配和接入字体，查询简繁中文覆盖、字重、斜体、可变轴和 google/fonts 字体源文件，适用于网页排版、中英混排及本地托管。

## 目录

| 路径 | 内容 |
|---|---|
| `SKILL.md` | 用法：按技能目录读 TSV 索引、中英混排回退建议、CSS 接入 |
| `references/fonts.tsv` | 本地索引，每行一个字体家族：`family` `category` `subsets` `styles` `axes` `directory` `files` `license_file` |

## 用法示例

```powershell
$fonts = Import-Csv -Encoding utf8 -Delimiter "`t" ./references/fonts.tsv
$fonts | Where-Object { ($_.subsets -split ',') -contains 'chinese-simplified' } |
    Select-Object family,category,styles,axes,directory
```

## 数据来源

Google Fonts 官方 metadata 与 [google/fonts](https://github.com/google/fonts) 仓库；各字体许可以 `license_file` 为准。
