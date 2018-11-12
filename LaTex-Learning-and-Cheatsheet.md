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

<br/>**There are many other applications**
<br/>1.**Highlight the texts** [package to use: `\usepackage{color,soul}`]

Text highlight code | Effects
--------------------|--------
`\hl{foo me once, shame on you.}`| highlight text!
`\hl{\textbf{foo me twice, shame on me.}}`| highlight and bold text!
`\textcolor{red}{This is a man's world.}`| specific color on text, red here!
`\textcolor{blue}{But it would be nothing.}`| same with blue
`\textcolor{green}{Nothing!}`| with green
`\textbf{\textcolor{red}{\hl{Without woman and girl}}}` | highlight! Bold! Color text three combo!!!
`\textcolor{blue}{\textbf{\hl{Happy Holiday!}}}`| alternative with blue color

<br/>2. Order the theorems/definitions:
- the structures of theorems and definitions are defined usually in `report` document class
- use the package `\usepackage{amsthm}`
- we need to classify two mutually exclusive `\newtheorem` commands, noticing the order of `{}` and `[]`

When we use<br/>
                        
                                 `\newtheorem{defn}{Definition}[thm]`

We define a theorem-like structure named `defn`, and `Definition` will appear in pdf, the counter of it will subordinated to `thm`, i.e., if the last theorem is ordered as `theorem 1.1`, the first definition would be like `Definition 1.1.1`.

When we use

                                 `\newtheorem{thm}[chapter]{Theorem}`

We define a theorem-like structure named `thm`, and `Theorem` will appear in pdf, notice that the counter will share with the previously defined counter, here it is `thm`, so it is no longer one subordinated to another, both are at the same level and continue counted.

For example, in comparison. If we type
```latex
\documentclass[12pt]{report}
\usepackage{amsthm}
\newtheorem{thm}{Theorem}[section]
\newtheorem{defn}{Definition}[thm]
\begin{document}
	\chapter{Test}
	\section{Test}
	\begin{defn}Test\end{defn}
	\begin{thm}Test\end{thm}
	\begin{defn}Test\end{defn}
	\begin{thm}Test\end{thm}
\end{document}
```
<br/> And the output will be like:
```text
Chapter 1
Text
1.1 Test 
Definition 1.1.1. Test
Theorem 1.1.2. Test 
Definition 1.1.3. Test 
Theorem 1.1.4. Test
```
<br/>However if we type the other kind, it would become a little wired.
```latex
\documentclass[12pt]{report}
\usepackage{amsthm}
\newtheorem{thm}{Theorem}[section]
\newtheorem{defn}[thm]{Definition}
\begin{document}
	\chapter{Test}
	\section{Test}
	\begin{defn}Test\end{defn}
	\begin{thm}Test\end{thm}
	\begin{defn}Test\end{defn}
	\begin{thm}Test\end{thm}
\end{document}
```
<br/>The output becomes
```text
Chapter 1 
Test
1.1 Test 
Definition 1.1.0.1. Test
Theorem 1.1.1. Test 
Definition 1.1.1.1. Test 
Theorem 1.1.2. Test
```