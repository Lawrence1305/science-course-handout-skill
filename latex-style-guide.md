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

## Drawing and visualisation packages

```latex
\usepackage{tikz}
\usepackage{pgfplots}
\pgfplotsset{compat=1.18}
\usetikzlibrary{arrows.meta, calc, angles, quotes, intersections, decorations.pathreplacing, positioning, shapes.geometric}
```

For physics:

```latex
\usepackage{circuitikz}
```

For chemistry:

```latex
\usepackage{chemfig}
\usepackage[version=4]{mhchem}
```

For biology diagrams, use TikZ where appropriate.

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

When a question needs a graph, geometric diagram, circuit, experimental setup, or visual model, generate it directly using TikZ, pgfplots, circuitikz, chemfig, or appropriate LaTeX tools.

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
