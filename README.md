# 浙江大学信电学院本科“文献综述 + 开题报告 + 外文翻译”LaTeX 模板（2026 Word 对照版）

本分支从 2025 版模板派生，按 2026 年提供的信电学院《本科生毕业论文（设计）文献综述和开题报告》Word 模板校准。编译后的示例可直接[查看 PDF](main.pdf)。

## 修改与编译

在 `main.tex` 开头填写姓名、学号、导师、年级、专业、学院、课题名和落款日期。正文按部分保存在 `contents/`。外文原文可在 `contents/04_TransOriginal.tex` 修改 `\OriginalFile`，首页与章节标题同页，后续页自动续排。

本地安装 TeX Live 后，在仓库根目录运行以下命令。latexmk 会调用 XeLaTeX 和 BibTeX，更新目录、交叉引用和分章参考文献。

```sh
latexmk -xelatex main.tex
```

在 Overleaf 中选择 XeLaTeX。中文正文优先使用仿宋 FangSong。macOS 上会读取已安装的 Microsoft Word 字体，在其他环境也可将有使用权限的字体放在 `assets/fonts/Fangsong.ttf`。缺少仿宋时自动使用仓库自带的华文仿宋，此时字形会有差异。西文正文使用 Times New Roman。

## 与 Word 的对照结果

本仓库示例和 Word 导出件各 19 页。按 PDF 物理页序，任务要求、目录、文献综述、开题报告、外文翻译、外文原文和考核表依次从第 3、5、7、11、15、17、19 页开始。更换正文后，模板继续按照实际篇幅从右页开始各部分。

在 macOS、TeX Live 2026 下编译，再用 Poppler 26.04.0 将两份 PDF 以 300 dpi 渲染为 RGB 图像。与去除浮动注释框的 Word 导出件比较，封面校名题字、校徽、“文献综述和开题报告”副标题三个区域均为零差异像素。考核表上边线距纸面上缘约 547.87 bp。页面样例、部分字距及边线仍有差异。

## 鸣谢
感谢前辈的仓库[ISEE_LaTeX_3in1](https://github.com/SuperbRa1n/ISEE_LaTeX_3in1)对我进行标题和目录格式的修改提供了参考和启发。

## 仓库结构
- `main.tex`：入口文件，填写学生/导师信息并按顺序引入各章节。
- `isee3in1.cls`：版式与字体定义。
- `contents/`：正文拆分文件  
  - `00_Info.tex`：开题要求填写页  
  - `01_Review.tex`：文献综述  
  - `02_Report.tex`：开题报告  
  - `03_Translate.tex`：外文翻译  
  - `04_TransOriginal.tex`：外文原文  
  - `05_Eval.tex`：成绩评定页
- `refs/01_Review.bib`, `refs/02_Report.bib`：各章节 BibTeX 参考文献。
- `figs/`：正文插图（示例在 `figs/01/`）。
- `assets/figs/`：封面图片与校徽；`assets/fonts/`：内置 SimSun、SimHei、STFangsong。

## 许可证
本项目基于 GPL-3.0 许可，详见 `LICENSE`。
