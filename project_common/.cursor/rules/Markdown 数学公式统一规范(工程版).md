## 一、Markdown 数学公式统一规范（工程版）

> **适用范围**：技术文档、算法说明、设计文档、README
>  **目标**：VS Code / Typora / GitHub / CI Preview 一致渲染

------

### 1. 数学渲染引擎假设

- **最小公共能力集**：KaTeX
- **不依赖** MathJax 专有特性
- **不使用** 编辑器/插件私有语法

------

### 2. 行内公式（Inline Math）

#### ✅ 允许（唯一允许）

```
$a^2 + b^2 = c^2$
```

#### ❌ 禁止

```
\(a^2 + b^2 = c^2\)   // MathJax 风格，Typora 不支持
```

------

### 3. 块级公式（Block Math）

#### ✅ 允许（唯一允许）

```
$$
\sum_{i=1}^n x_i
$$
```

#### ❌ 禁止

```
\[
\sum_{i=1}^n x_i
\]
```math
\sum_{i=1}^n x_i
---

### 4. LaTeX 语法限制（KaTeX 兼容集）

#### ✅ 推荐使用

- 基本运算：`+ - \times \cdot`
- 上下标：`^ _`
- 分数：`\frac{}{}`
- 求和/积分：`\sum \int`
- 矩阵：
  ```latex
  \begin{matrix}
  a & b \\
  c & d
  \end{matrix}
```

#### ❌ 禁止使用（MathJax-only 或高风险）

```
\newcommand
\def
\require{}
\DeclareMathOperator
```

------

### 5. 对齐公式（Align）

#### ✅ 允许（KaTeX 支持）

```
$$
\begin{aligned}
a &= b + c \\
d &= e + f
\end{aligned}
$$
```

#### ❌ 禁止

```
\begin{align}   // 在部分 KaTeX / Typora 版本不稳定
```

------

### 6. 转义与符号规范

- `$` **只能用于数学**
- 普通美元符号必须转义：

```
价格为 \$100
```

- 行内公式中避免换行

------

### 7. 文件级约定（非常重要）

- `.md` 文件 **不混用多种数学风格**
- 一个仓库 **只允许一种数学规范**
- 违反规范的公式 **必须在 Review 中修改**

------

### 8. 规范示例（完整）

```
这是一个行内公式 $E = mc^2$。

下面是一个块级公式：

$$
\begin{aligned}
E &= mc^2 \\
p &= mv
\end{aligned}
$$
```

------

## 二、🔥 给 AI 用的 System Prompt（直接可用）

你可以**原封不动**放进你的 AI / Agent / Cursor / Copilot / 内部 LLM 的 system prompt：

```
When generating Markdown documents with mathematical formulas, you MUST strictly follow these rules:

1. Only use `$...$` for inline math.
2. Only use `$$...$$` for block math.
3. NEVER use `\(...\)` or `\[...\]`.
4. NEVER use fenced code blocks like ```math.
5. Assume KaTeX compatibility (Typora-compatible).
6. Do NOT use MathJax-only commands such as:
   - \newcommand
   - \def
   - \require
   - \DeclareMathOperator
7. For aligned equations, only use:
   \begin{aligned} ... \end{aligned} inside `$$`.
8. Generated Markdown must render correctly in:
   - Typora
   - VS Code Markdown Preview
   - GitHub Markdown

If a formula cannot be expressed under these constraints, simplify it or rewrite it.
```

👉 **这段非常关键**：
 它会显著减少 AI 给你生成“VS Code 能看、Typora 爆炸”的公式。

------

## 三、强烈建议的工程落地方式（经验之谈）

### ✅ 1️⃣ 把规范放进仓库

- `docs/markdown-math-style.md`
- 或 `CONTRIBUTING.md`

------

### ✅ 2️⃣ 在 Code Review 里加一条

> ❗ **数学公式必须符合 Markdown 数学规范（KaTeX 兼容）**

------

### ✅ 3️⃣ 给 AI / Cursor / Copilot 都喂同一份规则

你已经意识到这一点了，这一步**非常专业** 👍
 否则 AI 会默认用 MathJax 写法。

------

## 四、如果你愿意的下一步

我可以帮你：

- 🔍 **检查你现有 md 文档**，批量指出不兼容点
- 🔄 **自动迁移规则**（`\(...\)` → `$...$` 等）
- 🧠 给你写一个 **“Markdown 数学 Lint 规则”**（正则级别）

只要你贴一段你现在“VS Code OK、Typora 不行”的 md，我可以按这套规范直接给你修到位。