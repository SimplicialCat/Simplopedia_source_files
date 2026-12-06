---
title: En-算畴
tag: 百科
author: [SimplicialCat](SimplicialCat.md)
---

## 观念

$\mathbb E_n$ 是表达 $n$ 维[构形](构形空间.md)上的结合运算的[算畴](算畴.md).

相关讲义: [](HADR-Ek.md)

## 定义



### 通过模型

$\mathbb E_n$-算畴的 $k$ 元运算的空间是 $\mathbb R^n$ 上 $k$ 个点的[构形空间](构形空间.md) $\operatorname{Conf}_k(\mathbb R^n)$.

另一种构造是[小 $n$-方块算畴](小n-方块算畴.md), 其 $k$ 元运算是 $k$ 个方块 $\sqcup_k [0,1]^n$ 到一个方块的 "横平竖直" 的嵌入. 这种嵌入的全体构成空间同伦等价于[构形空间](构形空间.md) $\operatorname{Conf}_k(\mathbb R^n)$. 这种构造方便我们描述来自流形的 $\mathbb E_n$-代数.

与 $\mathbb E_n$ 密切相关的一个算畴是 $\mathsf{BTop}(n)$, 见[拓扑圆盘的分类空间](BTop_n.md).

### 范畴论刻画

算畴 $\mathbb E_n$ 同构于 $n$ 个 [$\mathbb E_1$](结合代数.md) 的张量积:
$$
\mathbb E_n = \mathbb E_1^{\otimes n}.
$$

## 性质

### 到 $\mathbb E_1$ 的遗忘

算畴 $\mathbb E_n$ 中有 $S^{n-1}$ 个 $\mathbb E_1$. 具体地说, 有映射
$$
S^{n-1}\simeq \{\mathbb{R}\hookrightarrow\mathbb{R}^{n}\}\to\operatorname{Hom}_{\mathsf{Op}}(\mathbb E_1,\mathbb E_n),
$$
其中 $\{\mathbb{R}\hookrightarrow\mathbb{R}^{n}\}$ 表示 $\mathbb{R}$ 到 $\mathbb{R}^n$ 的线性嵌入的生象.
这意味着对任意 $\mathbb E_n$-代数 $A$, 其有 $S^{n-1}$ 种方式遗忘为 $\mathbb E_1$-代数:
$$
S^{n-1} \times \mathsf{Alg}_{\mathbb E_n} (\mathcal C)\to \mathsf{Alg}_{\mathbb E_1}(\mathcal C).
$$
