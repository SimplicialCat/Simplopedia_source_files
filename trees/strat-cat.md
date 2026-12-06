---
title: 分层空间与范畴
tag: 笔记
author: [SimplicialCat](SimplicialCat.md)
---

参考文献:

- [](AyalaFrancisTanaka.md)
- [](AyalaFrancisRozenblyumStrat.md) (主要)

合集: [](mfd-cat.md)

下一集: [](notes-fact.md)

## 简介

本文说明适当的[分层空间](分层.md)可通过所谓[出路范畴](出路范畴.md)的构造得到一个范畴, 直观上即只允许走向更高分层的道路构成的范畴:
$$
\mathrm{Exit}\colon \mathsf{Strat} \to \mathsf{Cat}.
$$
且当分层空间这一概念指的是一类较规则的空间 (即锥光滑分层空间) 时, $\mathrm{Exit}$ 为[全忠实函子](全忠实函子.md).

由于上述构造, $\infty$-范畴可以用锥光滑分层空间来[探测](探测.md), 从而视为这种分层空间的范畴上的层. 本文具体给出了一个层构成 $\infty$-范畴须满足的条件, 称之为**条纹层** (striation sheaves),
$$
\mathsf{Stri}\hookrightarrow \mathsf{Psh}(\mathsf{Strat}),
$$
并证明有范畴等价
$$
\mathsf{Stri} \simeq \mathsf{Cat}.
$$
换言之, 条纹层提供了 $\infty$-范畴的一个[模型](无穷范畴的模型.md), 其特点在于方便通过几何来构造一些通过单纯集等模型难以企及的无穷范畴. 无穷范畴的反转态射的对称性在这种模型中体现为 Poincaré 对偶.

## 1 锥光滑分层空间

定义 $C^0$ 分层空间为如下操作生成的最小类:

- 空空间 $\varnothing$;
- 紧 $C^0$ 分层空间 $X$ 的开锥 $C(X)$ 也是 $C^0$ 分层空间;
- 对乘积封闭;
- 对开子空间封闭;
- 能被 $C^0$ 分层空间开覆盖的分层空间也是 $C^0$ 分层空间.

归纳定义**锥光滑分层空间** (conically smooth stratified space) 为 $C^0$ [分层空间](分层.md) $X$, 带有**锥光滑图册** (conically smooth atlas)
$$
\{ \mathbb R^i \times C(Z) \hookrightarrow X\},
$$
其中 $Z$ 是深度严格小于 $X$ 的紧的锥光滑分层空间. 每个 "坐标卡" $\mathbb R^i \times C(Z)$ 包含一个锥点部分
$$
\mathbb R^i\times * \hookrightarrow \mathbb R^i \times C(Z),
$$
其在分层结构中处于较低层级. 空间 $Z$ 的每个点都对应从锥点向外走出的一个方向. 当然 $Z$ 也可以是 $\varnothing$, 此时 $C(Z)$ 是单点, 这个坐标卡就像是普通的光滑流形的坐标卡.

我们还需要归纳地定义两个坐标卡之间的映射
$$
f\colon \mathbb R^i \times C(Y) \to \mathbb R^j \times C(Z)
$$
何时**光滑**.

- 在 $\mathbb R^i \times C(Y)$ 的锥点之外的部分, 光滑性通过 $Y$ 的各个坐标卡归纳定义. (因为 $Y$ 的深度较小, 可以假设光滑性已经定义好了.)
- 考虑 $\mathbb R^i \times C(Y)$ 的锥点, 注意锥点未必打到锥点, 但是若不打到锥点则光滑性可由上一款定义, 故在此假设锥点打到锥点.

注意光滑映射可以把低维数部分打到高维数部分.

## 2 可构造层

### 2.1 分层同伦

分层空间态射 $f,g\colon X\to Y$ 之间的一个分层同伦是一个态射 $X\times\mathbb{R}\to Y$.

与通常拓扑学类似, 可定义分层空间的同伦等价.

**例**. $\left[0,1\right)$ 同伦等价于 $(0,1)$.

一般地, 任何带边界分层空间都同伦等价于它的内部.

**命题**. 分层空间的范畴 $\mathsf{Strat}$ 关于所有同伦等价的局部化, 等同于其关于所有态射 $X\times\mathbb{R}\to X$ 的局部化.



