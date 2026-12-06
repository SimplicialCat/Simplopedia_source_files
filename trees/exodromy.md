---
title: 出路
tag: 笔记
author: [SimplicialCat](SimplicialCat.md)
---

本文是 [Barwick–Glasman–Haine](BGHExodromy.md) 的阅读笔记.

Exodromy 意为 "退出的路径": exo- "退出", dromos "路径".

## 引言

设 $X$ 为拟紧拟分离概形, 定义一个范畴 $\mathsf{Gal}(X)$:

- 对象为 $X$ 的几何点 $x\to X$, 即 Zariski 点的剩余域的可分闭包;
- 态射 $x\to y$ 为特化 (specialization) $y \leadsto x$, 即 $y\to X$ 提升到 $y\to X_{(x)}$.

记 $X^{\mathrm{Zar}}$ 为 $X$ 的 Zariski 拓扑空间的[特化偏序](特化.md), 则有函子
$$
\mathsf{Gal}(X) \to X^{\mathrm{Zar}}
$$

范畴 $\mathsf{Gal}(X)$ 是一点处剩余域[绝对 Galois 群](绝对Galois群.md) ([平展基本群](平展基本群.md)) 的**全局**版本, 是分层空间的[出路范畴](出路范畴.md)在概形理论中的类比.