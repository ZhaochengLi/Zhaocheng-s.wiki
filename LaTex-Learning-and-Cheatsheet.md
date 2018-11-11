##### Learning material is based on [an article from OVERLEAF](https://www.overleaf.com/learn/latex/Creating_a_document_in_LaTeX#Comments)
Topics:
1. [Introduction](#introduction)
2. [Preamble](#preamble)
3. [Document formatting](#document-formatting)
4. [Comments](#comments)
5. [More instances](#more-instances)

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
- language, and other several parameters
- extra packages
Here are the examples:
```latex
% it uses additional parameters inside brackets to define the font size and paper size (letterpaper)
\document[12pt, letterpaper]{article}

% this is the encoding for the document, to allow characters beyond ASCII to be used in the text.
% unless you specifically need another encoding, or if you are unsure about it, add this line to the preamble.
\usepackage[utf8]{inputenc}

% the following are self-descriptive.
\title{your title}
\author{your name \thanks{founded by the article}}
\date{october, 9th}
```
#### Document formatting
after preamble, you can use
```latex
\begin{document}
% show a title page
\begin{titlepage}
% this command will print the title, the author and the date. If it is not shown in the titlepage environment, it will be shown at the beginning of the document, above the first line.
\maketitle
\end{titlepage}
The article here is pushed to the next page.
\end{document}
```
Furthermore, inside the document,
```latex
\begin{abstract}
this is a simple paragraph at the beginning of the document. A brief introduction to the main subject.
\end{abstract}

% normally you can start a new paragraph, by leave one empty line in-between.
% or you can use `\\` to break the words to next line.
```
#### Comments
% use `%` for a line of comments

#### More instances
Document types | Description
---------------|------------
article | for short documents and journal articles, **it is the most commonly used**.
report | for longer documents and dissertations.
book | useful to write a book
letter | for letters
slides | for slides? rarely used.
beamer | slides in the beamer class format.

Reserved characters | format | functions
--------------------|--------|----------
`#` | `\#` | macro parameter
`$` | `$` | math mode
`%` | `\%` | comment 
`^` | `\^` | superscript (**in math mode**)
`&` | `\&` | separate column entries in tables
`_` | `\_` | subscript (**in math mode**)
`{,}` | `\{,\}` | processing block
`~` | `\~` | unbreakable space, use it whenever you want to leave a space which is unbreakable
`\` | `\` | starting commands

### For more examples, I will push a ipython file to illustrate.