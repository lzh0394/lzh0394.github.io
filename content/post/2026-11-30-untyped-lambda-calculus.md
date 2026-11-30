---
title: "无类型 lambda 演算：从项到可计算性"
slug: "untyped-lambda-calculus"
date: "2026-11-30"
tags: ["lambda 演算", "可计算性", "函数式编程", "程序语言理论"]
draft: false
math: true
summary: "从语法、绑定与捕获避免替换出发，给出 beta 归约、汇合性、归约策略与不动点组合子的处理，用 Church 与 Scott 编码表示数据，再讨论组合子逻辑、可计算性、类型化与语义，最后落到解释器实现与函数式语言中的对应。"
---

无类型 lambda 演算（untyped lambda calculus，UTLC）是最小的函数抽象模型。语法只有变量、抽象与应用三种构造，计算规则只有一条：把抽象应用到参数上。三种构造与一条规则足以定义全部可计算函数。

它在三个方向上被使用。

- 作为可计算性的模型，与图灵机、部分递归函数等价，是 Church–Turing 论题的原始表述之一。
- 作为函数式语言的核心，给出变量绑定、高阶函数与求值顺序的最小模型。
- 作为类型系统的基底，简单类型、多态与依赖类型都可以看作在它之上增加约束。

本文按语法、绑定与替换、归约与汇合、策略、不动点、编码、可计算性、类型、语义、实现的顺序展开。证明尽量写全，超出范围的结果给出出处。前置知识是集合、函数、结构归纳法与可计算性的基本概念。

## 0. 记号与约定

项用 \(M, N, L, P, Q\) 表示，变量用 \(x, y, z, f, g\) 表示。变量集取可数无穷集 \(\mathcal{V}\)，需要新变量时取未出现过的符号。

应用左结合，抽象的体向右尽可能延伸：

\[
M N L = (M N) L, \qquad \lambda x. M N = \lambda x. (M N)
\]

连续的抽象写作 \(\lambda x y z. M\)，即 \(\lambda x. \lambda y. \lambda z. M\)。外层括号在不引起歧义时省略。

归约与等价的记法固定如下。

- \(M \to_\beta N\)：一步 beta 归约。
- \(M \twoheadrightarrow_\beta N\)：零步或多步 beta 归约。
- \(M =_\beta N\)：beta 等价，即 \(\twoheadrightarrow_\beta\) 生成的等价关系。

\(c_n\) 表示第 \(n\) 个 Church 数，\(\omega = \lambda x. x x\)，\(\Omega = \omega \omega\)。\(I\)、\(K\)、\(S\)、\(Y\) 在首次使用时定义。

后文反复使用的术语如下。

| 术语 | 英文 | 含义 |
| --- | --- | --- |
| 项 | term | 由变量、抽象与应用生成的语法对象 |
| 自由变量 | free variable | 不被任何外层抽象约束的变量出现 |
| 替换 | substitution | 把自由变量换成项，需要避免捕获 |
| 归约 | reduction | 按 beta 规则改写项 |
| 范式 | normal form | 不含可归约表达式的项 |
| 汇合 | confluence | 不同归约路径存在公共的后继 |
| 组合子 | combinator | 不含自由变量的项 |
| 不动点组合子 | fixpoint combinator | 对每个 \(F\) 给出与 \(F\) 作用等价的项 |

其余术语在首次出现处给出对照。

---

## 1. 语法

> **定义 1.1（项）**
>
> 设 \(\mathcal{V}\) 是可数变量集。项由以下语法生成：\(M, N, L ::= x \mid \lambda x. M \mid M N\)，其中 \(x \in \mathcal{V}\)。\(\lambda x. M\) 称为抽象，\(\lambda x\) 是绑定子，\(M\) 是体；\(M N\) 称为应用，\(M\) 是函数部分，\(N\) 是参数。

> **例 1.2（几个项）**
>
> - \(\lambda x. x\) 是恒等函数。
> - \(\lambda x y. x\) 是常函数，丢弃第二个参数。
> - \(\lambda f x. f (f x)\) 把参数迭代两次。
> - \((\lambda x. x x)(\lambda x. x x)\) 是自应用，归约一步回到自身。
> - \(\lambda x. x y\) 中 \(x\) 被约束，\(y\) 自由。

> **约定 1.3（省略括号）**
>
> 应用左结合，抽象体右延伸。\(M N L\) 表示 \((M N) L\)，\(\lambda x. M N\) 表示 \(\lambda x. (M N)\)，而 \((\lambda x. M) N\) 的括号不能省。

> **定义 1.4（规模）**
>
> 项的规模递归定义为 \(\lvert x\rvert  = 1\)，\(\lvert \lambda x. M\rvert  = \lvert M\rvert  + 1\)，\(\lvert M N\rvert  = \lvert M\rvert  + \lvert N\rvert  + 1\)。

> **命题 1.5（结构归纳原理）**
>
> 若性质 \(P\) 对一切变量成立，且由 \(P(M)\) 可得 \(P(\lambda x. M)\)，由 \(P(M)\) 与 \(P(N)\) 可得 \(P(M N)\)，则 \(P\) 对一切项成立。

证明　项是有限生成树，对树高归纳即得。

> **定义 1.6（子项）**
>
> 项的子项集合递归定义为 \(\mathrm{Sub}(x) = \{x\}\)，\(\mathrm{Sub}(\lambda x. M) = \{\lambda x. M\} \cup  \mathrm{Sub}(M)\)，\(\mathrm{Sub}(M N) = \{M N\} \cup  \mathrm{Sub}(M) \cup  \mathrm{Sub}(N)\)。

> **注 1.7（可数与编码）**
>
> 项集 \(\Lambda\) 是可数集。存在原始递归的双射 \(\ulcorner \cdot \urcorner : \Lambda \to  \mathbb{N}\)，称为项编码。第 11 章的判定问题都相对于一个固定的编码。

---

## 2. 绑定与 alpha 等价

变量的作用只是指明绑定关系，换一个名字不改变函数。语法上把这种无关性形式化，得到 alpha 等价。替换与归约在 alpha 等价下必须保持一致，否则同一个函数的两种写法会得到不同结果。

> **定义 2.1（自由变量）**
>
> \(FV(x) = \{x\}\)，\(FV(\lambda x. M) = FV(M) \setminus \{x\}\)，\(FV(M N) = FV(M) \cup  FV(N)\)。

> **定义 2.2（约束变量）**
>
> \(BV(x) = \varnothing\)，\(BV(\lambda x. M) = BV(M) \cup  \{x\}\)，\(BV(M N) = BV(M) \cup  BV(N)\)。

> **例 2.3**
>
> \(\lambda x. x y\) 中 \(x\) 的两次出现都被约束，\(y\) 自由。\(\lambda x. (\lambda x. x) x\) 中内层 \(x\) 约束内层出现，外层 \(x\) 约束外层出现，同名变量可以有不同的绑定关系。

> **定义 2.4（闭项与组合子）**
>
> 若 \(FV(M) = \varnothing\)，称 \(M\) 为闭项。闭项也称为组合子。

