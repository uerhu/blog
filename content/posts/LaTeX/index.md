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

{{< alert >}}
本文只介绍 LaTeX 的数学公式用法；排版、构建等内容请等待后续文章。
{{< /alert >}}

## 介绍

> [LaTeX](https://www.latex-project.org/) 是一个高质量的排版系统，专为科学和技术文档的制作而设计。它是科学文档交流和出版的事实标准。同时，LaTeX作为自由软件提供。[^1]

> LaTex 的数学排版特性，使其在技术文档写作中极具吸引力[^2]。

[^1]: 译自 [The LaTeX Project](https://www.latex-project.org/)。
[^2]: 译自 [Overleaf](https://www.overleaf.com/learn/latex/Mathematical_expressions)文档。

## 数学模式

LaTeX 支持**行内公式 （Inline math mode）**和**块级公式 （Display math mode）**两种书写方式。

### 行内公式

可以使用以下分隔符排版行内公式：
- `\(...\)`
- `$...$`
- `\begin{math}...\end{math}`

### 块级公式

使用以下分隔符排版块级公式：
- `\[...\]`
- `\begin{displaymath}...\end{displaymath}`
- `\begin{equation}...\end{equation}`

## 部分数学符号

| 类型       | 公式                                                                | 效果                                                      |
|:-----------|:--------------------------------------------------------------------|:----------------------------------------------------------|
| 希腊字母   | `\alpha`, `\beta`, `\gamma`, `\rho`, `\sigma`, `\delta`, `\epsilon` | \(\alpha, \beta, \gamma, \rho, \sigma, \delta, \epsilon\) |
| 运算符号   | `\pm`, `\times`, `\div`, `\cdot`, `\ast`, `\star`, `\circ`          | \(\pm, \times, \div, \cdot, \ast, \star, \circ\)          |
| 二元运算符 | `\otimes`, `\oplus`, `\cup`, `\cap`                                 | \(\otimes, \oplus, \cup, \cap\)                           |
| 关系符号   | `<`, `>`, `\subset`, `\supset`, `\subseteq`, `\supseteq`            | \(<, >, \subset, \supset, \subseteq, \supseteq\)          |
| 其他       | `\int\``\oint\` `\sum` `\prod`                                      | \(\int, \oint, \sum, \prod\)                              |

{{< alert "link" >}}
LaTeX 支持海量的数学符号，更多内容请参考 [LaTeX符号全集](https://ctan.org/pkg/comprehensive)、[清华源](https://mirrors.tuna.tsinghua.edu.cn/CTAN/info/symbols/comprehensive/)。
{{< /alert >}}

## 上下标

在 LaTeX 中，可以使用 `^` 和 `_` 来表示上下标。

|                      |                          |
|----------------------|--------------------------|
| `x^{2}`              | \( x^{2} \)              |
| `a_{1}`              | \( a_{1} \)              |
| `x_{i}^{2}`          | \( x_{i}^{2} \)          |
| `a^2x`               | \( a^2x \)               |
| `(x^n)^{r+s}`        | \( (x^n)^{r+s} \)        |
| `x^{x^{x^{\ldots}}}` | \( x^{x^{x^{\ldots}}} \) |

注：如果上下标只有一个字符，可以省略大括号，例如 `x^2` 表示 \( x^2 \)。

```latex
\sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_p \frac{1}{1 - p^{-s}}
```
表示：
$$ \sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_p \frac{1}{1 - p^{-s}} $$

```latex
\int\limits_0^1 x^{2}\mathrm{d}x
```
表示：
$$ \int\limits_0^1 x^{2}\mathrm{d}x $$

`\sum` 和 `\prod` 行内默认为 nolimits 形式，行间默认为 limits 形式。<br>
`\int` 和 `\oint` 默认均为 nolimits 形式。<br>
`\limits` 表示上下标在积分符号的正上下方显示。<br>
`\mathrm` 表示罗马字体，微分符号应使用正体。<br>
根据 ISO 80000-2和国标计划20243599-T-469（正在批准），积分符号的上下标应在积分符号的正上下方。

## 括号

|                       |                           |
|-----------------------|---------------------------|
| `(x+y)`               | \( (x+y) \)               |
| `[x+y]`               | \( [x+y] \)               |
| `\{x+y\}`             | \( \{x+y\} \)             |
| `\lfloor x \rfloor`   | \( \lfloor x \rfloor \)   |
| `\lceil x \rceil`     | \( \lceil x \rceil \)     |
| `\langle x+y \rangle` | \( \langle x+y \rangle \) |
| `\|x+y\|`             | \( \vert x+y \vert \)     |
| `\\|x+y\\|`           | \( \| x+y \| \)           |

花括号需要转义。

### 括号大小

括号未使用 `\left` 和 `\right` 时为默认大小

```latex
F = G \left( \frac{m_1 m_2}{r^2} \right)
```

$$
F = G \left( \frac{m_1 m_2}{r^2} \right)
$$

```latex
F = G ( \frac{m_1 m_2}{r^2} )
```

$$
F = G ( \frac{m_1 m_2}{r^2} )
$$

注： `\left` 和 `\right` 必须成对使用，但括号可以不同，
并且可以使用`\left.`和`\right.`不显示括号。

```latex
\left. x-y \right] \left| \right\}
```

$$
\left. x-y \right] \left| x+y \right\}
$$

{{< details summary="同时，LaTeX提供了多种大小的括号。" >}}

| 符号类型       | LaTeX 源码                                              | 渲染效果                                                    |
|:---------------|:--------------------------------------------------------|:------------------------------------------------------------|
| 左圆括号       | `\bigl( \Bigl( \biggl( \Biggl(`                         | \( \bigl( \Bigl( \biggl( \Biggl( \)                         |
| 右方括号       | `\bigr] \Bigr] \biggr] \Biggr]`                         | \( \bigr] \Bigr] \biggr] \Biggr] \)                         |
| 左花括号       | `\bigl\{ \Bigl\{ \biggl\{ \Biggl\{`                     | \( \bigl\{ \Bigl\{ \biggl\{ \Biggl\{ \)                     |
| 左尖括号       | `\bigl\langle \Bigl\langle \biggl\langle \Biggl\langle` | \( \bigl\langle \Bigl\langle \biggl\langle \Biggl\langle \) |
| 右尖括号       | `\bigr\rangle \Bigr\rangle \biggr\rangle \Biggr\rangle` | \( \bigr\rangle \Bigr\rangle \biggr\rangle \Biggr\rangle \) |
| 单竖线(绝对值) | `\big\| \Big\| \bigg\| \Bigg\|`                         | \( \big\vert \Big\vert \bigg\vert \Bigg\vert \)             |
| 双竖线(范数)   | `\big\| \Big\| \bigg\| \Bigg\|`                         | \( \big\| \Big\| \bigg\| \Bigg\| \)                         |
| 左向上取整     | `\bigl\lceil \Bigl\lceil \biggl\lceil \Biggl\lceil`     | \( \bigl\lceil \Bigl\lceil \biggl\lceil \Biggl\lceil \)     |
| 右向上取整     | `\bigr\rceil \Bigr\rceil \biggr\rceil \Biggr\rceil`     | \( \bigr\rceil \Bigr\rceil \biggr\rceil \Biggr\rceil \)     |
| 左向下取整     | `\bigl\lfloor \Bigl\lfloor \biggl\lfloor \Biggl\lfloor` | \( \bigl\lfloor \Bigl\lfloor \biggl\lfloor \Biggl\lfloor \) |
| 右向下取整     | `\bigr\rfloor \Bigr\rfloor \biggr\rfloor \Biggr\rfloor` | \( \bigr\rfloor \Bigr\rfloor \biggr\rfloor \Biggr\rfloor \) |

{{< /details >}}

### 对齐

多行公式可以使用 align, align* 或 aligned 对齐
align, align* 或 aligned 关键区别为：
- align: 自动进入数学模式，带编号
- align*: 自动进入数学模式，不带编号
- aligned: 需要嵌套在其他环境中使用

每行括号必须闭合，且位于对齐符&同侧，
如需跨行括号，可使用 `\left.` 和 `\right.`。

```latex
\begin{align*}
\mathrm{e}^x+2 &= 2 + \left( 1 + x + \frac{x^2}{2!} + \cdots \right. \\
               & \quad \left. + \frac{x^n}{n!} + \cdots \right)
\end{align*}
```

$$
\begin{align*}
\mathrm{e}^x+2 &= 2 + \left( 1 + x + \frac{x^2}{2!} + \cdots \right. \\
               & \quad \left. + \frac{x^n}{n!} + \cdots \right)
\end{align*}
$$

## 矩阵

在标准 LaTeX 环境中，使用矩阵前应使用 `\usepackage{amsmath}` 加载 amsmath 宏包。

|                                                       |                                                           |
|-------------------------------------------------------|-----------------------------------------------------------|
| `\begin{matrix} 1 & 2 & 3\\ a & b & c \end{matrix}`   | \( \begin{matrix} 1 & 2 & 3\\ a & b & c \end{matrix} \)   |
| `\begin{pmatrix} 1 & 2 & 3\\ a & b & c \end{pmatrix}` | \( \begin{pmatrix} 1 & 2 & 3\\ a & b & c \end{pmatrix} \) |
| `\begin{bmatrix} 1 & 2 & 3\\ a & b & c \end{bmatrix}` | \( \begin{bmatrix} 1 & 2 & 3\\ a & b & c \end{bmatrix} \) |
| `\begin{Bmatrix} 1 & 2 & 3\\ a & b & c \end{Bmatrix}` | \( \begin{Bmatrix} 1 & 2 & 3\\ a & b & c \end{Bmatrix} \) |
| `\begin{vmatrix} 1 & 2 & 3\\ a & b & c \end{vmatrix}` | \( \begin{vmatrix} 1 & 2 & 3\\ a & b & c \end{vmatrix} \) |
| `\begin{Vmatrix} 1 & 2 & 3\\ a & b & c \end{Vmatrix}` | \( \begin{Vmatrix} 1 & 2 & 3\\ a & b & c \end{Vmatrix} \) |

可以使用 `\matrix` 来创建不同括号的矩阵

```latex
\left[
\begin{matrix}
1 & 2 & 3\\
a & b & c
\end{matrix}
\right)
```

$$
\left[
\begin{matrix}
1 & 2 & 3\\
a & b & c
\end{matrix}
\right)
$$

行内可以使用 `\smallmatrix` 创建较小矩阵

```latex
\left(
\begin{smallmatrix}
  a & b\\ 
  c & d
\end{smallmatrix}
\right)
```
使用 `smallmatrix`： \( \left(\begin{smallmatrix} a & b\\ c & d \end{smallmatrix} \right) \)

未使用 `smallmatrix`：\( \begin{pmatrix} a & b\\ c & d \end{pmatrix} \)

矩阵中经常使用到省略号

|          |              |
|----------|--------------|
| `\cdots` | \( \cdots \) |
| `\vdots` | \( \vdots \) |
| `\ddots` | \( \ddots \) |
| `\ldots` | \( \ldots \) |

```latex
E = 
\begin{pmatrix}
1 & 0 & \cdots & 0\\
0 & 1 & \cdots & 0\\
\vdots & \vdots & \ddots & \vdots\\
0 & 0 & \cdots & 1
\end{pmatrix}_{n \times n}
```

$$
E = 
\begin{pmatrix}
1 & 0 & \cdots & 0\\
0 & 1 & \cdots & 0\\
\vdots & \vdots & \ddots & \vdots\\
0 & 0 & \cdots & 1
\end{pmatrix}_{n \times n}
$$

`\cdots` 为居中省略号，`\ldots` 为底部省略号，`\vdots` 为垂直省略号。

```latex
\{ a_n \} = \{ 1, 2, 3, \ldots \} \\
S_n = \sum_{i=1}^{n} a_i = a_1 + a_2 + a_3 + \cdots + a_n
```

$$
\{ a_n \} = \{ 1, 2, 3, \ldots \} \\
S_n = \sum_{i=1}^{n} a_i = a_1 + a_2 + a_3 + \cdots + a_n
$$

## 分数

分数可以用 `\frac` 命令表示。

```latex
\frac{a}{b}
```

$$
\frac{a}{b}
$$

### 连分数

$$
\frac{3}{2+ \frac{1}{2}}
$$

## 二项式

二项式系数位于 `amsmath` 宏包中。
二项式系数可以用 `\binom` 表示。

```latex
\binom{n}{k} = \frac{n!}{k!(n-k)!}
```

$$
\binom{n}{k} = \frac{n!}{k!(n-k)!}
$$

## 文本形式

有时需要使用正体形式，可以使用 `\mathrm` 和 `\text`。<br>
`\text` 位于 `amsmath` 宏包。

```latex
g = 9.8\,\mathrm{m/s^2} \\
(-1)^n = 1 \text{ when } n \text{ is even}
```

$$
g = 9.8\,\mathrm{m/s^2} \\
(-1)^n = 1 \text{ when } n \text{ is even}
$$

使用 `\mathrm` 时仍处于数学模式，而使用 `\text` 时会进入文本模式。

