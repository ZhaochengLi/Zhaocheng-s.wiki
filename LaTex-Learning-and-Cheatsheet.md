##### Learning material is based on [an article from OVERLEAF](https://www.overleaf.com/learn/latex/Creating_a_document_in_LaTeX#Comments)
Topics:
1. [Introduction](#introduction)
2. [Preamble](#preamble)
3. [Document formatting](#document-formatting)
4. [Comments](#comments)
5. [More instances](#more-instances)
6. [modules](#modules)

#### Introduction
- idea: "What you see is what you mean". i.e., focusing what you want to express, computer will take care of the formatting.
- great and easy way of generating professional-looking material.
- simplest sample below
```latex
%notation to make a comment
%type of document, in this case, an article.
\documentclass{article}
\begin{document}
This is the simplest, no packages and parameters needed.
\end{document}
```
#### Preamble
the *preamble* refers to the sequence of settings before the `\begin{document}`. In the preamble, you can:
- define the type of document