### 2.3 同痕层

[单纯形](单纯形范畴.md)可通过至少两种不同方式实现为[分层空间](分层.md), 即有两个函子
$$
\Delta\to \mathsf{Strat},
$$
关于这些函子, 各文献记号不一. 本文约定如下记号:
- $\Delta^n$ 表示带标准分层结构的迭代[闭锥](锥(拓扑学).md), $\Delta^n := \overline{C}(\Delta^{n-1})$, 对任意 $0\leq i\leq n$, $\Delta^n$ 有且仅有一个 $i$ 维分层;
- $\Delta^n_{\mathrm{ext}}$ 表示带**平凡**分层结构, 且无限延伸的 $n$ 维 "扩展单形" $\{x_0 + \cdots + x_n = 1\}$.

<img src="/assets/stratified-simplexes.svg" alt="" width="350" style="display:block; margin:auto;">

<img src="/assets/extended-simplexes.svg" alt="" width="450" style="display:block; margin:auto;">

> 这一节原文写得比较朴素, 没有使用模型无关语言. 似乎 "同痕层" (isotopy sheaves) 的概念并非必要; AF 后续文章就不用这个概念了; 因此我们将其略去. 感觉可以直接处理 ∞-范畴 Strat.

如下是一个多次使用的技巧.

**构造** ("拓扑化"). 对于 $(1,1)$-范畴 $\mathsf{Strat}$ 上的 $\mathsf{Ani}$-值层 $F \colon \mathsf{Strat}^{\mathrm{op}}\to\mathsf{Ani}$, 定义其**拓扑化**为
$$
\mathfrak F\colon K\mapsto \big|[n]\mapsto F (K\times\Delta^n_{\mathrm{ext}})\big|.
$$

拓扑化操作实际上给出了 $\mathbb{R}$-不变的层, 也即 $(\infty,1)$-范畴 $\mathsf{Strat}$ 上的层.

### 2.4 $(\infty,1)$-范畴 $\mathsf{Strat}$

分层空间的范畴 $\mathsf{Strat}$ 一开始是 $(1,1)$-范畴, 但实际上它可[充实](充实范畴.md)于[生象](Ani.md), 即构成 $(\infty,1)$-范畴. 它可由如下的 Kan 复形充实结构 $\underline{\operatorname{Hom}}_{\mathsf{Strat}}$ 定义:
$$
\underline{\operatorname{Hom}}_{\mathsf{Strat}}(X,Y)[n] :=\operatorname{Hom}_{\mathsf{Strat}_{/\Delta^n_{\mathrm{ext}}}}(X\times\Delta^n_{\mathrm{ext}}, Y\times\Delta^n_{\mathrm{ext}}).
$$

事实上, 这样定义的 $(\infty,1)$-范畴 $\mathsf{Strat}$ 正是前面提到的 $(1,1)$-范畴版本关于所有投影 $X\times\mathbb{R}\to X$ 的[局部化](局部化(范畴论).md). 我们将默认 $\mathsf{Strat}$ 为 $(\infty,1)$-范畴版本, 而谈论 $(1,1)$-范畴时才会特殊说明.

### 2.5 几类特殊余极限

#### 爆破

我们心目中的基本图像是, 开锥 $C(L)$ 是由 $L\times \left[0,1\right)$ 将 $L\times\{0\}$ 粘成一点所得. 这也可以想象为对锥点作 "奇点消解", 又称为**爆破** (blow-up), 得到一个以 $L$ 为边界的分层空间.
$$
\begin{CD}
L @>>> L\times \left[0,1\right) \\
@VVV @VVV \\
\{0\} @>>> C(L)
\end{CD}
$$

对于一般的分层空间 $X$, 从最底层逐层往上重复爆破 (每次都消解最底层的奇点), 可得一个**拉开** (unzip) 映射
$$
\operatorname{Unzip}(X) \to X.
$$
这个操作像是拉开拉链:
<img src="/assets/strat-unzip.svg" alt="" width="450" style="display:block; margin:auto;">

一般地, 有如下结论.

**命题-定义** (拉开, 链环). 对于分层空间的闭嵌入 $Y\hookrightarrow X$ 可作 $\operatorname{Unzip}_Y(X) \to X$, 且存在唯一的交换图
$$
\begin{CD}
\operatorname{Link}_Y (X) @>>> \operatorname{Unzip}_Y (X) \\
@VVV @VVV \\
Y @>>> X,
\end{CD}
$$
使得