> **定义 2.5（重命名）**
>
> 设 \(y\) 不在 \(M\) 中出现。把 \(\lambda x. M\) 中 \(x\) 的自由出现全部换成 \(y\)，得到 \(\lambda y. M'\)，称这一步为一次重命名。重命名只改变绑定名的选择，不改变绑定关系。

> **定义 2.6（alpha 等价）**
>
> \(\equiv_\alpha\) 是由重命名生成的最小同余关系：若 \(M \equiv_\alpha N\)，则 \(\lambda x. M \equiv_\alpha \lambda x. N\)，\(M L \equiv_\alpha N L\)，\(L M \equiv_\alpha L N\)。

> **引理 2.7**
>
> \(\equiv_\alpha\) 是等价关系。

证明　自反与传递由生成方式直接得到。对称性：一次重命名的逆仍是一次重命名，因为新名字在换名后的项中只出现在被换的位置，换回原名字即可。

> **例 2.8**
>
> \(\lambda x. x \equiv_\alpha \lambda y. y\)，\(\lambda x y. x y \equiv_\alpha \lambda a b. a b\)，而 \(\lambda x y. x y \not\equiv_\alpha \lambda x y. y x\)。

> **命题 2.9（代表元）**
>
> 每个项 alpha 等价于一个代表元，其中约束变量互不相同，且都不等于任何自由变量。

证明　对项的结构归纳。抽象情形取一个未出现过的变量重命名。应用情形先分别取两个子项的代表元，再对冲突的约束变量重命名；变量集无穷，新变量总能取到。

> **注 2.10（Barendregt 约定）**
>
> 后文默认所讨论的项已是命题 2.9 的代表元：约束变量互不相同，且不等于自由变量；需要新变量时取未出现过的符号。该约定只影响书写，因为 alpha 等价的项在归约下逐步对应。

> **注 2.11（另一种做法）**
>
> 也可以取消变量名，用指标表示绑定距离（第 14.3 节）。届时 alpha 等价变成语法相等，代价是项不再易读。

---

## 3. 替换

> **定义 3.1（替换）**
>
> 项 \(M\) 中对变量 \(x\) 的替换 \(M[x:=N]\) 递归定义如下：
>
> - 若 \(x \notin FV(M)\)，则 \(M[x:=N] = M\)。
> - \(x[x:=N] = N\)。
> - \(y[x:=N] = y\)，当 \(y \ne x\)。
> - \((M L)\,[x:=N] = (M[x:=N])(L[x:=N])\)。
> - \((\lambda y. M)\,[x:=N] = \lambda y. (M[x:=N])\)，当 \(y \ne x\) 且 \(y \notin FV(N)\)。
> - \((\lambda y. M)\,[x:=N] = \lambda y'. (M[y:=y'])\,[x:=N]\)，当 \(y \ne x\) 且 \(y \in FV(N)\)，其中 \(y'\) 不在 \(M\) 与 \(N\) 中出现。

> **例 3.2（捕获）**
>
> 设 \(N = y\)。若直接按名字替换，\((\lambda y. x y)\,[x:=y]\) 会得到 \(\lambda y. y y\)，其中 \(y\) 的含义被改变。按定义 3.1 的最后一条，取未出现的 \(y'\)，结果是 \(\lambda y'. y y'\)。

> **引理 3.3（替换后的自由变量）**
>
> 若 \(x \in FV(M)\)，则 \(FV(M[x:=N]) = (FV(M) \setminus \{x\}) \cup  FV(N)\)；若 \(x \notin FV(M)\)，则 \(M[x:=N] = M\)。

证明　对 \(M\) 的结构归纳。变量情形直接计算。应用情形由归纳假设与并集运算得到。抽象情形分为 \(y = x\) 与需要重命名两种，重命名不改变自由变量集。

> **引理 3.4（替换引理）**
>
> 在 Barendregt 约定下，若 \(x \ne y\) 且 \(x \notin FV(L)\)，则
>
> \(M[x:=N][y:=L] = M[y:=L][x:=N[y:=L]]\)。

证明　对 \(M\) 的结构归纳。变量情形分 \(x\)、\(y\) 与其他变量三种，逐一代入即得。应用情形由归纳假设。抽象情形设 \(M = \lambda z. P\)，约定给出 \(z\) 与 \(x, y\) 不同，且 \(z \notin FV(N) \cup  FV(L)\)，两次替换都直接进入体内，由归纳假设得到结论。

> **引理 3.5（替换与 alpha 相容）**
>
> 若 \(M \equiv_\alpha M'\)，则 \(M[x:=N] \equiv_\alpha M'[x:=N]\)。

证明　对重命名的次数归纳。一次重命名只改变绑定名，替换作用于同一位置，结果仍只差一次重命名。

> **注 3.6（实现的代价）**
>
> 替换会复制参数，嵌套替换使项的大小快速膨胀。第 14 章用环境与闭包回避复制，用 de Bruijn 指标回避捕获。

---

## 4. beta 归约

> **定义 4.1（可归约表达式）**
>
> 形如 \((\lambda x. M) N\) 的项称为可归约表达式（redex）。它的收缩项称为 contractum，即 \(M[x:=N]\)。

> **定义 4.2（一步归约）**
>
> 一步 beta 归约 \(\to_\beta\) 是满足下列规则的最小关系：
>
> - \((\lambda x. M) N \to_\beta M[x:=N]\)。
> - 若 \(M \to_\beta M'\)，则 \(M L \to_\beta M' L\)、\(L M \to_\beta L M'\)、\(\lambda x. M \to_\beta \lambda x. M'\)。

> **定义 4.3（多步归约与等价）**
>
> \(\twoheadrightarrow_\beta\) 是 \(\to_\beta\) 的自反传递闭包；\(=_\beta\) 是 \(\twoheadrightarrow_\beta\) 的对称、自反、传递闭包。

> **例 4.4（基本计算）**
>
> \((\lambda x. x) y \to_\beta y\)，\((\lambda x y. x) M N \twoheadrightarrow_\beta M\)，\((\lambda f x. f (f x)) g a \twoheadrightarrow_\beta g (g a)\)。

> **例 4.5（自应用）**
>
> \(\omega = \lambda x. x x\)，\(\Omega = \omega \omega\)。\(\Omega\) 收缩一次根 redex 得到 \(\omega \omega\)，即自身，因此归约不终止。

> **定义 4.6（范式与规范化）**
>
> 不含 redex 的项称为范式。若存在范式 \(N\) 使 \(M \twoheadrightarrow_\beta N\)，称 \(M\) 可规范化；若从 \(M\) 出发的每个归约序列都有限，称 \(M\) 强规范化。

> **例 4.7**
>
> \(\lambda x. x\) 与 \(\lambda x. x (y z)\) 是范式。\(\lambda x. (\lambda y. y) x\) 不是范式，它归约到 \(\lambda x. x\)。\(\Omega\) 没有范式。

> **定义 4.8（头位置与头归约）**
>
> 把项写成 \(\lambda x_1 \ldots x_n. N M_1 \ldots M_m\)，其中 \(n\) 极大，\(N\) 不是应用。若 \(N\) 是变量，称 \(M\) 处于头范式。若 \(N = \lambda y. P\)，此时 \(m \ge 1\)，称 \((\lambda y. P) M_1\) 为头 redex，对它的归约称为头归约。

> **定义 4.9（弱头范式）**
>
> 若项是抽象，或形如 \(x M_1 \ldots M_m\) 且 \(x\) 是变量，称它处于弱头范式。弱归约不进入抽象体，在弱头范式处停止。

> **例 4.10**
>
> \(\lambda x. (\lambda y. y) x\) 处于弱头范式，尚未达到头范式：头归约把它化为 \(\lambda x. x\)。\(\Omega\) 既不是头范式也不是弱头范式。

> **例 4.11（路径依赖）**
>
> 设 \(K = \lambda x y. x\)，\(I = \lambda x. x\)。\(K I \Omega\) 既可以先收缩根 redex，两步得到 \(I\)，也可以收缩参数中的 \(\Omega\)，后者永远停在 \(K I \Omega\) 上。范式存在不保证每条序列都终止，第 6 章讨论保证终止的策略。

---

## 5. 汇合性

归约可以走不同的路。汇合性说明不同路径的结果总能统一，这是「计算结果与归约顺序无关」的形式化，也是后面用归约定义函数值的前提。

> **定义 5.1（汇合）**
>
> 关系 \(\to\) 称为汇合，若 \(M \to^* M_1\) 且 \(M \to^* M_2\) 时存在 \(M_3\) 使 \(M_1 \to^* M_3\) 且 \(M_2 \to^* M_3\)，其中 \(\to^*\) 是 \(\to\) 的自反传递闭包。若只要求 \(M \to M_1\) 与 \(M \to M_2\) 可以汇合，则称局部汇合。

> **定理 5.2（Church–Rosser）**
>
> \(\to_\beta\) 汇合。等价地，若 \(M =_\beta N\)，则存在 \(L\) 使 \(M \twoheadrightarrow_\beta L\) 且 \(N \twoheadrightarrow_\beta L\)。

> **注 5.3（证明方法）**
>
> 终止关系上，局部汇合蕴含汇合（Newman 引理）。\(\to_\beta\) 不终止，该引理不适用。下面的证明改用并行归约，它把一步之内的多处归约合并成一步，从而直接具有菱形性质。

> **定义 5.4（并行归约）**
>
> 关系 \(\Rightarrow\) 是满足下列规则的最小关系：
>
> - \(x \Rightarrow x\)。
> - 若 \(M \Rightarrow M'\)，则 \(\lambda x. M \Rightarrow \lambda x. M'\)。
> - 若 \(M \Rightarrow M'\) 且 \(N \Rightarrow N'\)，则 \(M N \Rightarrow M' N'\)。
> - 若 \(M \Rightarrow M'\) 且 \(N \Rightarrow N'\)，则 \((\lambda x. M) N \Rightarrow M'[x:=N']\)。

> **引理 5.5（与 beta 的关系）**
>
> \(M \Rightarrow M\)；\(M \Rightarrow M'\) 蕴含 \(M \twoheadrightarrow_\beta M'\)；\(M \to_\beta M'\) 蕴含 \(M \Rightarrow M'\)。

证明　前两条对 \(\Rightarrow\) 的推导归纳。

第三条对 \(M\) 的结构归纳。若一步归约在根位置，则 \(M = (\lambda x. P) Q\)，\(M' = P[x:=Q]\)，由自反性 \(P \Rightarrow P\)、\(Q \Rightarrow Q\)，用第四条规则得 \(M \Rightarrow M'\)。若归约在函数部分或参数中，用第三条规则与归纳假设。若归约在抽象体内，用第二条规则。

> **引理 5.6（并行替换）**
>
> 若 \(M \Rightarrow M'\) 且 \(N \Rightarrow N'\)，则 \(M[x:=N] \Rightarrow M'[x:=N']\)。

