---
title: 缠结假设 (1 维)
tag: 笔记
author: [SimplicialCat](SimplicialCat.md)
---

参考文献: [](AyalaFrancisTangDim1.md)

合集: [](mfd-cat.md)

前置:

- [](strat-cat.md)
- [](notes-fact.md)

## 引言

一维[缠结假设](缠结假设.md)说的是: 标架缠结的 $(\infty,1)$-范畴 $\mathsf{Bord}_1^{\mathrm{fr}}(\mathbb{R}^n)$ 是一个对象自由生成的刚性 $\mathbb E_n$-幺半 $(\infty,1)$-范畴. 这里 "一维" 指的是

- 范畴的不可逆态射阶数为 $1$;
- 缠结的最高维数为 $1$.

这个命题在[辫幺半范畴](辫幺半范畴.md)即 $\mathbb E_2$-幺半范畴的特例可以覆盖已知的 Jones 多项式和 Reshetikhin–Turaev 等纽结不变量. 由辫幺半范畴中 $\mathcal C$ 的[可对偶对象](可对偶对象.md) $V$, 可构造标架链环的不变量
$$
\{\text{标架链环}\} = \operatorname{Hom}_{\mathsf{Bord}_1^{\mathrm{fr}}(\mathbb{R}^n)}(\varnothing,\varnothing)\overset{Z_V}{\to}\operatorname{Hom}_{\mathcal C} (1,1).
$$
当 $\mathcal C$ 是所谓量子群表示范畴时, 就得到 Johns–Conway 不变量.

取 $n\to\infty$ 时的余极限, 可得一维[配边假设](配边假设.md):
$$
\mathsf{Bord}_1^{\mathrm{fr}} = \operatorname{colim}\mathsf{Bord}_1^{\mathrm{fr}}(\mathbb{R}^n)
$$
是一个对象自由生成的刚性对称幺半范畴.



## 1 标架缠结的拓扑模空间

## 2 用 $\mathsf{Bun}$ 定义缠结 $(\infty,1)$-范畴

### 2.1 $\mathcal D_{[k]}^{\mathrm{sfr}}$ 与 $\mathcal D_{[n-1,n]}^{\mathrm{sfr}}$

**定义**.

- $\mathcal D_{[k]}^{\mathrm{sfr}}$ 是 $\mathsf{Mfd}_k^{\mathrm{sfr}}$ 中由 (带稳固 $k$-标架的) $\mathbb{R}^k$ 的有限无交并构成的全子范畴.
- $\mathcal D_{[n-1,n]}^{\mathrm{sfr}}$ 是 $\mathsf{Mfd}_n^{\mathrm{sfr}}$ 的子范畴, 其对象为带稳固 $n$-标架的 $[n-1,n]$-流形, 且满足
  - 每层微分同胚于 $\mathbb{R}^{n-1}$ 或 $\mathbb{R}^n$;
  - 每层的闭包微分同胚于某个闭圆盘的开子空间.

对于标架 $n$-流形中嵌入的由点和线段构成的图, 其 Poincaré 对偶即给出 $\mathcal D_{[n-1,n]}^{\mathrm{sfr}}$ 的对象. 下图是 $\mathcal D_{[2,3]}^{\mathrm{sfr}}$ 的一个对象, 它是 $\mathbb{R}^3$ 中一个嵌入图的开邻域, 带有继承自 $\mathbb{R}^3$ 的稳固标架.

<img src="/assets/D-sfr-2-3.svg" alt="" width="450" style="display:block; margin:auto;">

回忆上集定义的胞腔实现
$$
\langle - \rangle\colon \Delta^{\mathrm{op}} \to\mathcal D_1^{\mathrm{sfr}}.
$$
记 $[p]$ 的胞腔实现为 $\mathbb D[p]$, 它是一条线段带有若干分层点, 包含两端共 $p+1$ 个分层点.

我们简要提示一下读者为什么这里有一个 $\mathrm{op}$. 如下是 $\Delta$ 中的一个态射 $[3]\to [2]$ 对应的 $\mathcal D_1^{\mathrm{sfr}}$ 中的态射的图示.

<img src="/assets/cellular-realization-2.svg" alt="" width="150" style="display:block; margin:auto;">

考虑函子
$$
    \rho\colon \mathcal{D}_{[n-1]}^{\mathrm{sfr}}\times\Delta^{\mathrm{op}}
    \xrightarrow{\mathrm{id}\times\langle-\rangle} \mathcal{D}_{[n-1]}^{\mathrm{sfr}}\times\mathcal D_1^{\mathrm{sfr}}
    \to\mathcal D_n^{\mathrm{sfr}}.
$$

回忆 (见 [AF 之前的文章](AyalaFrancisCob.md)) $\mathsf{cShv}(\mathcal D)$ 表示 $\mathsf{Fun}(\mathcal D,\mathsf{Ani})$ 的一个全子范畴, 由 "闭层" (将闭覆盖变为极限的函子) 构成.

如下是一个很有[代数模式](代数模式.md)风味的命题, 其证明看上去就是代数模式的比较.

**命题** (2.8).
$$
\mathsf{cShv}(\mathcal D_n^{\mathrm{sfr}}) \simeq \mathsf{Alg}_{\mathbb E_n}.
$$

