---
{"dg-publish":true,"permalink":"/vault/learning-latex-for-math/","dg-note-properties":{"tags":null}}
---

# Learning Latex
___
# Learning Latex for Math
Latex is best used when writing scientific papers. For my purposes, I will use markdown for all note taking and online publishing to my digital garden. Full $L^AT_EX$ documents will be reserved for professional level documents and may be uploaded as is as embedded resources later. 

___
## Latex information
*This rest of this document summarizes information that can be found [here](https://www.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes#What_is_LaTeX?)*

Latex is a way to create clean scientific documents in plain text that convert easily and predictably to PDF. It removes the need for managing document styling from the content of the document. 

___
### Basics
Below is a sample of a basic article document. 
there is a preamble and a body, similar to html. The preamble sets many of the options of the paper, so its consistent throughout. 
```latex
\documentclass[12pt, letterpaper]{article}
\begin{document}
a sample document
\end{document}
```

Latex also has packages for extending usage:
```latex
\usepackage{graphicx}
```
enables the use of pictures. 

You can add titles, authors, credits, dates, and other shortcuts in the preamble
```latex
\title{Sample title}
\author{W. Human}
	\thanks{Someone to thank in the footnotes}
\date{Decemeber 2026}
% \today sets the current date on document compilation 
\today
```

add \maketitle to render the title text in the document
```latex
\documentclass[12pt, letterpaper]{article}
\title{Sample title}
\author{W. Human}
	\thanks{Someone to thank in the footnotes}
\date{Decemeber 2026}
\begin{document}
\maketitle
a sample document
% a sample comment
\end{document}
```

bold, italic, and underline can be applied as below
```latex
\textbf{this is bold}
\underline{this is underlined}
\textit{this is italic}

% \emph italicizes in normal text and un-italicizes in italicized text.
\emph
```
___
### Figures and images
Figures, or images can also be embedded in documents using the \\figure environment
```latex
\documentclass{article}
\usepackage{graphicx}
\graphicspath{{images/}}
 
\begin{document}

\begin{figure}[h]
    \centering
    \includegraphics[width=0.75\textwidth]{mesh}
    \caption{A nice plot.}
    \label{fig:mesh1}
\end{figure}
 
As you can see in figure \ref{fig:mesh1}, the function grows near the origin. This example is on page \pageref{fig:mesh1}.

\end{document}
```

Creates:
![Pasted image 20261220094712.png](/img/user/Pasted%20image%2020261220094712.png)
___
### Lists
Lists can be generated as below:
```latex
% unordered lists
\begin{itemize}
	\item bullet 1
	\item bullet 2
\end{itemize}

% ordered lists
\begin{enumerate}
	\item number 1
	\item number 2
\end{enumerate}
```
___
### Mathematics
Latex allows for 2 math modes, inline and display. *These are also available natively in obsidian via mathjaxs*
```latex
\begin{math}
...
\end{math} is one of several inline modes, see also 
$...$ and \(...\).

\begin{equation}
% this is display mode, and creates a dedicated space for the equation
E=m
\end{equation}
\[...\] % also enters display mode, as does:
\begin{displaymath}
...
\end{displaymath}
$$...$$ % is a historical method and not recommended for current use. 
```
\* In obsidian use \$...$ for inline math. e.g. $\frac{x}{y +2}$
\** In obsidian use \$\$...\$$ for display mode math. e.g.
$$\frac{x}{y +2}$$

Subscripts are written as a_b -> $a_b$ and superscripts are a^b -> $a^b$.
```latex
\[T^{i_1 i_2 \dots i_p}_{j_1 j_2 \dots j_q} = T(x^{i_1},\dots,x^{i_p},e_{j_1},\dots,e_{j_q})\]
```
makes:
$$ T^{i_1 i_2 \dots i_p}_{j_1 j_2 \dots j_q} = T(x^{i_1},\dots,x^{i_p},e_{j_1},\dots,e_{j_q}) $$
Integrals use \int
$$\int_0^1 \frac{dx}{e^x} =  \frac{e-1}{e}$$
Greek letters use their names. use all lowercase for lowercase and capitalized 1st letter for uppercase. e.g. \$\omega$ -> $\omega$, \$\delta$ -> $\delta$, \$\Omega$ -> $\Omega$, \$\Delta$ -> $\Delta$

Math operations use a \\. e.g.
\sin{\beta} -> $\sin{\beta}$, \cos{\theta} -> $\cos{\theta}$

There's way more to the math stuff so reference the original documentation. 
___
### Document Structures

#### Abstracts, paragraphs and linebreaks
```latex
\begin{abstract}
brief into to the main subject in a paragraph
\end{abstract}

Write in block paragraphs, i.e. double spaced. 

This creates a new paragraph. 

Manual line breaks can be added using \\ or \verb\newline where \verb\verb is the way to write key words in raw form. this do \emph{not} end the paragraph. 
```

#### Chapters, sections, and subsections
```latex
% chapters, sections, and subsections can be done as shown below:
\documentclass{book}
\begin{document}

\chapter{Chapter 1}

\section{Intro}
The First Section

\section{Section 2}
The Section Section

\subsection{subsection 2.1}
a subsection can be further divided with \verb\subsubsection

\section*{Unnumbered Section}
adding * removes numbering on sections.

Latex provides the following:
- `\part{part}`
- `\chapter{chapter}`
- `\section{section}`
- `\subsection{subsection}`
- `\subsubsection{subsubsection}`
- `\paragraph{paragraph}`
- `\subparagraph{subparagraph}`
```
___
### Tables
```latex
% tables are weird in latex

\begin{tabular}{c c c} %declares 3 column table
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{tabular}

\begin{tabular}{|c|c|} % declares 2 column table with edge and center borders
\hline         % puts a line at the top of the table
Col1 & Col2 \\ 
\hline\hline % doubline
1 & 2 \\
\hline
3 & 4 
\hline
\end{tabular}

\begin{table}[h!] % a numbered table environment like figure that can have captions and references. 

\begin{tabular}{||c||} % single column with doubleline edges
\hline
Col1 \\
\hline\hline
1 \\
2 \\
3 \\
\hline
\end{tabular}

\caption{captions the table.}
\label{table:table1}
\end{table}

Now i can reference \ref{table:table1}.
```
___
### Table of Contents
```latex

\tableofcontents % does most the work. It includes all numbered chapters, sections, and subsections. 
% to add unnumbered section to ToC, use \addcontentslins

\section*{numberless section}
\addcontentsline{toc}{section}{numberless section}

```

Since latex is a coding environment, it does have additional available packages, see original documentation for usage. 

___
ref: https://www.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes#What_is_LaTeX?
___
