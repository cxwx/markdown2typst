# Markdown 到 Typst 转换指南

本文档详细说明了如何将 Markdown 格式转换为 Typst 格式，涵盖常用的语法和结构。

## 基本文档结构

### Markdown
```markdown
# 一级标题
## 二级标题
### 三级标题
```

### Typst
```typst
= 一级标题
== 二级标题
=== 三级标题
```

## 段落和换行

### Markdown
```markdown
这是一个段落。

这是另一个段落。
```

### Typst
```typst
这是一个段落。

这是另一个段落。
```

**注意：** 在 Typst 中，段落之间需要空行分隔。

## 强调文本

### Markdown
```markdown
*斜体* 或 _斜体_
**粗体** 或 __粗体_
***粗斜体***
```

### Typst
```typst
*斜体*
**粗体**
***粗斜体***
```

## 列表

### 无序列表

**Markdown:**
```markdown
- 项目一
- 项目二
  - 子项目
  - 另一个子项目
- 项目三
```

**Typst:**
```typst
- 项目一
- 项目二
  - 子项目
  - 另一个子项目
- 项目三
```

### 有序列表

**Markdown:**
```markdown
1. 第一项
2. 第二项
3. 第三项
```

**Typst:**
```typst
1. 第一项
2. 第二项
3. 第三项
```

或者使用 `+` 自动编号：
```typst
+ 第一项
+ 第二项
+ 第三项
```

## 代码

### 行内代码

**Markdown:**
```markdown
使用 `code()` 函数
```

**Typst:**
```typst
使用 ``code()`` 函数
```

### 代码块

**Markdown:**
````markdown
```python
def hello():
    print("Hello, World!")
```
````

**Typst:**
```typst
```python
def hello():
    print("Hello, World!")
```
```

## 链接

### Markdown
```markdown
[链接文本](https://example.com)
```

### Typst
```typst
#link("https://example.com")[链接文本]
```

## 图片

### Markdown
```markdown
![alt text](image.png)
```

### Typst
```typst
#image(image.png, alt: "alt text")
```

## 引用

### Markdown
```markdown
> 这是一段引用文本
> 可以有多行
```

### Typst
```typst
#block(fill: rgb("slate-gray"))[
  这是一段引用文本
  可以有多行
]
```

## 分隔线

### Markdown
```markdown
---
```

### Typst
```typst
#line(length: 100%)
```

## 表格

### Markdown
```markdown
| 列1 | 列2 | 列3 |
|-----|-----|-----|
| 数据1 | 数据2 | 数据3 |
| 数据4 | 数据5 | 数据6 |
```

### Typst
```typst
#table(
  columns: 3,
  [列1], [列2], [列3],
  [数据1], [数据2], [数据3],
  [数据4], [数据5], [数据6],
)
```

## 数学公式

### 行内公式

**Markdown:**
```markdown
行内公式 $E = mc^2$
```

**Typst:**
```typst
行内公式 $ E = mc^2 $
```

### 块级公式

**Markdown:**
```markdown
$$
\int_0^1 x^2 dx = \frac{1}{3}
$$
```

**Typst:**
```typst
$
  integral_0^1 x^2 dif x = 1/3
$
```

## 脚注

### Markdown
```markdown
这是一段文字[^1]

[^1]: 这是脚注内容
```

### Typst
```typst
这是一段文字 #footnote[这是脚注内容]
```

## 任务列表

### Markdown
```markdown
- [x] 已完成的任务
- [ ] 未完成的任务
```

### Typst
```typst
- #checkbox(checked: true) 已完成的任务
- #checkbox(checked: false) 未完成的任务
```

## 原始 HTML

### Markdown
```markdown
<div style="color: red">红色文字</div>
```

### Typst
```typst
#text(fill: red)[红色文字]
```

## 元数据

### Markdown (YAML Frontmatter)
```markdown
---
title: "文档标题"
author: "作者姓名"
date: "2024-01-01"
---

正文内容...
```

### Typst
```typst
#set document(
  title: "文档标题",
  author: "作者姓名",
  date: "2024-01-01"
)

正文内容...
```

## 常用 Typst 设置

### 页面设置
```typst
#set page(
  paper: "a4",
  margin: (top: 2cm, bottom: 2cm, left: 2cm, right: 2cm)
)
```

### 段落设置
```typst
#set par(
  justify: true,
  leading: 0.65em,
  first-line-indent: 1.5em
)
```

### 字体设置
```typst
#set text(
  font: "Source Han Sans CN",
  size: 12pt,
  lang: "zh"
)
```

### 标题设置
```typst
#set heading(
  numbering: "1.1.1"
)
```

## 完整示例

### Markdown 版本
```markdown
# 示例文档

这是一个**示例文档**，展示了 Markdown 和 Typst 之间的转换。

## 列表示例

- 项目一
- 项目二
  - 子项目

## 代码示例

```python
print("Hello, World!")
```

## 数学公式

行内公式 $x^2 + y^2 = z^2$

块级公式：
$$
\int_0^\infty e^{-x} dx = 1
$$
```

### Typst 版本
```typst
#set page(
  paper: "a4",
  margin: (top: 2cm, bottom: 2cm, left: 2cm, right: 2cm)
)

#set text(
  font: "Source Han Sans CN",
  size: 12pt,
  lang: "zh"
)

#set heading(numbering: "1.1")

= 示例文档

这是一个*示例文档*，展示了 Markdown 和 Typst 之间的转换。

== 列表示例

- 项目一
- 项目二
  - 子项目

== 代码示例

```python
print("Hello, World!")
```

== 数学公式

行内公式 $ x^2 + y^2 = z^2 $

块级公式：
$
  integral_0^infinity e^(-x) dif x = 1
$
```

## 转换工具推荐

1. **手动转换**：参考本文档的对应关系
2. **pandoc**：支持 Markdown 到 Typst 的转换
   ```bash
   pandoc input.md -o output.typ
   ```

3. **自定义脚本**：基于具体需求编写转换脚本

## 注意事项

1. **空格使用**：Typst 对空格敏感，注意函数调用时的空格
2. **中文字体**：确保系统中安装了相应中文字体
3. **编译方式**：Typst 使用 `typst compile` 命令编译
4. **语法差异**：Typst 的编程能力更强，可以实现更复杂的布局

## 参考资料

- [Typst 官方文档](https://typst.app/docs/)
- [Markdown 官方教程](https://www.markdownguide.org/)
- [Typst 中文教程](https://github.com/talent-cat/typst-cn-tutorial)