+++
date = '2026-11-01T12:55:14+08:00'
draft = true
title = 'LaTeX'
description = '介绍LaTeX数学公式'
summary = '介绍LaTeX数学公式'
categories = ['LaTeX']
tags = ['LaTeX']
keywords = ['LaTeX']
showAuthor = true
series = ['LaTeX入门']
+++

{{< katex >}}

[//]: # (KaTeX 是在网页渲染LaTeX数学公式JS。)
[//]: # (Hugo 中使用时，应使用`{{< katex >}}`短代码引入。)

# \( \LaTeX \)

{{< lead >}}
美妙且华丽的公式让人痴迷。
{{< /lead >}}

{{< alert >}}
本文只介绍 LaTeX 的数学公式用法；排版、构建等内容请等待后续文章。
{{< /alert >}}

## 介绍

> [LaTeX](https://www.latex-project.org/) 是一个高质量的排版系统，专为科学和技术文档的制作而设计。它是科学文档交流和出版的事实标准。同时，LaTeX作为自由软件提供。[^1]

> LaTex 的数学排版特性，使其在技术文档写作中极具吸引力[^2]。

[^1]: 译自 [The LaTeX Project](https://www.latex-project.org/)。
[^2]: 译自 [Overleaf](https://www.overleaf.com/learn/latex/Mathematical_expressions)文档。

## 数学模式

LaTeX支持**行内公式 （Inline math mode）**和**块级公式 （Display math mode）**两种书写方式。

### 行内公式

可以使用以下分隔符排版行内公式：
- `\(...\)`
- `$...$`
- `\begin{math}...\end{math}`