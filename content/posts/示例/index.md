+++
date = '2026-10-16T12:51:08+08:00'
draft = false
title = '示例'
description = 'Hugo使用时的语法'
summary = 'Hugo文章可用语法示例'
categories = ['示例']
tags = ['示例']
keywords = ['Hugo语法']
showAuthor = true
+++

{{< alert >}}
本文尚未完成，且可能遗漏某些用法，请以官方文档为准！
{{< /alert >}}

## 关于本文

本文将列举Hugo可以的标签、数学符号、图标等，
作为学习记录，同时留档，供后续查阅。

## Markdown

为避免污染目录，此处未列出标题。

### 引用

> 这是一句引用。**此处可用Markdown**

> 这也是一句引用，可以`cite标签`
> — <cite>不知道谁说的[^1]</cite>

[^1]: 这玩意你管谁说的干吗:thinking_face:？

### 表格

| 表头1 | 表头2   |
|-------|---------|
| 数据1 | 数据2   |
| 数据3 | `数据4` |

### 代码块

```python
class Demo:
    
    def __init__(self):
        pass
    
    @staticmethod
    def demo():
        print("demo")
```

#### Hugo内置高亮

{{< highlight html "linenos=table,hl_lines=4 6-8" >}}
<!DOCTYPE html>
<html lang="en">
<head>
    <title>demo</title>
</head>
<body>
    <p>hello</p>
</body>
</html>
{{< /highlight >}}

### 列表

#### 有序列表

1. 第一行
2. 第二行
3. 第三行

#### 无序列表

- 第一行
- 第二行
- 第三行

### 缩写、上下标、键盘、标记

<abbr title="HyperText Markup Language">HTML</abbr>

CH<sub>4</sub>

阅读以下内容前请先求出满足下式的正整数a、b、c：<br>
a<sup>n</sup>+b<sup>n</sup>=c<sup>n</sup>(n>2, \( n\in \mathbb{Z} \) )<br>
~~不用LaTeX这么难看？~~

别按<kbd>CTRL</kbd>+<kbd>W</kbd>

<mark>**P=NP!**</mark>

## 数学符号

{{< katex >}}

\( \lim_{x \to 0} \frac{x}{\sin x}=1 \)

黎曼定理：

$$
\boxed{\;
\zeta(\rho)=0,\ \rho\notin -2\mathbb N^+
\ \Longrightarrow\
\Re(\rho)=\frac12
\;}
$$

## 表格

### 折线图

{{< chart >}}
type: 'line',
type:'line',
data: {
    labels: ['1', '2', '3', '4', '5'],
    datasets: [{
        label: '折线图',
        data: [3, 2, 3, 1, 5],
        tension: 0.2
    }]
},
options: {
    plugins: {
        legend: {
        labels: {color: '#9ca3af'}
            }
        },
    scales: {
        x: {
            ticks: {color: '#9ca3af'},
            grid: {color: 'rgba(156, 163, 175, 0.2)'},
        },
        y: {
            ticks: {color: '#9ca3af'},
            grid: {color: 'rgba(156, 163, 175, 0.2)'},
            beginAtZero: true
        }
    }
}
{{< /chart >}}

### 柱状图

{{< chart >}}
type: 'bar',
data: {
    labels: ['1', '2', '3', '4', '5', '6'],
    datasets: [{
        label: '柱状图',
        data: [12, 19, 3, 5, 2, 3],
        borderWidth: 2
    }]
},
options: {
    plugins: {
        legend: {
            labels: {color: '#9ca3af'}
        }
    },
    scales: {
        x: {
            ticks: {color: '#9ca3af'},
            grid: {color: 'rgba(156, 163, 175, 0.2)'}
        },
        y: {
            ticks: {color: '#9ca3af'},
            grid: {color: 'rgba(156, 163, 175, 0.2)'},
            beginAtZero: true
        }
    }
}
{{< /chart >}}

### 雷达图

