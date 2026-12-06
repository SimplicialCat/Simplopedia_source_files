---
title: HADR - 拆解与汇编
tag: 讲稿
author: [SimplicialCat](SimplicialCat.md)
---

## 含幺算畴

设 $p\colon \mathcal O \to \Gamma$ 为算畴, 即代数模式的弱 Segal 纤维化. 考虑唯一的活性映射 $f\colon \langle 1\rangle \to \langle n \rangle$, $\mathcal O$ 中居于 $f$ 上的态射可理解为 $n$ 元运算. 特别地, $n=1$ 时, 颜色范畴 $\mathcal O_{\langle 1 \rangle}$ 中的活性态射即是 $1$ 元运算.

现在我们考虑一个更基本的对象, 即 $0$ 元运算. 它是 $\mathcal O$ 中居于 $\langle 1 \rangle \to \langle 0 \rangle$ 上的态射. 注意 $\mathcal O_{\langle 0 \rangle} = 1$, 我们记 $\mathcal O_{\langle 0 \rangle}$ 中唯一的对象为 $\varnothing$, 因为它的直观确实是 "$0$ 个颜色放在一起".

**定义**. 若对任意 $X \in \mathcal O_{\langle 1 \rangle}$, $\operatorname{Hom}_{\mathcal O}(X,\varnothing) = 1$, 换言之 $\varnothing$ 是 $\mathcal O$ 的[零对象](零对象.md), 则称 $\mathcal O$ 为**含幺算畴** (unital operad).

**例**.

- $\Gamma$ 自身是含幺算畴, 因为 $\langle 0\rangle = \varnothing$ 是零对象.
- $\mathbb E_0$ 是含幺算畴, 但 $\mathsf{Triv}$ 不是含幺算畴. 注意 $\mathbb E_0$ 中存在唯一的态射 $\langle 1\rangle\to\langle 0 \rangle = \varnothing$, 代表 $0$ 元运算 "取基点", 而平凡算畴 $\mathsf{Triv}$ 中不存在这个态射.

### 不含幺算畴

考虑[宽子范畴](宽子范畴.md) $\Gamma_{\mathrm{nu}}\subset\Gamma$, 一个态射 $\langle n \rangle \to \langle m \rangle$ 属于 $\Gamma_{\mathrm{nu}}$ 当且仅当其对每个 $i\in\{1,\cdots,n\}$ 指定一个**非空**子集 $S_i\subset\{1,\cdots,m\}$.

注意 $\Gamma_{\mathrm{nu}} \simeq \mathsf{Surj}^{\mathrm{op}}$ 为有限集与满射构成的范畴的反范畴.

对任意算畴 $\mathcal O \to \Gamma$, 定义其**去幺化**为代数模式
$$
\mathcal O_{\mathrm{nu}} = \mathcal O \times_{\Gamma} \Gamma_{\mathrm{nu}}.
$$
注意
- $\mathcal O_{\mathrm{nu}}$ 的对象, 基本对象和惰性映射都原封不动地继承自 $\mathcal O$.
- $\mathcal O_{\mathrm{nu}}$ 中被去掉的态射是 $\mathcal O$ 中将某些颜色变为空的态射.
- $\mathcal O_{\mathrm{nu}}\to\Gamma$ 仍为弱 Segal 纤维化, 即 $\mathcal O_{\mathrm{nu}}$ 仍为算畴.

### 幺化

todo

## 广义算畴

考虑代数模式 $\Gamma^{\natural}$, 其基本对象为 $\langle 0 \rangle,\langle 1\rangle$.

**定义** ([Lurie HA](LurieHA.md), 2.3.2.1). 称 $\Gamma^{\natural}$ 上的[弱 Segal 纤维化](弱Segal纤维化.md)为**广义算畴** (generalized operad). 展开定义, 它包含如下资料:

- 函子 $q\colon \mathcal O\to\Gamma$, 具有惰性映射的水平 (Cartesian) 提升;
- $\mathcal O_{\langle n \rangle} \to \mathcal O_{\langle 1 \rangle}\times_{\mathcal O_{\langle 0\rangle}}\cdots\times_{\mathcal O_{\langle 0\rangle}}\mathcal O_{\langle 1 \rangle}$ 是等价;
- 对每个 $X\in\mathcal O_{\langle m \rangle}$, $X$ 都是其中基本对象 (即每个 $g\colon \langle 0\rangle\rightarrowtail\langle m \rangle$ 与 $g\colon \langle 1\rangle\rightarrowtail\langle m \rangle$ 的水平提升 $g^*X\to X$) 的 [$q$-余极限](相对极限.md).