- 该方块同时为拉回和推出方块;
- 每个态射均为紧合弱可构造层 (即在每个分层内局部平凡);
- $\operatorname{Link}_Y (X) \to\operatorname{Unzip}_Y (X)$ 为 $\operatorname{Unzip}_Y (X)$ 的闭面的嵌入, 称之为 $Y$ 在 $X$ 中的**链环** (link);
- $\operatorname{Unzip}_Y (X) \to X$ 在 $X\setminus Y$ 上为同构.

**推论**. 对于锥光滑分层空间 $X$ 的最底层 $X_d\subset X$, 方块
$$
\begin{CD}
\operatorname{Link}_{X_d}(X) @>>> \operatorname{Unzip}_{X_d}(X) \\
@VVV @VVV \\
X_d @>>> X
\end{CD}
$$
为 $\mathsf{Strat}$ 中的[推出](推出.md)方块.

#### 迭代锥

记 $\overline{C}(L)$ 为闭锥 $L\times [0,1] / L \times \{0\}$.

**命题**. 对分层空间 $L$, 下图为 $(\infty,1)$-范畴 $\mathsf{Strat}$ 中的推出方块:
$$
\begin{CD}
{*} = \overline{C}(\varnothing) @>>> \overline{C} (L) \\
@VVV @VVV \\
[0,1] = \overline{C}^2 (\varnothing) @>>> \overline{C} ^2 (L).
\end{CD}
$$
注意这个图在 $(1,1)$-范畴版本的 $\mathsf{Strat}$ 中不是推出, 在局部化后才是推出.

下图展示了 $L$ 为 $3$ 个点时的 $\overline{C}(L)$ 和 $\overline{C}^2(L)$.

<div style="display:flex;justify-content:center;gap:16px"><img src="/assets/cone-Y.svg" width="150"><img src="/assets/iterated-cone.svg" width="200"></div>

## 3 出路范畴

**命题**.
"出路范畴" 函子
$$
\mathrm{Exit}\colon \mathsf{Strat}\hookrightarrow \mathsf{sAni},\, X\mapsto ([n]\mapsto\operatorname{Hom}_{\mathsf{Strat}}(\Delta^n, X))
$$
是[全忠实函子](全忠实函子.md), 且其像落在范畴 (即[完备 Segal 生象](范畴对象.md)) 的范畴 $\mathsf{Cat}\hookrightarrow\mathsf{sAni}$ 中.

**命题**. 函子 $\mathrm{Exit}\colon \mathsf{Strat}\hookrightarrow\mathsf{Cat}$ 保持上节所述的 "拉开" 以及 "迭代锥" 几种推出方块.



## 4 条纹层

考虑函子
$$
\mathrm{st}\colon \Delta\to\mathsf{Strat}, [n]\mapsto \Delta^n,
$$
通过推前 (右 Kan 扩张) $\mathrm{st}_*\colon \mathsf{Psh}(\Delta)\to\mathsf{Psh}(\mathsf{Strat})$ 可将单纯生象视为 $\mathsf{Strat}$ 上的预层. 由[脉](脉.md)与右 Kan 扩张的一般规律有
$$
    \begin{aligned}
    (\mathrm{st}_* F) (X) &=
    \operatorname{Hom}_{\mathsf{Psh}(\mathsf{Strat})}(\mathbf{y}(X),\mathrm{st}_* F)
    \\
    & = \operatorname{Hom}_{\mathsf{Psh}(\Delta)}(\mathrm{st}^*\mathrm{y}(X),F)
    \\
    & = \operatorname{Hom}_{\mathsf{Psh}(\Delta)}(\mathrm{Exit}(X),F),
    \end{aligned}
$$
且
$$
\mathrm{st}_*\colon \mathsf{Psh}(\Delta)\to\mathsf{Psh}(\mathsf{Strat})
$$
全忠实. 我们将 $\mathsf{Psh}(\Delta)$ 视为 $\mathsf{Psh}(\mathsf{Strat})$ 的全子范畴.