{{< chart >}}
type: 'radar',
data: {
  labels: ['A', 'B', 'C', 'D', 'E', 'F'],
  datasets: [{
    label: '雷达图',
    data: [3, 4, 2, 5, 4, 4],
    borderWidth: 2
  }]
},
options: {
  plugins: {
    legend: {
      labels: { color: '#9ca3af' }
    }
  },
  element: {
    line: {
      borderWidth: 3
    }
  },
  scales: {
    r: {
      angleLines: {
        color: 'rgba(156, 163, 175, 0.2)'
      },
      grid: {
        color: 'rgba(156, 163, 175, 0.2)'
      },
      pointLabels: {
        color: '#9ca3af'
      },
      ticks: {
        backdropColor: 'transparent',
        color: '#9ca3af'
      },
      suggestedMin: 1,
      suggestedMax: 5
    }
  }
}
{{< /chart >}}

{{< alert "link">}}
[Chart.js](https://www.chartjs.org/) 是一个非常流行的开源图表库，
这里只展示了非常小一部分，具体请看[官方文档（中文版）](https://chart.js.cn/docs/latest/)
{{< /alert >}}

## 图

{{< mermaid >}}
graph LR
        START --> A(((q<sub>1</sub>)))
subgraph D[NFA]
        
        A --a--> A
        A --ε,b--> B(((q<sub>2</sub>)))
        B --a--> C((q<sub>3</sub>))
        A --a--> C
        C --b--> C
    end
{{< /mermaid >}}

{{< mermaid >}}
graph LR
    START --> S0
    subgraph A[DFA]
        S0((("{q<sub>1</sub>,q<sub>2</sub>}"))) -->|a| S1((("{q<sub>1</sub>,q<sub>2</sub>,q<sub>3</sub>}")))
        S0 -->|b| S2((("{q<sub>2</sub>}")))
        S1 -->|a| S1
        S1 -->|b| S3((("{q<sub>2</sub>,q<sub>3</sub>}")))
        S2 -->|a| S4(("{q<sub>3</sub>}"))
        S2 -->|b| S5(("∅"))
        S3 -->|a| S4
        S3 -->|b| S4
        S4 -->|a| S5
        S4 -->|b| S4
        S5 -->|a| S5
        S5 -->|b| S5
    end
{{< /mermaid >}}

~~为什么这么丑？~~

### 图形

{{< mermaid >}}
flowchart TD
    A[矩形]
    B(圆角矩形)
    C([体育场形])
    D[[这是什么形状]]
    E[(圆柱)]
    F((圆))
    G{菱形}
    H{{六边形}}
{{< /mermaid >}}

### 时序图

{{< mermaid >}}
---
title: TCP的连接建立
---
sequenceDiagram
    participant c as Client
    participant s as Server

    c ->> s: SYN = 1, seq = x
    s ->> c: SYN = 1, ACK = 1, seq = y, ack = x+1
    c ->> s: ACK = 1, seq = x+1, ack = y+1
    
{{< /mermaid >}}

{{< mermaid >}}
---
title: TCP的数据传输
---
sequenceDiagram
    participant c as Client
    participant s as Server

    c ->> s: seq1
    c ->> s: seq2
    c ->> s: seq3
    c ->> s: seq4
    s ->> c: ACK=5
    c -x s: seq5
    c ->> s: seq6
    s ->> c: ACK=5(,SACK=6)
    c ->> s: seq5
    s ->> c: ACK=7

{{< /mermaid >}}

{{< alert "link" >}}
[Mermaid](https://mermaid.js.org/) 是一个非常流行的开源图表绘制工具，
这里只展示了非常小一部分，具体请看[官方文档（中文版）](https://mermaid.nodejs.cn/intro/)
{{< /alert >}}

## 短代码

### Alert
{{< alert >}}
这是alert
{{< /alert >}}

{{< alert "link">}}
alert + icon
{{< /alert >}}

### Badge

{{< badge >}}
Badge
{{< /badge >}}

### Button

{{< button href="https://example.com" target="_blank" >}}
按钮
{{< /button >}}

### Details

{{< details summary="展示细节" >}}
细节
{{< /details >}}

### Figure

{{< figure
    src="img.png"
    alt="图片"
    caption="图片"
    >}}

### Icon

{{< icon "link" >}}
{{< icon "email" >}}
{{< icon "search" >}}

### Lead

{{< lead >}}
这是lead。
{{< /lead >}}

### QR

{{< qr text="https://blog.uerhu.cn/" />}}