下面的命题告诉我们, 广义算畴相比于算畴本质上没有新东西, 以范畴 $\mathcal C$ 为 $\langle 0 \rangle$ 上纤维的广义算畴可理解为 $\mathcal C$ 参数化的一族算畴.

**命题**. 对于范畴 $\mathcal C$, 以下两种资料互相等价.

1. 广义算畴 $\mathcal O\to\Gamma^{\natural}$, 满足 $\mathcal O_{\langle 0\rangle}\simeq\mathcal C$.
2. **$\mathcal C$-族算畴**, 即函子 $p\colon \mathcal O\to\mathcal C\times\Gamma$, 满足以下条件:
  - 对任意 $c\in\mathcal C$, 纤维 $\mathcal O_c\to\Gamma$ 为算畴;
  - 对于 $(c,\langle m\rangle)\in\mathcal C\times\Gamma$, $X\in\mathcal O_{c,\langle m\rangle}$, $\alpha\colon \langle n \rangle\rightarrowtail\langle m\rangle$, 存在 $X$ 沿 $\alpha$ 的 $p$-[拉回](推前.md)提升 $\bar\alpha\colon Y\to X$.
  - 对于 $X\in\mathcal O_{c,\langle m \rangle}$, 所有映射 $\rho_i\colon \langle 1\rangle\rightarrowtail \langle m \rangle$ 的水平提升 $X_i\to X$ 构成 $p$-余极限.

## 近似

**定义** ([Lurie HA](LurieHA.md), 2.3.3.6). 设 $p\colon \mathcal O \to \Gamma$ 为算畴, $f\colon \mathcal C \to \mathcal O$ 为函子, 若以下条件同时成立, 则称 $f$ 为算畴的**近似** (approximation):

- (惰性提升) 记 $p' = p \circ f$, 对任意 $X\in\mathcal C$, 记 $p'(X) = \langle n \rangle$, 存在 $X$ 沿 $\rho_i\colon \langle 1 \rangle \rightarrowtail \langle n \rangle$ 的 $p'$-[拉回](推前.md)提升 $\alpha_i\colon X_i \to X$, 且 $f(\alpha_i)$ 为 $\mathcal O$ 中的惰性映射;
- (活性提升) 对任意 $X\in\mathcal C$ 与活性映射 $f(X)\leadsto Y$, 存在 $p'$-[拉回](推前.md)提升 $X\to \widetilde Y$.
- (2') 对任意 $X\in\mathcal C$ 与任意态射 $f(X)\to Y$, 存在唯一的分解 $X\to X'$, $f(X')\rightarrowtail Y$. todo

上述概念似乎有如下的推广 (如下条件是 [Chu–Haugseng](ChuHaugsengAlgPat.md) 定义 6.1 与定义 7.2 的合取), 但我还没有确认.

**定义** (草稿). 设 $\mathcal O$ 为[代数模式](代数模式.md), $f\colon \mathcal C \to \mathcal O$ 为函子. 若以下条件同时成立, 则称 $f$ 为代数模式的**近似** (approximation):

- (惰性提升) 对任意 $X\in\mathcal C$ 与基本对象到 $f(X)$ 的惰性映射 $E\rightarrowtail f(X)$, 存在唯一的提升;
- (活性提升) 对任意 $X\in\mathcal C$ 与活性映射 $f(X)\leadsto Y$, 存在唯一的提升.

注意此时 $\mathcal P$ 上带有诱导的代数模式结构: 基本对象为 $f^{-1}(\mathcal O_{\mathrm{el}})$, 活性映射和惰性映射为 $(f^{-1}(\mathcal O_{\mathrm{act}}),f^{-1}(\mathcal O_{\mathrm{int}}))$.

**例** ([Lurie HA](LurieHA.md), 4.1.2.11). $\gamma\colon \Delta \to \mathsf{Assoc}$ 是近似.

算畴近似的主要作用是在代数范畴之间给出等价.

**命题**. 设 $f\colon \mathcal C\to\mathcal O$ 是算畴的近似, todo