上述这些都是纯抽象的道理, 唯一的输入条件是 $\mathrm{st}$ 全忠实. 再次提醒这里 $\mathsf{Strat}$ 必须理解为 $(\infty,1)$-范畴.
另一种看法是 $\mathsf{Exit}$ 是 $\mathrm{st}$ 的[脉](脉.md)函子, $\mathrm{st}_*$ 又是 $\mathsf{Exit}$ 的脉函子. 一开始我们用单形探测分层空间, 后来我们又用分层空间探测范畴.

### 4.1 局部性质

#### 锥局部性

**定义** (锥局部性).
设 $F\in\mathsf{Sh}(\mathsf{Strat})$, 称如下性质为**锥-局部** (cone-local) 性质: $F$ 将方块
$$
    \begin{array}{ccc}
    L & \rightarrow & L\times\left[0,1\right) \\
    \downarrow &  & \downarrow \\
    {*} & \rightarrow & C(L)
    \end{array}
$$
变为 $\mathsf{Ani}$ 中的拉回图.

我们实际关心的对象满足一个更强的条件: 对任意分层空间 $K$ 及其最底层 $K_d\subset K$, $F$ 将方块
$$
\begin{array}{ccc}
\operatorname{Link}_{K_d}(K) & \rightarrow & \operatorname{Unzip}_{K_d}(K) \\
\downarrow &  & \downarrow \\
K_d & \rightarrow & K
\end{array}
$$
变为拉回图.

记 $\mathsf{Sh}^{\mathrm{cone}}(\mathsf{Strat})$ 为满足锥局部性质的层构成的范畴.

**引理** (4.2.2). 作为 $\mathsf{Sh}(\mathsf{Strat})$ 的全子范畴有
$$
\mathsf{Sh}^{\mathrm{cone}}(\mathsf{Strat}) \simeq \mathsf{Psh}(\Delta).
$$
这个结论等价于: 对任意 $F\in\mathsf{Sh}(\mathsf{Strat})$, 余单位 $F\to\mathrm{st}_*\mathrm{st}^* F$ 为同构当且仅当 $F$ 具有锥局部性.

只需证明两个方面:

- 一方面, $\mathrm{st}_*$ 的像落在锥局部性层中.
- 另一方面, 若 $F$ 为锥局部性层, 则余单位 $F\to\mathrm{st}_*\mathrm{st}^* F$ 为同构.

注. 这个引理与 [Heidemann](notes-manifold-diagrams.md) 的 "$\Theta_n$ 的 Segal 对象等同于网格模式的的正则 Segal 对象" 在精神上一致, 事实上 Heidemann 表明其文章受到 Ayala–Francis 的启发.


#### 接续性

接下来给出对应于单纯生象的 Segal 条件的性质.

**定义** (接续性). 称满足如下条件的层 $F\in\mathsf{Sh}(\mathsf{Strat})$ 为**接续** (consecutive) 的: $F$ 将方块
$$
    \begin{array}{ccc}
    {*} & \rightarrow & \Delta^n \\
    \downarrow &  & \downarrow \\
    \Delta^1 & \rightarrow & \Delta^{n+1}
    \end{array}
$$
变为 $\mathsf{Ani}$ 中的拉回图. 其中 $\Delta^1\to\Delta^{n+1}$ 和 $\Delta^n\to\Delta^{n+1}$ 分别对应 $\{0<1<\cdots < n+1\}$ 的子集 $\{0<1\}$, $\{1<\cdots < n+1\}$.

我们实际关心的对象满足一个更强的条件: 对任意紧分层空间 $L$, 
$F$ 将方块
$$
\begin{array}{ccc}
*=\overline{C}(\varnothing) & \rightarrow & \overline{C}(L) \\
\downarrow &  & \downarrow \\
\Delta^1 = \overline{C}^2(\varnothing) & \rightarrow & \overline{C}^2(L)
\end{array}
$$
变为拉回图.



## 5 横截层

## 6 可构造丛



### 6.3 可构造丛的分类

### 6.4 绝对出路范畴

**命题**. 惰性映射与活性映射构成 $\mathsf{Bun}$ 的[分解系统](正交分解系.md); 任何映射都能分解为先一个惰性映射后一个活性映射. (这里的分解顺序与我们在[代数模式](代数模式.md)页面的约定相反, 但与 [Chu–Haugseng](ChuHaugsengAlgPat.md) 相同; 这只是由于范畴 $\mathsf{Bun}$ 中态射方向的约定.)

