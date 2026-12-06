---
title: 分层空间的分解同调
tag: 笔记
author: [SimplicialCat](SimplicialCat.md)
---

参考文献: [Ayala–Francis–Tanaka, Factorization homology of stratified spaces](AyalaFrancisTanakaFact.md)

合集: [](mfd-cat.md)

## 引言



## 1. 回顾

本文建立在前文 [AFT](AyalaFrancisTanaka.md) 的基础上. 相关笔记: [](strat-cat.md)

### 1.1 分层空间

锥光滑分层空间, 以及这种空间之间的开嵌入, 构成子范畴
$$
\mathsf{Snglr}\to\mathsf{Strat}.
$$
这个名字沿用了 "带奇点流形" (singular manifold), 意指这种分层空间是流形的带奇点推广.

提到这两个范畴时我们将默认指 $(\infty,1)$-范畴版本, 即关于 $\mathbb{R}$ 局部化的版本.

基元的全子范畴 $\mathsf{Bsc}\hookrightarrow\mathsf{Snglr}$ 包含所有的奇点类型, 即形如 $\mathbb{R}^i \times C(Z)$ 的对象, 其中 $Z$ 是更低维数的基元, $C(Z)$ 是 $Z$ 上的开[锥](锥(拓扑学).md).

**例**. $\mathsf{Bsc}$ 包含如下对象.

<img src="/assets/basic-singularity-types.svg" alt="" width="600" style="display:block; margin:auto;">

分层空间的**入路范畴** (enter-path category) 定义为基元的全子范畴的[脉](脉.md)
$$
\mathsf{Snglr}\to\mathsf{Psh}(\mathsf{Bsc}).
$$
这里称之为范畴是因为范畴确实可视为 $\mathsf{Bsc}$ 上某种预层. 我们也可通过[反直化](直化.md)将其视为 $\mathsf{Bsc}$ 上的右纤维化.

一般地, $\mathsf{Bsc}$ 上的一个预层 $\mathcal B$ 对应的右纤维化也记作 $\mathcal B\to\mathsf{Bsc}$, 又称为一个基元范畴 (category of basics). 这可视为[切结构](切结构.md)的类比.

分层空间 $X$ 的入路范畴对应的右纤维化 $\tau_X\colon \mathsf{Entr}(X)\to\mathsf{Bsc}$ 是切丛的分类映射的类比.

分层空间 $X$ 上的一个 $\mathcal B$-结构就是一个提升
$$
\begin{array}{ccc}
 &  & \mathcal B \\
 & \nearrow & \downarrow \\
\mathsf{Entr}(X) & \underset{\tau_X}{\rightarrow} & \mathsf{Bsc}.
\end{array}
$$

我们记 $\mathsf{Mfd}(\mathcal B)$ 为带有 $\mathcal B$-结构的带奇点流形的范畴, 也即纤维积 $\mathsf{Snglr}\times_{\mathsf{Psh}(\mathsf{Bsc})}\mathsf{Psh}(\mathsf{Bsc})_{/\mathcal B}$.

范畴 $\mathsf{Mfd}(\mathcal B)$ 可视为由 $\mathcal B$ 生成的几何对象的范畴. 事实上, 这个生成过程可以明确表述如下:

- 粘领口, 也即 $[-1,1]$ 上的一个弱可构造丛 $X = X_-\times_{\mathbb{R}\times X_0} X_+$; (这包括了无交并)
- 一列开嵌入的并 $X_0\subset X_1\subset\cdots\subset X$.

称仅由粘领口生成的对象为**有限表现**的.

**注** (1.5). 本文没有涉及以 $[0,1]$ 上的弱可构造丛为态射的范畴, 如后续工作的 $\mathsf{Bun}$ ([AFR](AyalaFrancisRozenblyumStrat.md) --- 笔记见[](strat-cat.md)).

### 1.2 对称幺半范畴

设 $\mathcal D\to \mathcal M$ 为对称幺半函子, $X\in\mathcal M$. 切片 $\mathcal D_{/X}$ 虽然不是对称幺半范畴, 但具有[算畴](算畴.md)结构. 这是一个更一般的构造 (由含幺算畴的颜色范畴上的右纤维化构造新的算畴) 的特例.

## 2. 分解

### 2.1 圆盘代数

由定义, $\mathsf{Snglr}$, $\mathsf{Mfd}(\mathcal B)$ 均为对称幺半范畴. 记 $\mathsf{Disk}(\mathcal B)\hookrightarrow\mathsf{Mfd}(\mathcal B)$ 为最小的包含 $\mathcal B$ 的[对称幺半](对称幺半范畴.md)全子范畴, 其对象为 $\mathcal B$ 中有限个对象的无交并. 注意这些范畴都是包含高阶同伦信息的 $(\infty,1)$-范畴, 它们是相应 $(1,1)$-范畴的局部化, 我们始终默认讨论 $(\infty,1)$-范畴版本.

