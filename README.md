# PaperTemplate4MCM

一个为数学建模国赛论文写作设计的中文 LaTeX 模板。模板提供原生摘要页、九章正文结构、三线表、公式、图表、TikZ 流程图、代码附录、参考文献和 AI 工具使用声明等常用论文组件。

## 项目特点

- 使用 XeLaTeX 编译，支持中文论文排版。
- A4 纸张，四边页边距 2.5 cm。
- 中文正文采用 Fandol 宋体，英文与数字采用 Times New Roman。
- 各级标题使用加粗宋体，标题层级和编号格式统一。
- 摘要页为原生 LaTeX 排版，不依赖 `pdfpages` 导入外部页面。
- 摘要关键词标签使用黑体加粗，关键词内容使用宋体加粗。
- 内置 `booktabs`、`longtable` 和 `tabularx`，可直接制作三线表及跨页表格。
- 支持 AMS 数学公式、TikZ 流程图、并排子图和代码清单。
- 预留问题一至问题四的建模、求解、结果与检验章节。
- 包含符号说明表、参考文献、AI 工具使用声明和代码附录示例。
- 图、表、公式和文献引用均支持 PDF 内部跳转。

## 目录结构

```text
PaperTemplate4MCM/
├── paper.tex                  # 主文件及摘要页填写区
├── paper.pdf                  # 当前编译示例
├── Fandol*.otf                # 中文字体文件（Fandol 宋体、黑体、楷体、仿宋，共 6 个）
├── res/                       # 论文图片资源目录
└── src/
    ├── A-Cover.tex            # 摘要页
    ├── B-Analysis.tex         # 第一章至第四章、符号说明表
    ├── C-Solution.tex         # 第五章至第九章
    ├── D-Material.tex         # AI 使用声明、参考文献及附录
    ├── E-Reference.bib        # BibTeX 文献库预留文件
    └── F-Define.sty           # 页面、字体、标题、图表和代码样式
```

带有 `.bak` 后缀的文件是历史备份，不参与当前论文编译。

## 环境要求

推荐使用以下环境：

- Windows 10/11；
- MiKTeX 或 TeX Live；
- XeLaTeX；
- Times New Roman 字体。

首次编译时，MiKTeX 可能会提示安装缺少的宏包，请允许其自动安装。

### 字体说明

- **中文字体**：模板使用 ctex 的 `fontset=fandol`，所需的 6 个 Fandol 字体文件已随仓库放在根目录。XeLaTeX 会优先在项目目录中查找字体，因此即使系统或 TeX 发行版中没有安装 Fandol 字体（例如在 Overleaf 或全新环境中编译），也可以直接编译。请勿移动或重命名这些 `.otf` 文件。
- **英文字体**：Times New Roman 是商业字体，不能随仓库分发，需要系统已安装。Windows 和 macOS 默认自带；Linux 或未安装该字体的环境请改用 `src/F-Define.sty` 中 `\setmainfont` 指定的其他字体。

## 快速开始

### 1. 获取项目

```bash
git clone https://github.com/NgKiuTung/PaperTemplate4MCM.git
cd PaperTemplate4MCM
```

### 2. 填写标题、摘要和关键词

打开 `paper.tex`，修改“摘要页填写区”：

```latex
\newcommand{\PaperTitle}{论文标题}
\newcommand{\PaperAbstract}{
摘要第一段。
\par
摘要第二段；需要继续分段时重复使用 \par。
}
\newcommand{\PaperKeywords}{关键词一\quad 关键词二\quad 关键词三\quad 关键词四\quad 关键词五}
```

摘要页版式位于 `src/A-Cover.tex`。一般只需修改 `paper.tex` 中的三个命令，不必直接改动摘要页结构。

### 3. 填写正文

- 在 `src/B-Analysis.tex` 中填写问题重述、问题分析、模型假设和符号说明。
- 在 `src/C-Solution.tex` 中填写问题一至问题四的模型建立、模型求解、求解结果和模型检验，以及模型评价与推广。
- 空模板中的 `\templateblank` 是不可见分页占位；填入正文后可以保留，也可以删除。

### 4. 插入图片

将图片放入 `res/`，然后在正文中使用：

```latex
\begin{figure}[htbp]
    \centering
    \includegraphics[width=0.8\textwidth]{example.png}
    \caption{示例图片}
    \label{fig:example}
\end{figure}
```

模板已加载 `graphicx` 和 `subcaption`，可以直接编排普通图片和并排子图。

### 5. 插入三线表

```latex
\begin{table}[htbp]
    \centering
    \caption{示例三线表}
    \label{tab:example}
    \begin{tabular}{ccc}
        \toprule
        项目 & 数值 & 单位 \\
        \midrule
        示例 & 1.00 & -- \\
        \bottomrule
    \end{tabular}
\end{table}
```

图表编号由 LaTeX 自动生成。新增图表后应至少编译两次，以更新编号和交叉引用。文中请使用下列命令引用，使“图/表/公式”和编号整体都能点击跳转：

```latex
如\figref{fig:example}所示，见\tabref{tab:example}，由\eqnref{eq:example}可得。
```

### 6. 参考文献与附录

- 当前参考文献内容在 `src/D-Material.tex` 中维护，使用 `\cite{radovanovic2023}`、`\citep{chen2023}` 或 `\citet{wang2023dc}` 等命令引用；生成的文献标记可点击跳转到相应条目。
- `src/E-Reference.bib` 可用于后续接入 BibTeX 文献管理。
- AI 工具使用声明、文件明细和核心代码附录也位于 `src/D-Material.tex`。

请根据实际使用情况填写 AI 工具名称、版本、用途、交互记录及人工修改说明。

## 编译方法

在项目根目录执行：

```bash
xelatex -interaction=nonstopmode paper.tex
xelatex -interaction=nonstopmode paper.tex
```

也可以使用 Latexmk：

```bash
latexmk -xelatex paper.tex
```

编译成功后生成 `paper.pdf`。

## 常见问题

### 中文或字体显示异常

请确认使用的是 XeLaTeX，而不是 pdfLaTeX。模板依赖 `fontspec`/`xeCJK` 字体机制。中文字体文件已随仓库提供；Times New Roman 需由系统提供，详见“环境要求”中的字体说明。

### 图表编号或引用显示为问号

连续编译两次。LaTeX 需要第一遍写入辅助文件，第二遍更新编号和引用。

### 图片无法找到

确认图片已放入 `res/`，文件名和扩展名与 `\includegraphics` 中填写的内容一致。

### 修改全局排版样式

页面边距、字体、标题、图表标题、浮动体、代码清单等全局设置集中在 `src/F-Define.sty`。修改前建议保留备份。

## 使用说明

本模板用于减少数学建模论文的重复排版工作。使用时仍应以当届竞赛的论文格式、匿名要求、页数限制和 AI 工具披露规则为准。
