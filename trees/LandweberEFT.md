---
title: Landweber 正合函子定理
tag: 百科
subject: [色同伦论](色同伦论.md)
author: [SimplicialCat](SimplicialCat.md)
---

## 观念

在交换代数中, 对于环同态 $A\to B$, 对应仿射概形映射 $f\colon \operatorname{Spec}B\to\operatorname{Spec}A$, 称一个 $B$-模 $M$ 在 $A$ 上**平坦**, 是指
$$
f^* (-)\otimes_B M = (-)\otimes_A M\colon \mathsf{Mod}(A)\to\mathsf{Mod}(B)
$$
正合. 其中 $f^*$ 是 $A$-模到 $B$-模的 "标量扩张" 函子. 在这个定义中, 可将 $\operatorname{Spec}A$ 替换为一般的[叠](叠.md), 得到一个 $B$-模在叠上平坦的概念.

现在设 $R\in\mathsf{Mod}(\mathrm{MU}_*) = \mathsf{QCoh}(\operatorname{Spec}L)$. 我们希望 $(-)\otimes_L R$ 在形如 $\mathrm{MU}_*(X)$ 的模上正合, 所需的条件正是 $R$ 在 [$\mathcal M_{\mathrm{FG}}$](形式群的模叠.md) 上平坦.

此时,
$$
E_*(X) := \mathrm{MU}_*(X)\otimes_{\mathrm{MU}_*} M
$$
正合, 进而构成同调理论, 故由 Brown 可表现定理, 可得一个谱 $E$ 使得 $E_* (X) = \pi_* (E \land X)$.