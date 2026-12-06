---
title: 缠结假设 (分层流形版本)
tag: 笔记
author: [SimplicialCat](SimplicialCat.md)
---

合集: [](mfd-cat.md)

前置:

- [](strat-cat.md)
- [](notes-fact.md)

上一集: [](notes-tang-1.md)

## 观念

**注意**. 本节记载的观念可能不准确.

### 缠结范畴

我们设想对于某种标架分层 $n$-流形 $V$ (甚至更一般的一个奇点类型的范畴?) 以及自然数 $k$ 定义一个 $\mathbb E_V$-$(\infty,k)$-范畴 $\mathsf{Tang}_k^V$.

直观上,

- $\mathbb E_V$ 是以 $V$ 中的基本圆盘或基本奇点类型为颜色的算畴或代数模式, 一个 $\mathbb E_V$-范畴包含每种颜色的对象.
- 对于每个基本圆盘 $U$, 相应颜色的对象为 $U$ 中的有限点集合, 对于 $i\leq k$, 其 $i$-态射为 $U\times [0,1]^i$ 中的 $i$ 维缠结.

稍具体一些, 我希望定义 $\mathsf{Tang}_k^V$ 为如下函子:
$$
\mathsf{Disk}(V)\times\Theta_k^{\mathrm{op}}\xrightarrow{(-)\times\langle-\rangle}\mathsf{Mfd}_{n+k}^{\mathrm{?fr}}\xrightarrow{\operatorname{Hom}(\mathbb{R}^n,-)}\mathsf{Ani},
$$
其中
- $\mathsf{Mfd}_{n+k}^{\mathrm{?fr}}$ 指的是分类某种标架 $(n+k)$-流形丛的范畴;
- $(-)\times\langle-\rangle$ 指的是将基本圆盘与 [Joyal 范畴 $\Theta_n$](Joyal范畴.md) 的对象的胞腔实现作乘积得到标架 $(n+k)$-流形;
- 整个函子满足关于 $\mathsf{Disk}(V)$ 和 $\Theta_k$ 的 Segal 条件以及[泛等性](泛等性.md), 使得它构成 $\mathbb E_V$-$(\infty,k)$-范畴.

### 分解同调



假如一个类似 [Ayala–Francis](AyalaFrancisFact.md) 的分解同调
$$
\int_{(-)}\colon \mathsf{Alg}_{\mathbb E_V}\mathsf{Cat}_{(\infty,k)}\to\mathsf{Fun}(\mathsf{Mfd}_{n+k}^{\mathrm{sfr}} ?,\mathsf{Ani})
$$
全忠实 (事实上 AF 的勘误表明当 $V=\mathbb{R}^n,n\geq 4$ 时该假设不成立, 但我们暂且忽略...).

我希望有如下推理: 对任意 $\mathbb E_V$-幺半 $(\infty,k)$-范畴 $\mathcal C$,
$$
\begin{aligned}
    &\operatorname{Hom}_{\mathsf{Alg}_{\mathbb E_V}\mathsf{Cat}_{(\infty,k)}}(\mathsf{Tang}_k^V,\mathcal C)\\
    &\simeq
    \operatorname{Hom}_{\mathsf{Alg}_{\mathbb E_V}\mathsf{Fun}(\mathsf{Mfd}_n^{\mathrm{sfr}} ?,\mathsf{Ani})} \left(\int_{(-)}\mathsf{Tang}^V,\int_{(-)}\mathcal C\right)\\
    &\simeq
    \operatorname{Hom}
    \left(\mathbf{y}_V,\int\mathcal C\right)\\
    &\simeq \int_V\mathcal C .
    \end{aligned}
$$

todo: 重新整理整个故事,分解同调写成代数模式之间的拉-推.

**例**. 设 $V$ 为光滑流形, 代数模式 $\mathsf{Disk}(V)$