证明　对 \(M\) 的结构归纳。变量情形分 \(x\) 与其他变量。应用情形由归纳假设与第三条规则。抽象情形分绑定变量是 \(x\)、绑定变量 \(y \ne x\) 且 \(y \notin FV(N) \cup  FV(N')\)、以及其余情形。前两种由归纳假设直接得到；第三种在全局的 Barendregt 约定下不会出现，若出现，先对 \(M\) 做一次重命名。

> **引理 5.7（菱形性质）**
>
> 若 \(M \Rightarrow M_1\) 且 \(M \Rightarrow M_2\)，则存在 \(M_3\) 使 \(M_1 \Rightarrow M_3\) 且 \(M_2 \Rightarrow M_3\)。

证明　对 \(M\) 的结构归纳，按两条推导最后一步使用的规则分情形。

\(M = x\) 时两条推导的结论都是 \(x \Rightarrow x\)，取 \(M_3 = x\)。

\(M = \lambda x. P\) 时 \(M_1 = \lambda x. P_1\)，\(M_2 = \lambda x. P_2\)，对 \(P\) 用归纳假设得 \(P_3\)，取 \(\lambda x. P_3\)。

\(M = P Q\) 时分三种。

第一种，两条推导都用第三条规则。\(M_1 = P_1 Q_1\)，\(M_2 = P_2 Q_2\)，对 \(P\) 与 \(Q\) 分别用归纳假设得 \(P_3\) 与 \(Q_3\)，取 \(P_3 Q_3\)。

第二种，一条用第四条规则，另一条用第三条规则。设 \(M_1 = P_1[x:=Q_1]\) 来自第四条规则，\(M_2 = P_2 Q_2\) 来自第三条规则，此处 \(M = (\lambda x. P) Q\)。由归纳假设得 \(P_3\) 与 \(Q_3\)。于是 \(M_2 = (\lambda x. P_2) Q_2 \Rightarrow P_3[x:=Q_3]\) 由第四条规则，而 \(M_1 \Rightarrow P_3[x:=Q_3]\) 由引理 5.6。

第三种，两条都用第四条规则。\(M_1 = P_1[x:=Q_1]\)，\(M_2 = P_2[x:=Q_2]\)，由归纳假设与引理 5.6，两者都归约到 \(P_3[x:=Q_3]\)。

> **定理 5.8（汇合性）**
>
> \(\to_\beta\) 汇合。

证明　由引理 5.5，\(\to_\beta \subseteq  \Rightarrow \subseteq  \twoheadrightarrow_\beta\)，故 \(\Rightarrow\) 的传递闭包等于 \(\twoheadrightarrow_\beta\)。由引理 5.7，两条并行归约序列可以逐格补齐，得到 \(\Rightarrow\) 的汇合性。传递闭包保持汇合性（菱形拼接），故 \(\twoheadrightarrow_\beta\) 汇合，即 \(\to_\beta\) 汇合。

> **推论 5.9（范式唯一）**
>
> 若 \(M \twoheadrightarrow_\beta V\) 且 \(M \twoheadrightarrow_\beta W\)，其中 \(V\) 与 \(W\) 是范式，则 \(V = W\)。

证明　由汇合性存在公共后继 \(L\)，满足 \(V \twoheadrightarrow_\beta L\) 与 \(W \twoheadrightarrow_\beta L\)。范式没有归约步，故 \(V = L = W\)。

> **推论 5.10**
>
> 若 \(M =_\beta N\) 且 \(N\) 是范式，则 \(M \twoheadrightarrow_\beta N\)。

证明　由定理 5.2 取公共后继 \(L\)，使 \(M \twoheadrightarrow_\beta L\) 且 \(N \twoheadrightarrow_\beta L\)。\(N\) 是范式，故 \(L = N\)。

> **推论 5.11**
>
> 若 \(M \to_\beta M'\) 且 \(M\) 有范式，则 \(M'\) 有范式。

证明　设 \(M \twoheadrightarrow_\beta V\)。由定理 5.2，\(M'\) 与 \(V\) 有公共后继 \(L\)，于是 \(M' \twoheadrightarrow_\beta L\) 且 \(V \twoheadrightarrow_\beta L\)。\(V\) 是范式，故 \(L = V\)。

> **注 5.12（beta-eta）**
>
> 加入 \(\eta\) 规则 \(\lambda x. M x \to_\eta M\)（\(x \notin FV(M)\)）之后，\(\beta\eta\) 仍汇合，范式与等价类的唯一性照常成立。等式 \(\lambda x. M x = M\)（\(x \notin FV(M)\)）称为外延性。

---

## 6. 归约策略

汇合性说明最终结果唯一，但没有说明一条给定的归约序列何时停止。求值需要一个确定的策略。

> **定义 6.1（策略）**
>
> 部分函数 \(S\) 称为归约策略，若 \(S(M) = M'\) 有定义时 \(M \to_\beta M'\)。若对每个有范式的 \(M\)，迭代 \(S\) 有限步到达范式，称 \(S\) 规范化。

> **定义 6.2（最左最外归约）**
>
> 策略 \(S\) 按以下顺序选择 redex：
>
> - 若 \(M = (\lambda x. P) Q\)，取根 redex，\(S(M) = P[x:=Q]\)。
> - 若 \(M = P Q\)，\(P\) 不是抽象且 \(S(P)\) 有定义，则 \(S(M) = S(P) Q\)。
> - 若 \(M = P Q\)，\(P\) 不是抽象且 \(S(P)\) 无定义，则 \(S(M) = P S(Q)\)。
> - 若 \(M = \lambda x. P\)，则 \(S(M) = \lambda x. S(P)\)。
> - 其余情形 \(S\) 无定义。

> **定理 6.3（标准化定理）**
>
> 若 \(M\) 有范式，则最左最外归约在有限步内终止于 \(M\) 的范式。

证明　第一步，最左最外归约不丢失范式。若 \(M\) 有范式且 \(M \to_\beta M'\)，由推论 5.11，\(M'\) 仍有范式，故迭代中的每一项都有范式。

第二步是标准化引理：若 \(M \twoheadrightarrow_\beta V\) 且 \(V\) 是范式，则存在一条从 \(M\) 到 \(V\) 的归约序列，其收缩次序与最左最外一致，也就是先外后内、先左后右。证明对序列长度归纳，把序列中第一个与次序不符的收缩向前交换。交换的依据有两点：位于最左最外 redex 内部的收缩，在替换之后仍对应某个收缩；位于其外部的收缩，与它互不干扰。

由第二步，最左最外序列就是那条标准序列的前缀；标准序列有限并以范式结尾，故最左最外迭代有限步停止。停止处没有 redex，是范式。

> **推论 6.4（半可判定）**
>
> 集合 \(\{M : M \text{ 有范式}\}\) 是递归可枚举的。

证明　运行最左最外归约。若 \(M\) 有范式，归约在有限步停止。

> **定义 6.5（最左最内归约）**
>
> 先归约参数到范式，再收缩根 redex，抽象体内同样递归进行。这条策略称为应用序（applicative order）。

> **命题 6.6**
>
> 应用序不规范化：\((\lambda x. I) \Omega\) 在应用序下发散，而最左最外归约得到 \(I\)。

证明　应用序先归约参数 \(\Omega\)，而 \(\Omega\) 没有范式。最左最外收缩根 redex，参数被丢弃。

> **定义 6.7（传值）**
>
> 只在参数是值时收缩 redex：\((\lambda x. M) V \to_\beta M[x:=V]\)，其中 \(V\) 是变量或抽象。求值只进行到值，不进入抽象体。

> **命题 6.8**
>
> 传值求值不规范化：\((\lambda x. I) \Omega\) 发散；取 \(F = \lambda f. f\)，\(Y F\) 在传值下也发散。

证明　第一式的参数 \(\Omega\) 不是值，传值求值先求值它，发散。第二式取 \(F = \lambda f. f\)，展开一步得到 \(F (Y F)\)，再展开一步又回到 \(Y F\)：

\[
Y F \twoheadrightarrow_\beta F (Y F) \twoheadrightarrow_\beta Y F
\]

如此循环，不终止。

> **注 6.9（传名与传需求值）**
>
> 传名（call-by-name）是最左最外归约的弱化版本：只求值到弱头范式，参数按需替换。传需求值（call-by-need）在传名基础上加入共享，避免同一参数被重复计算，终止行为与传名一致。Haskell 的惰性求值属于后者。

> **注 6.10（策略的比较）**
>
> 四种策略的对照如下。

| 策略 | 选择顺序 | 范式存在时 | 常见载体 |
| --- | --- | --- | --- |
| 最左最外 | 根位置优先 | 必终止 | 符号计算、传名 |
| 最左最内 | 参数优先 | 可能发散 | 严格语言的内部求值 |
| 传值 | 只收缩参数为值的 redex | 可能发散 | OCaml、Scheme |
| 传需求值 | 传名加共享 | 必终止 | Haskell |

> **注 6.11（代价）**
>
> 最左最外在终止性上最优，代价是重复计算：参数代入多少处就被计算多少次。传需求值用共享消除重复，同时保留终止性。带副作用的语言还要考虑求值顺序，顺序决定可观察行为，纯演算中这种考虑不存在。

---

## 7. 不动点与递归

递归定义在语法上是自指，不动点定理把自指变成合法的项。

> **定理 7.1（不动点定理）**
>
> 对任意项 \(F\)，存在项 \(M\) 使 \(M \to_\beta F M\)。

证明　取 \(M = (\lambda x. F (x x))(\lambda x. F (x x))\)，收缩根 redex：

\[
M \to_\beta F ((\lambda x. F (x x))(\lambda x. F (x x))) = F M
\]

> **定义 7.2（不动点组合子）**
>
> 项 \(Y\) 若满足 \(Y F =_\beta F (Y F)\) 对一切 \(F\) 成立，称为不动点组合子。标准取法是 \(Y = \lambda f. (\lambda x. f (x x))(\lambda x. f (x x))\)。

> **命题 7.3**
>
> \(Y F \twoheadrightarrow_\beta F (Y F)\)。

证明　两步归约：
\[
Y F \to_\beta (\lambda x. F (x x))(\lambda x. F (x x)) \to_\beta F (Y F)
\]

> **例 7.4（图灵组合子）**
>
> \(\Theta = (\lambda x y. y (x x y))(\lambda x y. y (x x y))\) 满足 \(\Theta F \twoheadrightarrow_\beta F (\Theta F)\)。它在传值求值下同样可用：展开只需要参数是值。

> **例 7.5（Z 组合子）**
>
> \(Z = \lambda f. (\lambda x. f (\lambda v. x x v))(\lambda x. f (\lambda v. x x v))\)，满足 \(Z F \twoheadrightarrow_\beta F (\lambda v. Z F v)\)。

> **注 7.6（递归定义）**
>
> 方程 \(f = F f\) 的解是 \(Y F\)。展开一次，\(f\) 被替换成 \(Y F\) 的副本，递归调用出现在需要它的位置。阶乘、表长度这类定义都写成这个形状，其中判零、前驱与乘法是第 8 章的组合子。

> **注 7.7（不动点不唯一）**
>
> 不动点方程可能有多解。\(F = \lambda x. x\) 的每个项都是不动点。\(Y\) 给出的是可展开的解：\(Y F\) 能通过归约不断展开出 \(F\) 的新副本。在标准的论域模型中，\(Y\) 的解释是连续函数的最小不动点。

> **注 7.8（与自指）**
>
> 不动点定理是第二递归定理在 lambda 演算中的形式。它把关于自身的问题化为某个函数的不动点。第 11 章的自解释器与第 12 章的不一致都依赖它。

---

## 8. 布尔、序对与自然数

语法里没有数据。编码的思路是把值表示成等待观察者的项：布尔值接受两个分支并选择一个，自然数接受一个函数与一个初值并迭代。

### 8.1 布尔与序对

> **定义 8.1（Church 布尔）**
>
> \(\mathrm{TRUE} = \lambda t f. t\)，\(\mathrm{FALSE} = \lambda t f. f\)，\(\mathrm{IF} = \lambda b t f. b\, t\, f\)。

> **命题 8.2**
>
> \(\mathrm{IF}\, \mathrm{TRUE}\, M\, N \twoheadrightarrow_\beta M\)，\(\mathrm{IF}\, \mathrm{FALSE}\, M\, N \twoheadrightarrow_\beta N\)。

证明　两式都化为选择分支的一串归约。以第一式为例，\(\mathrm{IF}\, \mathrm{TRUE}\, M\, N \twoheadrightarrow_\beta \mathrm{TRUE}\, M\, N \twoheadrightarrow_\beta M\)。

> **定义 8.3（序对）**
>
> \(\mathrm{PAIR} = \lambda x y f. f x y\)，\(\mathrm{FST} = \lambda p. p\, \mathrm{TRUE}\)，\(\mathrm{SND} = \lambda p. p\, \mathrm{FALSE}\)。

> **命题 8.4**
>
> \(\mathrm{FST}\, (\mathrm{PAIR}\, M\, N) \twoheadrightarrow_\beta M\)，\(\mathrm{SND}\, (\mathrm{PAIR}\, M\, N) \twoheadrightarrow_\beta N\)。

证明　\(\mathrm{FST} (\mathrm{PAIR} M N) \to_\beta \mathrm{PAIR} M N\, \mathrm{TRUE} \to_\beta \mathrm{TRUE} M N \to_\beta M\)。

### 8.2 自然数

> **定义 8.5（Church 数）**
>
> \(c_n = \lambda f x. f^n x\)，即 \(c_0 = \lambda f x. x\)，\(c_1 = \lambda f x. f x\)，\(c_2 = \lambda f x. f (f x)\)，依此类推。

> **定义 8.6（算术）**
>
> \(\mathrm{SUCC} = \lambda n f x. f (n f x)\)，\(\mathrm{PLUS} = \lambda m n f x. m f (n f x)\)，\(\mathrm{MULT} = \lambda m n f. m (n f)\)，\(\mathrm{EXP} = \lambda m n. n m\)。

> **命题 8.7**
>
> \(\mathrm{SUCC}\, c_n =_\beta c_{n+1}\)，\(\mathrm{PLUS}\, c_m\, c_n =_\beta c_{m+n}\)，\(\mathrm{MULT}\, c_m\, c_n =_\beta c_{mn}\)，\(\mathrm{EXP}\, c_m\, c_n =_\beta c_{m^n}\)。

证明　\(\mathrm{SUCC}\, c_n \twoheadrightarrow_\beta \lambda f x. f (c_n f x) = c_{n+1}\)。加法把两个迭代串接：

\[
\mathrm{PLUS}\, c_m\, c_n \twoheadrightarrow_\beta \lambda f x. c_m f (c_n f x) \twoheadrightarrow_\beta \lambda f x. f^m (f^n x) = c_{m+n}
\]

\(\mathrm{MULT}\, c_m\, c_n\) 把 \(n\) 次迭代执行 \(m\) 次，得 \(f^{mn}\)。\(\mathrm{EXP}\, c_m\, c_n = c_n c_m\) 把 \(m\) 次迭代执行 \(n\) 次，得 \(f^{m^n}\)。

> **定义 8.8（判零）**
>
> \(\mathrm{ISZERO} = \lambda n. n (\lambda x. \mathrm{FALSE})\, \mathrm{TRUE}\)。

> **命题 8.9**
>
> \(\mathrm{ISZERO}\, c_0 \twoheadrightarrow_\beta \mathrm{TRUE}\)，\(\mathrm{ISZERO}\, c_{n+1} \twoheadrightarrow_\beta \mathrm{FALSE}\)。

证明　\(c_0 (\lambda x. \mathrm{FALSE}) \mathrm{TRUE} \twoheadrightarrow_\beta \mathrm{TRUE}\)。对 \(n \ge 0\)，\(c_{n+1} (\lambda x. \mathrm{FALSE}) \mathrm{TRUE}\) 把常函数 \(\lambda x. \mathrm{FALSE}\) 作用 \(n+1\) 次，结果都是 \(\mathrm{FALSE}\)。

> **定义 8.10（前驱）**
>
> \(\mathrm{PRED} = \lambda n f x. n (\lambda g h. h (g f)) (\lambda u. x) (\lambda u. u)\)。

> **命题 8.11**
>
> \(\mathrm{PRED}\, c_0 =_\beta c_0\)，\(\mathrm{PRED}\, c_{n+1} =_\beta c_n\)。

证明　记 \(H = \lambda g h. h (g f)\)。对 \(n \ge 1\) 归纳可得

\[
n H (\lambda u. x) \twoheadrightarrow_\beta \lambda h. h (f^{n-1} x)
\]

而 \(0 H (\lambda u. x)\) 就是 \(\lambda u. x\)。把两者作用于 \(\lambda u. u\)：前者给出 \(f^{n-1} x\)，后者给出 \(x\)。于是

\[
\mathrm{PRED}\, c_n = \lambda f x. f^{\max(n-1, 0)} x
\]

即 \(c_{\max(n-1,0)}\)。

> **定义 8.12（截断减法）**
>
> \(\mathrm{MONUS} = \lambda m n. n\, \mathrm{PRED}\, m\)，满足 \(\mathrm{MONUS}\, c_m\, c_n =_\beta c_{\max(m-n,0)}\)。

### 8.3 递归函数

Church 数把迭代变成原始操作，配合不动点组合子就能写出一般递归。

> **例 8.13（阶乘）**
>
> 令 \(F = \lambda f n. \mathrm{ISZERO}\, n\, c_1\, (\mathrm{MULT}\, n\, (f\, (\mathrm{PRED}\, n)))\)，\(\mathrm{FACT} = Y F\)。\(n = 0\) 时返回 \(c_1\)，否则返回 \(n\) 与 \(f(n-1)\) 的乘积。\(\mathrm{FACT}\, c_3 \twoheadrightarrow_\beta c_6\)。

> **注 8.14（原始递归）**
>
> 原始递归模式 \(f(0, \vec{m}) = g(\vec{m})\) 与 \(f(n+1, \vec{m}) = h(n, f(n, \vec{m}), \vec{m})\) 可以写成以自身为参数的项，再用 \(Y\) 取不动点。极小化 \(\mu\) 用从零开始的搜索实现，搜索到判零为真为止，搜索本身也是不动点。第 11 章说明这条路线覆盖全部部分递归函数。

> **注 8.15（判零与分支）**
>
> \(\mathrm{ISZERO}\, n\, A\, B\) 是常用的条件表达式：\(n = 0\) 时得 \(A\)，否则得 \(B\)。它把判定与分支合成一处，后面的递归定义都按这个形式书写。

---

## 9. 列表与编码

列表的 Church 编码是右折叠。Scott 编码把构造子与模式匹配直接写成项。两者都能表示同一类数据，观察的代价不同。

### 9.1 Church 列表

> **定义 9.1**
>
> \(\mathrm{NIL} = \lambda c n. n\)，\(\mathrm{CONS} = \lambda h t c n. c\, h\, (t\, c\, n)\)，\(\mathrm{ISNIL} = \lambda l. l\, (\lambda h t. \mathrm{FALSE})\, \mathrm{TRUE}\)，\(\mathrm{HEAD} = \lambda l. l\, (\lambda h t. h)\, \Omega\)。

> **例 9.2**
>
> \(L = \mathrm{CONS}\, c_1\, (\mathrm{CONS}\, c_2\, (\mathrm{CONS}\, c_3\, \mathrm{NIL}))\) 表示三元列表。\(\mathrm{ISNIL}\, L \twoheadrightarrow_\beta \mathrm{FALSE}\)，\(\mathrm{HEAD}\, L \twoheadrightarrow_\beta c_1\)，而 \(L\, c\, n \twoheadrightarrow_\beta c\, c_1\, (c\, c_2\, (c\, c_3\, n))\)。

> **注 9.3（折叠的局限）**
>
> Church 列表只暴露折叠。取头是折叠的第一步；取尾没有直接入口，因为折叠传入的是剩余部分的折叠结果，剩余部分本身没有作为参数出现。要取尾必须用序对在折叠过程中记录两侧，代价与长度成正比。

### 9.2 Scott 编码

> **定义 9.4**
>
> \(\mathrm{SNIL} = \lambda n c. n\)，\(\mathrm{SCONS} = \lambda h t n c. c\, h\, t\)，\(\mathrm{SHEAD} = \lambda l. l\, \Omega\, (\lambda h t. h)\)，\(\mathrm{STAIL} = \lambda l. l\, \Omega\, (\lambda h t. t)\)，\(\mathrm{SISNIL} = \lambda l. l\, \mathrm{TRUE}\, (\lambda h t. \mathrm{FALSE})\)。

> **命题 9.5**
>
> \(\mathrm{SISNIL}\, (\mathrm{SCONS}\, M\, N) \twoheadrightarrow_\beta \mathrm{FALSE}\)，\(\mathrm{SHEAD}\, (\mathrm{SCONS}\, M\, N) \twoheadrightarrow_\beta M\)，\(\mathrm{STAIL}\, (\mathrm{SCONS}\, M\, N) \twoheadrightarrow_\beta N\)。

证明　三者都把两个分支传给构造子，构造子选中第二个分支并把字段作为参数，一次选择之后不再遍历。

> **注 9.6（Scott 数）**
>
> 自然数也可以按同样方式编码：\(s_0 = \lambda z s. z\)，\(s_{n+1} = \lambda z s. s\, s_n\)。判零与前驱都是常数步。Church 编码按折叠定义，Scott 编码按模式匹配定义。

> **例 9.7（对照）**
>
> 两种编码的观察代价不同，汇总如下。

| 观察 | Church 列表 | Scott 列表 |
| --- | --- | --- |
| 判空 | 折叠一次 | 一次选择 |
| 取头 | 折叠一次 | 一次选择 |
| 取尾 | 需要序对辅助，步数与长度有关 | 一次选择 |
| 表示 | 右折叠 | 构造子与分支 |

> **注 9.8（一般形式）**
>
> 两者的共同框架是 Böhm–Berarducci 编码：每个构造子对应一个参数，观察者按构造子的顺序排布。代数数据类型的编码都可以放进这个框架。在系统 F 中两种编码都能赋型；在无类型演算中两者可以互相转换。

> **注 9.9（编码的代价）**
>
> 编码是纯语法对象，没有共享与原地更新，每次观察都要重建或遍历。实际语言为数据类型提供原生表示与常数时间的字段访问。编码的价值在于把数据归约到函数，使可定义性在只有三种构造的演算中讨论。

---

## 10. 组合子逻辑

变量绑定不是必需的。组合子逻辑去掉了绑定子与替换，只保留常数与应用，表达力不变。

> **定义 10.1（组合子项）**
>
> 组合子项由 \(T ::= x \mid S \mid K \mid I \mid T T\) 生成。

> **定义 10.2（弱归约）**
>
> \(I M \to M\)，\(K M N \to M\)，\(S M N L \to M L (N L)\)，并在应用的两个位置封闭。

> **定义 10.3（括号抽象）**
>
> 对变量 \(x\) 与组合子项 \(M\)：
>
> - \(\lambda^* x. x = I\)。
> - \(\lambda^* x. M = K M\)，当 \(x \notin FV(M)\)。
> - \(\lambda^* x. (M N) = S (\lambda^* x. M)(\lambda^* x. N)\)。

> **引理 10.4**
>
> \(x \notin FV(\lambda^* x. M)\)，且 \((\lambda^* x. M) N \twoheadrightarrow M[x:=N]\)。

证明　对 \(M\) 的结构归纳。\(M = x\) 时 \(I N \to N\)。\(x \notin FV(M)\) 时 \(K M N \to M = M[x:=N]\)。\(M = M_1 M_2\) 时

\[
S (\lambda^* x. M_1)(\lambda^* x. M_2) N \to (\lambda^* x. M_1) N\, ((\lambda^* x. M_2) N) \twoheadrightarrow M_1[x:=N]\, M_2[x:=N]
\]

最后一步用两次归纳假设。自由变量条件由三条规则直接验证。

> **定理 10.5（组合完备性）**
>
> 对每个项 \(M\)，存在不含 \(x\) 的组合子项 \(T\)，使 \(T N =_\beta M[x:=N]\) 对一切 \(N\) 成立。

> **定义 10.6（翻译）**
>
> \(x^\star = x\)，\((\lambda x. M)^\star = \lambda^* x. M^\star\)，\((M N)^\star = M^\star N^\star\)。

> **命题 10.7**
>
> \(M^\star =_{\beta\eta} M\)，且 \(FV(M^\star) = FV(M)\)。

证明　对 \(M\) 的结构归纳。抽象情形设 \(M = \lambda x. P\)。由引理 10.4，\((\lambda^* x. P^\star) N =_\beta P^\star[x:=N]\) 对一切 \(N\) 成立，故 \(\lambda^* x. P^\star =_{\beta\eta} \lambda x. P^\star\)；再由归纳假设 \(P^\star =_{\beta\eta} P\)，得 \((\lambda x. P)^\star =_{\beta\eta} \lambda x. P\)。应用情形是两项并列。

> **推论 10.8**
>
> \(M =_{\beta\eta} N\) 当且仅当 \(M^\star =_{\beta\eta} N^\star\)。

证明　由命题 10.7，\(M =_{\beta\eta} M^\star\) 且 \(N =_{\beta\eta} N^\star\)。若 \(M =_{\beta\eta} N\)，则 \(M^\star =_{\beta\eta} N^\star\)；反之由同一组等式传递即得。

> **注 10.9（与逻辑的对应）**
>
> \(K\) 对应公理 \(A \to  B \to  A\)，\(S\) 对应 \((A \to  B \to  C) \to  (A \to  B) \to  A \to  C\)，应用对应肯定前件。第 12 章把这个对应推广到类型与证明。

> **注 10.10（实现上的用途）**
>
> 组合子项没有绑定与替换，归约只做局部重写，适合作为图归约的中间表示。把程序翻译成超组合子之后，图归约的操作对象就是没有自由变量的项。

---

## 11. 可计算性

编码把项映到数，归约把计算变成重写。接下来讨论这套系统能算哪些函数，以及它不能判定自身的哪些性质。

> **定义 11.1（lambda 可定义）**
>
> 设 \(f: \mathbb{N}^k \rightharpoonup \mathbb{N}\) 是部分函数。若存在项 \(F\)，使对每个 \((n_1, \ldots , n_k) \in  \operatorname{dom} f\) 有 \(F\, c_{n_1} \cdots c_{n_k} =_\beta c_{f(n_1, \ldots , n_k)}\)，且对不在定义域的元组 \(F\, c_{n_1} \cdots c_{n_k}\) 没有范式，称 \(f\) 为 lambda 可定义。

> **定理 11.2（Kleene）**
>
> lambda 可定义函数恰好是部分递归函数。

> **定理 11.3（Church–Turing）**
>
> lambda 可定义函数与图灵机可计算函数一致。

证明思路　部分递归函数由零、后继、投影、复合、原始递归与极小化生成。零与后继是 \(c_0\) 与 \(\mathrm{SUCC}\)，投影是 \(\lambda x_1 \ldots x_k. x_i\)，复合是函数应用，原始递归与极小化用不动点组合子实现（第 8.3 节）。反方向把图灵机的格局编码为项，转移与停机判定都是可定义函数。

> **定理 11.4（等价性不可判定）**
>
> 不存在项 \(E\)，使对任意闭项 \(M, N\)，\(E\, \ulcorner M\urcorner\, \ulcorner N\urcorner\) 归约到 \(\mathrm{TRUE}\) 当且仅当 \(M =_\beta N\)，归约到 \(\mathrm{FALSE}\) 当且仅当 \(M \ne_\beta N\)。

证明思路　若能判定 \(=_\beta\)，就能判定停机问题。给定图灵机与输入，构造项 \(M\)，使机器停机时 \(M =_\beta I\)，不停机时 \(M\) 与 \(I\) 不等价，再比较两者。

> **定理 11.5（范式存在性不可判定）**
>
> 集合 \(\{M : M \text{ 有范式}\}\) 是递归可枚举但不可判定的。

证明　半可判定性由推论 6.4 给出。不可判定性由停机问题归约：构造项 \(M\)，使 \(M\) 有范式当且仅当给定图灵机停机。

> **定理 11.6（自解释器）**
>
> 存在项 \(E\)，使对每个闭项 \(M\) 有 \(E\, \ulcorner M\urcorner =_\beta M\)。

证明思路　解释器对项编码做结构递归，自身参数用不动点定理固定。这与定理 11.4 不矛盾：解释器计算项的值，不判定项之间的等价性。

> **定理 11.7（可解性与头范式）**
>
> 项 \(M\) 可解，即存在 \(N_1, \ldots , N_k\) 使 \(M N_1 \cdots N_k =_\beta I\)，当且仅当 \(M\) 有头范式。

> **定理 11.8（Böhm）**
>
> 若 \(M\) 与 \(N\) 是不同的闭 \(\beta\eta\) 范式，则存在上下文 \(C\) 使 \(C[M] =_\beta \mathrm{TRUE}\) 且 \(C[N] =_\beta \mathrm{FALSE}\)。

上下文是带一个洞的项，\(C[M]\) 表示把洞换成 \(M\) 的结果。

> **注 11.9（可判定性的边界）**
>
> 两个闭范式的等价性可以判定：把两者都做 \(\eta\) 归约到最短形式，再按 alpha 等价比较语法。不可判定性来自任意项，因为归约可能不终止。

> **注 11.10（强规范化）**
>
> 强规范化同样不可判定。能判定的只有受限的子类，例如简单类型项（第 12 章），或用其他条件限定的项。

---

## 12. 类型与无类型

无类型演算允许任意项应用到任意项，包括自应用。类型系统在语法之上加一层约束，排除一部分项，换取可判定性与逻辑解释。

### 12.1 简单类型

> **定义 12.1（简单类型与推导规则）**
>
> 类型由 \(A ::= o \mid A \to  A\) 生成，环境 \(\Gamma\) 是变量到类型的有穷映射。推导规则为：
>
> - 若 \(x : A \in  \Gamma\)，则 \(\Gamma \vdash x : A\)。
> - 若 \(\Gamma, x : A \vdash M : B\)，则 \(\Gamma \vdash \lambda x. M : A \to  B\)。
> - 若 \(\Gamma \vdash M : A \to  B\) 且 \(\Gamma \vdash N : A\)，则 \(\Gamma \vdash M N : B\)。

> **定理 12.2（强规范化）**
>
> 可赋简单类型的项强规范化：从它出发的每个归约序列都有限。

> **定理 12.3（不动点不可赋型）**
>
> 不存在可赋型的项 \(Y\)，使 \(Y F =_\beta F (Y F)\) 对一切 \(F\) 成立。

证明　若 \(Y\) 可赋型，则 \(Y I\) 可赋型。但 \(Y I\) 的归约不终止：收缩一次得 \((\lambda x. I (x x))(\lambda x. I (x x))\)，再收缩一次得 \(I ((\lambda x. I (x x))(\lambda x. I (x x)))\)，后一项又收缩回前一项。两个项都是 redex，故 \(Y I\) 没有范式，与定理 12.2 矛盾。

### 12.2 Curry–Howard

> **定理 12.4（Curry–Howard）**
>
> 简单类型 lambda 演算的项与直觉主义命题逻辑的证明一一对应：类型是命题，项是证明，应用是蕴含消去，抽象是蕴含引入，环境是未证明的假设。

> **注 12.5（无类型与不一致）**
>
> 把无类型项读作证明，就允许对任意命题取不动点：由定理 7.1，对每个 \(F\) 都有 \(M\) 满足 \(M =_\beta F M\)，取 \(F = \lambda b. b\, \mathrm{FALSE}\, \mathrm{TRUE}\) 就得到与自身否定等价的项。这是 Curry 悖论，无类型演算因此作为逻辑系统不一致。类型化排除这类自指；简单类型对应直觉主义蕴含片段，否定与合取需要额外的类型构造子。

### 12.3 多态与递归类型

> **定义 12.6（System F）**
>
> 类型加入全称量化：\(A ::= a \mid A \to  A \mid \forall a. A\)。项加入类型抽象与类型应用，规则为：若 \(\Gamma \vdash M : A\) 且 \(a\) 不在 \(\Gamma\) 中自由出现，则 \(\Gamma \vdash \Lambda a. M : \forall a. A\)；若 \(\Gamma \vdash M : \forall a. A\)，则 \(\Gamma \vdash M B : A[a:=B]\)。

> **注 12.7（多态编码）**
>
> System F 中 Church 编码可以赋型：\(c_n : \forall a. (a \to  a) \to  a \to  a\)，布尔是 \(\forall a. a \to  a \to  a\)。System F 强规范化（Girard），因此仍然没有不动点组合子。

> **注 12.8（递归类型）**
>
> 允许递归类型 \(D = D \to  D\) 之后，\(\Omega\) 可以赋型：\(x : D\) 时 \(x x : D\)。强规范化随之失效。无类型演算可以看作所有项共享同一个递归类型的极端情形。

---

## 13. 语义与模型

归约是语法操作，指称语义给每个项一个数学对象，使 beta 等式在对象层面成立。障碍首先出现在基数上。

> **定义 13.1（指称语义的目标）**
>
> 指称语义给每个项指定一个数学对象 \([M]\)，使 \(M =_\beta N\) 蕴含 \([M] = [N]\)，并且应用与抽象在语义层有对应的运算。

> **命题 13.2（基数障碍）**
>
> 不存在集合 \(D\)（\(\lvert D\rvert  \ge  2\)）与双射 \(D \cong  [D \to  D]\)。

证明　若存在，则 \(\lvert D\rvert  = \lvert D\rvert ^{\lvert D\rvert }\)。有限集上 \(\lvert D\rvert ^{\lvert D\rvert } \ge  2^{\lvert D\rvert } > \lvert D\rvert\)；无限集上 Cantor 定理给出 \(2^{\lvert D\rvert } > \lvert D\rvert\)，而 \(\lvert D\rvert ^{\lvert D\rvert } \ge  2^{\lvert D\rvert }\)。两种情形都矛盾。

> **注 13.3（连续性的作用）**
>
> 障碍来自「所有函数」。把函数限制为连续函数（保持定向并）之后，函数由有穷信息决定，数量可以与论域相同。Scott 在 1970 年代构造了满足 \(D \cong  [D \to  D]\) 的论域 \(D_\infty\)，以及用自然数集合构成的图模型 \(P\omega\)。

> **定理 13.4（Scott）**
>
> 存在定向完备偏序 \(D\) 与同构 \(D \cong  [D \to  D]\)，其中 \([D \to  D]\) 是连续函数空间。所有项都可以在 \(D\) 中解释，且 beta 等式成立。

> **注 13.5（模型与独立性）**
>
> 若某等式在模型中不成立，则该等式不能由 beta 推出。模型因此是证明不可推导的工具。反过来，项模型说明每个一致的 lambda 理论都有模型，语法与语义在一致性层面互相印证。

> **注 13.6（范畴视角）**
>
> 简单类型 lambda 演算与笛卡尔闭范畴对应：类型是对象，项是态射，应用是求值，抽象是幂对象的转置。无类型演算对应笛卡尔闭范畴中的 reflexive object，也就是满足「\([D \to D]\) 是 \(D\) 的收缩」的对象 \(D\)。命题 13.2 说明这样的对象在集合范畴中不存在。

---

## 14. 实现

按定义实现有两个问题：替换复制项，变量名带来捕获。先写一个按定义工作的解释器，再说明实际实现如何换掉这两处。

### 14.1 替换式解释器

`Term` 是抽象语法树，`free_vars` 对应定义 2.1，`subst` 对应定义 3.1 并包含重命名分支，`step` 对应定义 6.2 的最左最外策略，`normalize` 反复调用 `step` 直到不动点。`church` 与 `as_numeral` 用于在整数与 Church 数之间转换，便于检查编码。

```python
from dataclasses import dataclass


class Term:
    pass


@dataclass(frozen=True)
class Var(Term):
    name: str


@dataclass(frozen=True)
class Lam(Term):
    param: str
    body: Term


@dataclass(frozen=True)
class App(Term):
    fn: Term
    arg: Term


def free_vars(t: Term) -> set[str]:
    match t:
        case Var(name):
            return {name}
        case Lam(param, body):
            return free_vars(body) - {param}
        case App(fn, arg):
            return free_vars(fn) | free_vars(arg)
    raise TypeError(t)


def fresh(base: str, avoid: set[str]) -> str:
    name = base
    while name in avoid:
        name += "_"
    return name


def subst(t: Term, x: str, value: Term) -> Term:
    if x not in free_vars(t):
        return t
    match t:
        case Var():
            return value
        case App(fn, arg):
            return App(subst(fn, x, value), subst(arg, x, value))
        case Lam(param, body):
            if param == x:
                return t
            if param not in free_vars(value):
                return Lam(param, subst(body, x, value))
            new = fresh(param, free_vars(value) | free_vars(body) | {x})
            renamed = subst(body, param, Var(new))
            return Lam(new, subst(renamed, x, value))
    raise TypeError(t)


def step(t: Term) -> Term | None:
    match t:
        case App(Lam(param, body), arg):
            return subst(body, param, arg)
        case App(fn, arg):
            inner = step(fn)
            if inner is not None:
                return App(inner, arg)
            inner = step(arg)
            return None if inner is None else App(fn, inner)
        case Lam(param, body):
            inner = step(body)
            return None if inner is None else Lam(param, inner)
        case Var():
            return None
    raise TypeError(t)


def normalize(t: Term) -> Term:
    while (nxt := step(t)) is not None:
        t = nxt
    return t


def church(n: int) -> Term:
    body: Term = Var("x")
    for _ in range(n):
        body = App(Var("f"), body)
    return Lam("f", Lam("x", body))


def as_numeral(t: Term) -> int | None:
    match t:
        case Lam(f, Lam(x, body)):
            count, cur = 0, body
            while isinstance(cur, App) and isinstance(cur.fn, Var) and cur.fn.name == f:
                count += 1
                cur = cur.arg
            if isinstance(cur, Var) and cur.name == x:
                return count
    return None


if __name__ == "__main__":
    succ = Lam("n", Lam("f", Lam("x", App(Var("f"), App(App(Var("n"), Var("f")), Var("x"))))))
    print(as_numeral(normalize(App(succ, church(2)))))
    capture = App(Lam("x", Lam("y", App(Var("x"), Var("y")))), Var("y"))
    print(normalize(capture))
```

运行结果的第一行是 `3`，第二行是 `Lam(param='y_', body=App(fn=Var(name='y'), arg=Var(name='y_')))`，即 \(\lambda y'. y y'\)：内层绑定名被换掉，外层的自由变量 \(y\) 保持不变。

这个实现的代价不适合实际运行。每次替换都重建参数，参数被复制到多处，项的大小随之快速膨胀；对 \(\Omega\)，`normalize` 不终止，与定义一致。`step` 还反复遍历整棵树，没有共享。

### 14.2 环境与闭包

> **定义 14.1（闭包）**
>
> 闭包是项与环境的配对 \(\langle M, \rho \rangle\)。环境是有穷映射，把变量送到闭包。求值按项的构造分派：变量查环境，抽象与当前环境打包成闭包，应用先求值函数部分再求值参数。

传值求值的环境把变量送到值，传名求值的环境把变量送到未求值的 thunk。环境省掉了替换，也就省掉了复制；同一子项只求值一次（传值）或按需求值（传名）。

环境中的名字仍可能与被求值项中的绑定名冲突，解决办法是把绑定名唯一化，或者改用 de Bruijn 指标。

抽象机把这套过程显式化。SECD 机器把控制、环境、继续与数据栈分开；CEK 机器分成控制、环境与继续三部分；Krivine 机器用栈保存参数，只做传名的弱头归约。显式化之后，求值不再依赖宿主语言的调用栈，尾调用与空间行为都可以按结构分析。

### 14.3 de Bruijn 指标

取消变量名，用指标表示绑定距离：

\[
M ::= n \mid \lambda. M \mid M M
\]

其中 \(n\) 是非负整数，表示从内向外数第 \(n\) 个绑定子。定义平移与替换：

\[
\uparrow^d_c(k) = \begin{cases} k + d, & k \ge  c, \\ k, & k < c \end{cases}
\]

\[
\uparrow^d_c(\lambda. M) = \lambda. \uparrow^d_{c+1}(M), \qquad \uparrow^d_c(M N) = (\uparrow^d_c M)(\uparrow^d_c N)
\]

\[
[j \mapsto N]\,k = \begin{cases} N, & k = j, \\ k, & k \ne  j \end{cases}, \qquad [j \mapsto N](\lambda. M) = \lambda. [j+1 \mapsto \uparrow^1_0 N]\,M
\]

归约规则为

\[
(\lambda. M) N \to \uparrow^{-1}_0 ([0 \mapsto \uparrow^1_0 N]\,M)
\]

参数先上移一位，避免它内部的自由指标被新绑定捕获；替换完成后，结果中的自由指标下移一位，去掉被消耗的绑定。\(\uparrow^{-1}_0\) 在 0 处没有定义，实现时要求结果中不出现游离的 0 指标。

改用指标之后，alpha 等价变成语法相等，捕获问题消失，代价是指标不可读，打印时需要重新分配名字。折中方案是局部无名：自由变量保留名字，约束变量用指标。另一种做法是 HOAS，用宿主语言的函数表示抽象，依赖类型的实现常用。

### 14.4 图归约与惰性

替换式与环境式解释器都把项看成树。图归约把共享的子项表示成同一个节点，归约就地改写节点，参数的副本因此消失。

传需求值在图归约上实现为更新：thunk 求值后把节点改成间接节点，指向结果。同一个 thunk 只计算一次，计算时机仍由使用决定。GHC 的 STG 机器是这条路线上的工业实现，它以超组合子为单位做图归约，把惰性求值的开销控制在常数因子内。

规范化的实现还有一条路线：先把项求值到语义域中的值，再把值读回范式，称为 normalization by evaluation。读回时要重新分配名字，因此仍然依赖第 14.3 节的名字处理技术。

### 14.5 检查方法

归约系统是可执行的规范，实现与规范的一致性可以用几类检查维持。

- 捕获检查：例 3.2 的项必须化为 \(\lambda y'. y y'\)，不能化为 \(\lambda y. y y\)。
- 编码检查：\(\mathrm{PRED}\, c_0\) 与 \(\mathrm{PRED}\, c_3\) 的结果，\(\mathrm{FACT}\, c_3\) 是否等于 \(c_6\)。
- 不变量：`normalize` 的结果不含 redex；归约保持自由变量集；替换后的项与替换前的项规模满足预期关系。
- 差分检查：替换式与环境式实现比较同一批项的结果，输入用随机生成的项，覆盖绑定、捕获与自应用。

---

## 15. 与编程语言的关系

### 15.1 核心语法

变量、抽象与应用是每种函数式语言的核心。`let`、`where`、多参数定义与模式匹配都可以翻译到这三样构造；编译器在核心语言上做优化，优化规则按这三样构造陈述。

柯里化来自抽象的一元性：多参数函数是嵌套的一元抽象，部分应用是只给前几个参数。类型系统把这一层结构显式化，函数类型写成 \(A \to B\)。

### 15.2 求值策略

Haskell 默认传需求值，OCaml 与 Scheme 传值。策略决定程序在什么时机计算、重复计算多少次，也决定带副作用的代码以什么顺序执行。

惰性与副作用混用时，求值顺序不可预测，因此 Haskell 用 monad 把顺序显式化。严格性标注 `!` 让指定位置按传值求值，用于控制空间行为。

### 15.3 递归与数据

`let rec` 与 `fix` 是不动点的语法形式。类型化语言中 `fix` 只能用于 \(A \to A\) 这类类型，因为不动点组合子在简单类型下不可赋型（定理 12.3）。

`foldr` 就是列表的 Church 编码。原生数据类型与编码各有取舍：原生表示有常数时间的字段访问，编码便于证明与融合优化。融合把连续的折叠与构造合并成一次遍历，消除中间结构。

### 15.4 类型系统谱系

无类型演算是最粗的一层，所有项都合法。简单类型（ML 的基础）排除自应用，换来强规范化。多态（System F 及其受限形式 Hindley–Milner）允许类型参数化。依赖类型把类型写成项，可以在类型中表达性质与证明。

每加一层约束，可定义的项就少一些，可证明的性质就多一些。强规范化在简单类型与 System F 中成立，在递归类型与无类型演算中失效。

### 15.5 语义工具

操作语义用小步或大步规则描述求值，抽象机是它的可实现形式。指称语义用论域解释类型与项，适合证明程序等价。逻辑关系把类型解释成关系，用于证明强规范化、参数性与编译优化的正确性。

---

## 参考

### 论文

- Church, A. An unsolvable problem of elementary number theory. American Journal of Mathematics, 58:345–363, 1936.
- Church, A., Rosser, J. B. Some properties of conversion. Transactions of the American Mathematical Society, 39:472–482, 1936.
- Turing, A. M. Computability and lambda-definability. Journal of Symbolic Logic, 2:153–163, 1937.
- Kleene, S. C. Lambda-definability and recursiveness. Duke Mathematical Journal, 2:340–353, 1936.
- Böhm, C. Alcune proprietà delle forme beta-eta-normali nel lambda-calcolo. 技术报告, 1968.
- Wadsworth, C. P. Semantics and pragmatics of the lambda-calculus. 博士论文, University of Oxford, 1971.
- de Bruijn, N. G. Lambda calculus notation with nameless dummies. Indagationes Mathematicae, 34:381–392, 1972.
- Plotkin, G. D. Call-by-name, call-by-value and the lambda-calculus. Theoretical Computer Science, 1(2):125–159, 1975.
- Scott, D. Continuous lattices. Lecture Notes in Mathematics 274, 1972.
- Scott, D. Data types as lattices. SIAM Journal on Computing, 5(3):522–587, 1976.
- Tait, W. W. Intensional interpretations of functionals of finite type I. Journal of Symbolic Logic, 32:198–212, 1967.
- Girard, J.-Y. Interprétation fonctionnelle et élimination des coupures de l'arithmétique d'ordre supérieur. 博士论文, Université Paris VII, 1972.

### 教材

- Barendregt, H. P. The Lambda Calculus: Its Syntax and Semantics. 修订版, North-Holland, 1984.
- Hindley, J. R., Seldin, J. P. Lambda-Calculus and Combinators: An Introduction. 第 2 版, Cambridge University Press, 2008.
- Pierce, B. C. Types and Programming Languages. MIT Press, 2002.
- Sørensen, M. H., Urzyczyn, P. Lectures on the Curry–Howard Isomorphism. Elsevier, 2006.
- Lambek, J., Scott, P. J. Introduction to Higher Order Categorical Logic. Cambridge University Press, 1986.
- Krivine, J.-L. Lambda-Calculus, Types and Models. Ellis Horwood, 1993.
- Selinger, P. Lecture notes on the lambda calculus. Dalhousie University, 2008.

### 读法

入门先读 Selinger 的讲义，它把语法、归约、可计算性与类型串成一条线，篇幅也最短。接着读 Hindley 与 Seldin 的教材，例子与习题较多。类型系统部分读 Pierce 的教材，实现部分可以配合第 14 章的解释器。

Barendregt 的专著是标准参考，覆盖转换、归约、理论、模型与可解性，适合在掌握基础之后按定理查阅。Krivine 的书偏重证明与抽象机，Lambek 与 Scott 的书处理范畴语义。
