# 数学作业模板

基于 Typst 的通用数学作业模板，适用于各类数学课程（优化理论、实分析、拓扑学、微分几何等）。另有同一版式的 LaTeX 版本，见下文「LaTeX 版本」。

## 快速开始

### 1. 安装 Typst

**macOS:**
```bash
brew install typst
```

**其他系统:** 从 [Typst 官网](https://typst.app/) 下载安装

### 2. 使用模板

1. 修改 `typst/homework_template.typ` 中的标题页信息（课程名称、姓名、学号、日期）
2. 删除示例题目，添加你的题目和解答
3. 编译生成 PDF：
   ```bash
   cd typst
   typst compile homework_template.typ
   ```

## 使用方法

### 添加问题

```typst
#problem("1")[
  题目内容...
]
```

### 添加解答

```typst
#solution[
  解答内容...
]
```

### 可用环境

- `#theorem(title: "定理 X")[...]` - 定理
- `#lemma(title: "引理 X")[...]` - 引理
- `#definition(title: "定义 X")[...]` - 定义
- `#proof[...]` - 证明
- `#remark[...]` - 注记

### 数学符号

- 集合运算：`subset.eq`, `union`, `inter`, `in`
- 箭头：`arrow`, `arrow.r.long`
- 希腊字母：`alpha`, `beta`, `lambda`, `mu`, `sigma`
- 其他：`nabla`, `partial`, `infinity`, `sqrt`

## LaTeX 版本

`latex/` 目录是同一版式的 LaTeX 实现（XeLaTeX + ctex），提供与 Typst 版对应的题目、解答、注记和定理类环境，另外附带目录、题目来源标签和匿名编译。

### 1. 安装 TeX Live

安装带 XeLaTeX 的 TeX 发行版（TeX Live / MacTeX，完整安装即可），需要 `ctex`、`tcolorbox`、`booktabs`、`tabularx`、`listings` 等常见宏包。

### 2. 使用模板

1. 修改 `latex/homework_template.tex` 开头「基本信息」部分的 5 个宏（标题、课程名称、姓名、学号、提交日期）
2. 删除示例题目，添加你的题目和解答
3. 编译生成 PDF（需编译两遍以生成目录）：
   ```bash
   cd latex
   latexmk -xelatex homework_template.tex
   ```

### 添加问题

问题环境依次接收编号、来源标签和标题三个参数。来源标签可留空，标题会自动加入目录。

```latex
\begin{problem}{1}{习题 2.3}{KKT 乘子的唯一性}
  题目内容...
\end{problem}
```

### 添加解答

```latex
\begin{solution}
  解答内容...
\end{solution}
```

### 可用环境

方括号内为标题，可省略。

- `\begin{theorem}[定理 X] ... \end{theorem}` - 定理
- `\begin{lemma}[引理 X] ... \end{lemma}` - 引理
- `\begin{definition}[定义 X] ... \end{definition}` - 定义
- `\begin{proposition}[命题 X] ... \end{proposition}` - 命题
- `\begin{corollary}[推论 X] ... \end{corollary}` - 推论
- `\begin{example}[例子 X] ... \end{example}` - 例子
- `\begin{proof} ... \end{proof}` - 证明（末尾自动加实心方块）
- `\begin{remark}[注] ... \end{remark}` - 注记
- `\begin{lstlisting} ... \end{lstlisting}` - 代码块

### 匿名版本

不修改源文件即可编译出不含姓名学号的版本，同时清空 PDF 作者信息。在 `latex/` 目录下运行（同样编译两遍）：

```bash
xelatex -jobname=homework_template_anon '\def\ANON{1}\input{homework_template.tex}'
```

## 文件说明

- `typst/homework_template.typ` - Typst 版主模板文件
- `typst/homework_template.pdf` - Typst 版编译生成的 PDF
- `latex/homework_template.tex` - LaTeX 版主模板文件
- `latex/homework_template.pdf` - LaTeX 版编译生成的 PDF