对 $\mathcal B$-结构带奇点流形 $X$, 切片 $\mathsf{Disk}(\mathcal B)_{/X}$ 和 $\mathsf{Mfd}(\mathcal B)_{/X}$ 构成[算畴](算畴.md), 也即 [$\Gamma$](Segal范畴Γ.md) 上的[弱 Segal 纤维化](弱Segal纤维化.md). 这是一般的对称幺半范畴中的道理. 我们仍用同一个记号表示算畴, 不过有一点要注意: 按作者的约定, 算畴 $\mathsf{Disk}(\mathcal B)_{/X}$ 的颜色范畴 (即 $\langle 1\rangle$ 上的纤维) 已经包含有限个对象的无交并.

**例** (光滑流形). 记 $\mathcal D_n\to\mathsf{Bsc}$ 为 $\mathbb{R}^n$ 一个对象构成的全子范畴, 即 $\mathbf{B}\mathrm{O}(n)\to\mathsf{Bsc}$. 那么 $\mathcal D_n$-结构就是 $n$ 维光滑流形结构. 简记
$$
\mathsf{Disk}_n := \mathsf{Disk}(\mathcal D_n).
$$

**例** (标架流形). 记 $\mathcal D_n^{\mathrm{fr}}\to\mathsf{Bsc}$ 为右纤维化 $1 = \mathsf{Bsc}_{/\mathbb{R}^n}\to\mathsf{Bsc}$, 对应对象 $\mathbb{R}^n$. $\mathcal D_n^{\mathrm{fr}}$-结构就是 $n$ 维标架流形结构. 简记
$$
\mathsf{Disk}_n^{\mathrm{fr}} = \mathsf{Disk}(\mathcal D_n^{\mathrm{fr}}).
$$

**命题**. $\mathsf{Disk}_n^{\mathrm{fr}}$-代数等同于 $\mathbb E_n$-代数 (但两个算畴并不等价, 因为颜色范畴不同; $\mathbb E_n$ 的颜色范畴只有一个对象).

**例** (带边流形). 记 $\mathcal D_n^{\partial}\to\mathsf{Bsc}$ 为 $\mathbb{R}^{n-1}\times\mathbb{R}_{\geq 0}$ 和 $\mathbb{R}^n$ 两个对象构成的全子范畴 (注意有开嵌入 $\mathbb{R}^n\to \mathbb R^{n-1}\times\mathbb{R}_{\geq 0}$), 那么 $\mathcal D_n^{\partial}$-结构就是 $n$ 维带边流形结构, 边界为 $(n-1)$ 维光滑流形.

**例** (带边标架流形). 记 $\mathcal D_n^{\partial,\mathrm{fr}}\to\mathsf{Bsc}$ 为 $\mathbb{R}^{n-1}\times\mathbb{R}_{\geq 0}$ 和 $\mathbb{R}^n$ 两个对象构成的全子范畴
(有**唯一**的保标架开嵌入 $\mathbb{R}^n\to \mathbb R^{n-1}\times\mathbb{R}_{\geq 0}$, 从而这个函子等价于 $\Delta^1\to\mathsf{Bsc}$),
那么 $\mathcal D_n^{\partial,\mathrm{fr}}$-结构就是 $n$ 维带边标架流形结构, 边界为 $(n-1)$ 维光滑流形. 简记
$$
\mathsf{Disk}_n^{\partial , \mathrm{fr}} = \mathsf{Disk}(\mathcal D_n^{\partial ,\mathrm{fr}}).
$$

**命题**. $\mathsf{Disk}_n^{\partial,\mathrm{fr}}$-代数等同于 "瑞士奶酪算畴" (Swiss-cheese operad) 上的代数. 该结构大致可理解为一个 $\mathbb E_n$-代数 $A$, 一个 $\mathbb E_{n-1}$-代数 $B$, 以及一个 $\mathbb E_n$-同态
$$
A \to \operatorname{End}_{\mathsf{Mod}^{\mathbb E_{n-1}}(B)}(B).
$$

### 2.2 分解同调

设 $\mathcal B$ 为任一基元范畴. 定义 $\mathcal B$-结构带奇点流形的**绝对分解同调**为[自由](自由-遗忘伴随.md)函子 (即限制的左伴随)
$$
\int_{(-)}\colon \mathsf{Alg}_{\mathsf{Disk}(\mathcal B)}(\mathcal C) \to \mathsf{Fun}^{\otimes}(\mathsf{Mfd}(\mathcal B),\mathcal C);
$$
给定 $\mathcal B$-结构带奇点流形 $X$, 定义 $X$ 上的**相对分解同调**为自由函子
$$
\int_{(-)}\colon \mathsf{Alg}_{\mathsf{Disk}(\mathcal B)_{/X}}(\mathcal C) \to \mathsf{Alg}_{\mathsf{Mfd}(\mathcal B)_{/X}} (\mathcal C).
$$

### 2.6 闭区间上的代数