回忆 $\mathsf{fCat} := \mathsf{Seg}_{\Delta}(\mathsf{Ani})$ 表示 Segal 生象 (又称旗标范畴, flagged category). 泛等完备化 $(-)^{\land}_{\mathrm{unv}}$ 将其反射回范畴的范畴.

通过前述函子 $\rho$ 拉回有
$$
    \rho^*\colon \mathsf{cShv}(\mathcal D_{[n-1,n]})^{\mathrm{sfr}}
    \to \mathsf{Alg}_{\mathbb E_{n-1}}(\mathsf{fCat})
    \xrightarrow{(-)^{\land}_{\mathrm{unv}}}\mathsf{Alg}_{\mathbb E_{n-1}}(\mathsf{Cat}).
$$

**引理**. 上述函子落在[刚性](刚性幺半范畴.md) $\mathbb E_{n-1}$-幺半范畴中.

### 2.3 缠结范畴

**定义**. 缠结范畴 $\mathsf{Bord}_1^{\mathrm{fr},\mathbb E_{n-1}}$ 作为 $\mathbb E_{n-1}$-幺半范畴由如下函子定义:
$$
\mathcal D_{[n-1]}^{\mathrm{sfr}}\times\Delta^{\mathrm{op}}\overset{\rho}{\to}\mathcal D_{[n-1,n]}^{\mathrm{sfr}}\xrightarrow{\operatorname{Hom}(\mathbb{R}^{n-1},-)}\mathsf{Ani}.
$$

直观:

- $\mathsf{Bord}_1^{\mathrm{fr},\mathbb E_{n-1}}$ 的对象的生象 (未经泛等完备化) 是 $\operatorname{Hom}_{\mathsf{Mfd}_n^{\mathrm{sfr}}}(\mathbb{R}^{n-1},\mathbb{R}^{n-1})$.

如下是 $\mathsf{Bord}_1^{\mathrm{fr},\mathbb E_{1}}$ 的一个对象 (即 $\mathsf{Mfd}_2^{\mathrm{sfr}}$ 中的一个态射 $\mathbb{R}^1\to\mathbb{R}^1$) 的例子, 它是由两个态射复合给出的, 我们只画出了两个 $\Delta^1$ 上的丛而没有画出复合所用的 $\Delta^2$.

<img src="/assets/Bord-1-fr-E1-obj.svg" alt="" width="200" style="display:block; margin:auto;">

- $\mathsf{Bord}_1^{\mathrm{fr},\mathbb E_{n-1}}$ 的态射的生象是 $\operatorname{Hom}_{\mathsf{Mfd}_n^{\mathrm{sfr}}}(\mathbb{R}^{n-1},\mathbb{R}^{n-1}\times \mathbb D [1])$.

如下是 $\mathsf{Bord}_1^{\mathrm{fr},\mathbb E_{1}}$ 的一个态射 (即 $\mathsf{Mfd}_2^{\mathrm{sfr}}$ 中的一个态射 $\mathbb{R}^1\to\mathbb{R}^1\times\mathbb D [1]$) 的例子. 它是由两个态射复合给出的.

<img src="/assets/Bord-1-fr-E1-mor.svg" alt="" width="420" style="display:block; margin:auto;">

这体现了如下的一般现象 $(M = \mathbb{R}^1)$.

**命题** (Lemma 2.22 后的评注). $\mathsf{Mfd}_{[n-1,n]}^{\mathrm{sfr}}$ 的每个态射 $M \to X$ 都具有唯一分解
$$
M \to E \to X,
$$
其中 $M\to E$ 为闭-创生映射 (紧合可构造丛的反向映射柱), $E\to X$ 为分层开嵌入.

考虑一个特殊情况, $\mathbb{R}^{n-1}$ 到 $n$ 维带边流形 $X$ 的态射具有唯一分解
$$
\mathbb{R}^{n-1} \to E \to X,
$$
其中由闭-创生映射的定义, 第一个态射来自一个紧合纤维丛 $E\to \mathbb{R}^{n-1}$; 记 $W$ 为其在 $0$ 处的纤维, 那么它是 $1$ 维紧带边流形. 这个 $1$ 维流形 $W$ 就是我们想象中的缠结, 进一步取 $X = \mathbb{R}^{n-1}\times\mathbb D[p]$ (直观: $n$ 维长方体, 其中一个维度被切为 $p$ 段), 就得到
$$
\operatorname{Hom}_{\mathcal D_{[n-1,n]}^{\mathrm{sfr}}}(\mathbb{R}^{n-1},\mathbb{R}^{n-1}\times\mathbb D[p])\simeq \operatorname{Tang}_1^{\mathrm{fr}}(\mathbb{R}^{n-1}\times\mathbb D[p]),
$$
说明了缠结范畴 $\mathsf{Bord}_1^{\mathrm{fr},\mathbb E_{n-1}}$ 中的 $1$-态射的直观为 $1$ 维标架缠结.

**定义** (2.25). $\mathbf{B}^{n-1}\mathsf{Bord}_1^{\mathrm{fr},\mathbb E_{n-1}}$ 作为带基点 $n$-范畴由如下函子定义:
$$
\Theta_n^{\mathrm{op}} \overset{\langle-\rangle}{\to}\mathsf{Mfd}_n^{\mathrm{sfr}}\xrightarrow{\operatorname{Hom}(\mathbb{R}^{n-1},-)}\mathsf{Ani}.
$$