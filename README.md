# Journal Response Letter in LaTeX

English · [简体中文](README_zh.md) · [View the five-page PDF](review_response.pdf)

A LaTeX template for writing a point-by-point response to journal editors and reviewers. Each comment **[C1.1]** is paired with a reply **[R1.1]**. When two reviewers raise the same issue, link to the earlier reply with `\responseref{1.1}`.

[![A reviewer comment in gray, its numbered response, and a boxed manuscript excerpt with the new wording in red](assets/preview.png)](review_response.pdf)

The example follows a fictional paper on library checkouts. It includes a cover letter, a linked table of contents, an associate editor, two reviewers, an equation, a table, and a reference. The comments, replies, and results are fictional.

## Compile the example

Run this command in the repository root with a full TeX Live installation.

```sh
latexmk -pdf review_response.tex
```

Open [review_response.pdf](review_response.pdf). The cover and contents precede the numbered responses. Click **[R1.2]** on the cover to jump to the reply with the equation.

<details>
<summary>Manual build with pdfLaTeX and Biber</summary>

```sh
pdflatex review_response.tex
biber review_response
pdflatex review_response.tex
pdflatex review_response.tex
```

The example uses `fourier`, `tcolorbox`, `biblatex` with `biblatex-ieee`, and Biber. If citations or page numbers are missing, run the full sequence above. Tested locally with TeX Live 2024 and Biber 2.19.

</details>

For Overleaf, upload the project as a ZIP with the `passage/` directory intact. Set `review_response.tex` as the main document and use pdfLaTeX.

## Adapt the letter

Work in a private copy. The example PDF is tracked by Git, so compiling with real comments will replace a file that can be committed.

| File | What to edit |
| --- | --- |
| [review_response.tex](review_response.tex) | Set `journal`, `manuscript`, `\title`, `\author`, and `\date`. Keep `\author{The Authors}` for an anonymous signature. |
| [passage/cover_letter.tex](passage/cover_letter.tex) | Summarize the main revisions and link to the relevant replies. |
| [passage/associate_editor.tex](passage/associate_editor.tex) | Start with `\AssociateEditor` for R0. Remove its `\input` line if there is no editor report. |
| [passage/reviewer1.tex](passage/reviewer1.tex) | Start with `\reviewer` for R1. This example includes an equation and a citation. |
| [passage/reviewer2.tex](passage/reviewer2.tex) | See a table inside a revision box. Copy this file for another reviewer and add `\input{passage/reviewer3}` after reviewer 2. |
| [references.bib](references.bib) | Replace the sample book with your references. |
| [reviewresponse.sty](reviewresponse.sty) | Adjust the box colors, indentation, and spacing if needed. |

Each `\reviewer` starts a new page and resets the comment counter. A `\subsection` adds a topic to the contents. It can group several comments.

## Write a comment and reply

Place this pair after `\reviewer`. Only `reviewcomment` advances the number.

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

- **Opening sentence.** `[]` suppresses the default “Thank you for the comment.” Omit the brackets to keep it, or supply your own text inside them.
- **Overall assessment.** Pair `generalcomment` with `authorresponse*` for an unnumbered exchange. See the [editor example](passage/associate_editor.tex).
- **Revised text.** Use `\begin{revision}[coltext=red]` for an entirely new passage. Long comments and excerpts can span pages. Use `tabular` or `\includegraphics` directly inside the box, without a floating `table` or `figure`.
- **Cross-references.** `\responseref{0.1}` links to the editor’s first reply. The numbers in this command are entered manually. Check them after adding, moving, or removing comments.
- **References.** Use `\cite{hyndman2021}` and put `\printbibliography[heading=subbibliography]` at the end of each reviewer file that cites sources. Each section has its own bibliography.

Before submitting, check the links, page references, author information, and PDF metadata. Keep real reports and manuscript files out of public repositories.

## Credits and license

Adapted from [NeuroDong’s ReplyTeX](https://github.com/NeuroDong/Latex_for_review_comments), based on [Liwenhan Xie’s journal response template](https://github.com/shellywhen/Journal-Response-Letter-LaTeX) and Karl-Ludwig Besser’s original work.

This edition pairs comment and response numbers, links replies across sections, revises the cover and box styles, and includes a new worked example and bilingual documentation. Distributed under the [GNU General Public License v3.0](LICENSE).
