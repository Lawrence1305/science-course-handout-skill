# LaTeX Style Guide

## Compilation engine

Use **XeLaTeX** as the default compiler. The handout contains Chinese and English mixed content, so XeLaTeX is required for reliable font support.

## Document class

```latex
\documentclass[12pt,a4paper]{ctexbook}
```

For shorter booklets, `ctexart` may be used, but the default should be `ctexbook` because the handout is chapter-based.

## Font requirements

Use Microsoft YaHei as the main Chinese font.

```latex
\setCJKmainfont{Microsoft YaHei}
\setCJKsansfont{Microsoft YaHei}
\setCJKmonofont{Microsoft YaHei}
```

If Microsoft YaHei is not available on the compiling machine, provide fallback instructions.

## Font size

Use 12pt as the base font size.

## Line spacing

Use one-and-a-half line spacing:

```latex
\usepackage{setspace}
\onehalfspacing
```

## Required packages

```latex
\usepackage{geometry}
\usepackage{setspace}
\usepackage{amsmath, amssymb, amsfonts}
\usepackage{mathtools}
\usepackage{physics}
\usepackage{siunitx}
\usepackage{graphicx}
\usepackage{xcolor}
\usepackage{tcolorbox}
\usepackage{enumitem}
\usepackage{booktabs}
\usepackage{array}
\usepackage{multicol}
\usepackage{hyperref}
\usepackage{fancyhdr}
\usepackage{titlesec}
\usepackage{ifthen}
```

## 图像绘制工具选择

根据图像类型选择最合适的绘制工具：

- **几何图像**（如三角形、四边形、圆、平面几何构造、立体几何、坐标几何图形）：优先使用 **GeoGebra** 绘制，导出为 PDF 或 TikZ 代码，再通过 `\includegraphics` 或 `\input` 引入 LaTeX。
- **函数图像**（如一次函数、二次函数、三角函数、指数对数函数、导数图像）：优先使用 **Python**（matplotlib）绘制，导出为 PDF 或 PNG，再通过 `\includegraphics` 引入 LaTeX。Python 在函数曲线精度、坐标轴控制、多图叠加方面优于纯 LaTeX 方案。
- **流程图**（如知识结构图、实验步骤图、概念关系图、思维导图）：优先使用 **TikZ** 直接在 LaTeX 中绘制，利用其 `positioning`、`shapes.geometric`、`arrows.meta` 等库实现精确布局。

### 外部图像文件管理

所有 GeoGebra 或 Python 生成的图像文件统一存放在 `figures/` 目录下，命名规则：`{章节编号}-{描述}.pdf`（如 `03-quadratic-graph.pdf`、`05-force-diagram.pdf`）。

### LaTeX 绘图宏包（流程图 + 特殊学科用）

```latex
\usepackage{tikz}
\usepackage{pgfplots}
\pgfplotsset{compat=1.18}
\usetikzlibrary{arrows.meta, calc, angles, quotes, intersections, decorations.pathreplacing, positioning, shapes.geometric}
```

TikZ 主要用于流程图和需要在 LaTeX 中精确控制标注的图表。pgfplots 保留作为函数图像的备选方案（当 Python 不可用时）。

For physics:

```latex
\usepackage{circuitikz}
```

For chemistry:

```latex
\usepackage{chemfig}
\usepackage[version=4]{mhchem}
```

For biology diagrams, use TikZ or external tools as appropriate.

## Page layout

```latex
\geometry{
  a4paper,
  left=2.2cm,
  right=2.2cm,
  top=2.2cm,
  bottom=2.2cm
}
```

## Visual style

Use clean educational boxes:

- Learning objectives box
- Key idea box
- Worked example box
- Practice box
- Exam tip box
- Common mistake box
- Success criteria box
- Homework box

## Mathematical formatting

Use standard LaTeX math notation. For generated Markdown explanations outside LaTeX, all math must be written using double-dollar math delimiters only. Inside LaTeX source files, use normal LaTeX math syntax.

## Diagrams

When a question needs a graph, geometric diagram, circuit, experimental setup, or visual model, choose the tool according to the image type:

- **几何图像（几何图形、坐标几何、立体几何）**：使用 GeoGebra 绘制，导出 PDF 引入。
- **函数图像（函数曲线、导数图、数据分析图）**：使用 Python（matplotlib）绘制，导出 PDF 引入。
- **流程图（知识结构、实验步骤、概念关系）**：使用 TikZ 直接在 LaTeX 中绘制。
- **电路图**：使用 circuitikz。
- **化学结构**：使用 chemfig。
- **数据表**：使用 LaTeX `booktabs` 表格。

Do not replace necessary diagrams with purely textual descriptions.

## File structure

```text
course-handout/
├── main-student.tex
├── main-teacher.tex
├── macros.tex
├── chapters/
│   ├── chapter01.tex
│   ├── chapter02.tex
│   ├── chapter03.tex
│   └── formula-vocabulary.tex
└── figures/
```
