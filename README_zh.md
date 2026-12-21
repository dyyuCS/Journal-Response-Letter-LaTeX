# 期刊审稿意见回复信 LaTeX 模板

[English](README.md) · 简体中文 · [查看完整示例 PDF（5 页）](review_response.pdf)

这份模板用于逐条回复期刊编辑和审稿人的意见。每条意见 **[C1.1]** 都有对应的作者回复 **[R1.1]**。多位审稿人关注同一问题时，可以用 `\responseref{1.1}` 链接到已有回复。

[![浅灰底的审稿意见、带编号的作者回复，以及用红色标出改动的修订摘录](assets/preview.png)](review_response.pdf)

示例以一篇预测图书馆每日借阅量的虚构论文为背景，包含回复信首页、可点击的目录、副编辑和两位审稿人的意见与回复，还演示了公式、表格和文献引用。稿件、审稿意见、回复和实验结果均为虚构。

## 编译示例

安装完整版 TeX Live 后，在仓库根目录运行以下命令。

```sh
latexmk -pdf review_response.tex
```

打开 [review_response.pdf](review_response.pdf)。首页和目录之后，正文从第 1 页开始编号。点击首页的 **[R1.2]**，可以直接跳到包含公式的回复。

<details>
<summary>使用 pdfLaTeX 和 Biber 手动编译</summary>

```sh
pdflatex review_response.tex
biber review_response
pdflatex review_response.tex
pdflatex review_response.tex
```

示例使用 `fourier`、`tcolorbox`、`biblatex`、`biblatex-ieee` 和 Biber。如果引用或页码显示为问号，请按上面的顺序完整编译。本地测试环境为 TeX Live 2024 和 Biber 2.19。

</details>

使用 Overleaf 时，将项目打包为 ZIP 上传，保留 `passage/` 目录结构。选择 `review_response.tex` 作为主文件，编译器设为 pdfLaTeX。

## 换成自己的回复信

建议在私有副本中填写真实内容。仓库中的示例 PDF 由 Git 跟踪，重新编译会覆盖它，提交时容易把真实回复一起上传。

| 文件 | 修改内容 |
| --- | --- |
| [review_response.tex](review_response.tex) | 设置期刊名 `journal`、稿件号 `manuscript`、标题 `\title`、署名 `\author` 和日期 `\date`。匿名署名可保留 `\author{The Authors}`。 |
| [passage/cover_letter.tex](passage/cover_letter.tex) | 概述主要修改，链接到对应回复。 |
| [passage/associate_editor.tex](passage/associate_editor.tex) | 以 `\AssociateEditor` 开始，编号为 R0。若没有副编辑意见，删除主文件中对应的 `\input` 行。 |
| [passage/reviewer1.tex](passage/reviewer1.tex) | 以 `\reviewer` 开始，编号为 R1。这里演示了公式和文献引用。 |
| [passage/reviewer2.tex](passage/reviewer2.tex) | 演示如何在修订框内插入表格。添加第三位审稿人时，复制为 `reviewer3.tex`，在主文件第二位审稿人之后添加 `\input{passage/reviewer3}`。 |
| [references.bib](references.bib) | 将示例书目换成自己引用的文献。 |
| [reviewresponse.sty](reviewresponse.sty) | 按需调整框线、背景色、缩进和间距。 |

每次调用 `\reviewer` 都会另起一页，审稿人编号自动递增，意见编号从 1 重新开始。用 `\subsection` 添加目录小标题，同一标题下可以放多条意见。

## 写一条意见和回复

将下面的代码放在 `\reviewer` 之后。只有 `reviewcomment` 会递增意见编号。

```latex
\begin{reviewcomment}
How did you handle days when the library was closed?
\end{reviewcomment}

\begin{authorresponse}[]
We clarified the selection rule in Section~2, paragraph~2.
\begin{revision}
The test period covered 28 days.
\textcolor{red}{We excluded the four Sundays when the branch was closed.}
\end{revision}
\end{authorresponse}
```

- **开场语**　空方括号 `[]` 会省略默认致谢 `Thank you for the comment.`。去掉方括号会保留默认致谢，也可以在方括号内填写自己的开场语。
- **总评**　用 `generalcomment` 和 `authorresponse*` 排版不带编号的总评与回复，参见[副编辑示例](passage/associate_editor.tex)。
- **修订摘录**　局部改动用 `\textcolor{red}{...}`，整段新增用 `\begin{revision}[coltext=red]`。长意见和修订框可以跨页。框内直接使用 `tabular` 或 `\includegraphics`，避免嵌套 `table`、`figure` 浮动环境。
- **交叉引用**　`\responseref{0.1}` 跳转到副编辑的第一条回复。命令中的数字需要手动填写，增删或调整意见顺序后请核对链接。
- **参考文献**　正文用 `\cite{hyndman2021}` 引用，在有引用的审稿人文件末尾添加 `\printbibliography[heading=subbibliography]`。各节分别列出本节引用的文献。

提交给期刊前，请检查跳转链接、正文引用的页码、作者信息和 PDF 元数据。请勿将真实审稿材料和稿件上传到公开仓库。

## 来源与许可

本项目改编自 [NeuroDong 的 ReplyTeX](https://github.com/NeuroDong/Latex_for_review_comments)。该项目基于 [Liwenhan Xie 的期刊回复模板](https://github.com/shellywhen/Journal-Response-Letter-LaTeX)，原始模板作者为 Karl-Ludwig Besser。

此版本将审稿意见与回复配对编号，支持跨章节跳转，调整了首页和文本框样式，并提供全新示例及中英文说明。模板采用 [GNU GPL v3.0](LICENSE) 许可证。
