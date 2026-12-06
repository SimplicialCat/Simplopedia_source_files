---
title: HADR - E_M
tag: 讲稿
author: [SimplicialCat](SimplicialCat.md)
---

## 算畴 $\mathcal C^{\sqcup}$

回忆, 对任意范畴 $\mathcal C$ 可构造对称算畴 $\mathcal C^{\sqcup}\to\Gamma$,

- $\mathcal C^{\sqcup}\to\Gamma$ 在 $\langle n \rangle$ 上的对象为 $\mathcal C$ 的对象列表 $(X_1,\cdots,X_n)$, 即 $\mathcal C^{\sqcup}_{\langle n \rangle} = \mathcal C^n$;
- 给定 $\Gamma$ 中的态射 $\alpha\colon \langle n \rangle \to \langle m \rangle$, 即对每个 $i\in\{1,\cdots,n\}$ 指定互不相交的子集 $S_i\subset\{1,\cdots,m\}$, 算畴 $\mathcal C^{\sqcup}\to\Gamma$ 在 $\alpha$ 上的态射 $(X_1,\cdots,X_n)\to (Y_1,\cdots,Y_m)$ 为对每个 $j\in S_i$ 指定 $X_i\to Y_j$.

算畴 $\mathcal C^{\sqcup}$ 的万有性质为: 对任意[对称幺半范畴](对称幺半范畴.md) $\mathcal D$,
$$
\mathsf{Alg}_{\mathcal C^{\sqcup}}(\mathcal D) \simeq \mathsf{Fun}(\mathcal C,\mathsf{CAlg}(\mathcal D)).
$$
例如 $1^\sqcup = \Gamma$, $\mathsf{Alg}_{1^\sqcup}(\mathcal D) = \mathsf{CAlg}(\mathcal D)$.

## 算畴 $\mathbb B_n$

考虑算畴 $\mathbb B_n\to\Gamma$,

- 其 $\langle m\rangle$ 上的对象为 $\langle m \rangle$,
- 对于 $\Gamma$ 中的态射 $\alpha\colon \langle m \rangle \to \langle k \rangle$, 为对每个 $i\in\{1,\cdots,m\}$ 指定互不相交的子集 $S_i\subset\{1,\cdots,k\}$, 算畴 $\mathbb B_n\to\Gamma$ 在 $\alpha$ 上的态射为一系列开嵌入 $\mathbb{R}^n\times S_i\hookrightarrow \mathbb{R}^n$, 高阶态射为同痕. 注意这个开嵌入**不要求平直**.

### 与 $\mathbb E_n$ 的关系

回忆 $\mathbb E_n$ 中的态射是**平直嵌入** $\square^n\times S_i\to \square^n$, 故每给定一个同胚 $\mathbb{R}^n\simeq\square^n$, 就有一个算畴态射
$$
\mathbb E_n \to \mathbb B_n.
$$

**命题** ([Lurie HA](LurieHA.md), 5.4.2.8). $\mathbb E_n\to \mathbb B_n$ 为算畴的近似.

### 与 $\mathbf{B}\mathrm{Top}(n)$ 的关系

记 $\mathrm{Top}(n)\in\mathsf{Grp}$ 为 $\mathbb{R}^n$ 的自同胚群 (作为生象群).

**定理** (Kister–Mazur, [Lurie HA](LurieHA.md) 5.4.1.5). $\mathrm{Top}(n) \to \operatorname{Emb}(\mathbb{R}^n,\mathbb{R}^n)$ 为等价.

由上述定理, 算畴 $\mathbb B_n$ 的颜色范畴为 $(\mathbb B_n)_{\langle 1 \rangle} = \mathbf{B}\mathrm{Top}(n)$, 并且有算畴的态射
$$
\mathbb B_n\to\mathbf{B}\mathrm{Top}(n)^{\sqcup},
$$
- 将每个对象 $\langle m \rangle$ 对应到 $(\mathbb{R}^n,\cdots,\mathbb{R}^n)$;
- 将每个 $\alpha\colon \langle m \rangle \to \langle k \rangle$ 上的态射 $(f_i\colon \mathbb{R}^n\times S_i\hookrightarrow \mathbb{R}^n)_i$ 对应到 $((f_i)|_{j}\colon \mathbb{R}^n\hookrightarrow \mathbb{R}^n)_{i,j}$, 即原来的 $\mathbb{R}^n\times S_i$ 整体嵌入 $\mathbb{R}^n$ 遗忘为独立的 $S_i$ 个嵌入.

## 算畴 $\mathbb E_B$

设 $B$ 为生象, 带有映射
$$
\theta \colon B \to \mathbf{B}\mathrm{Top}(n).
$$
定义算畴
$$
\mathbb E_B := \mathbb B_n\times_{\mathbf{B}\mathrm{Top}(n)^{\sqcup}} B^\sqcup \to \Gamma.
$$
(实际上 $E_B$ 依赖于映射 $\theta$, 只是在记号中省略.)

算畴 $\mathbb E_B$ 的颜色范畴为
$$
(\mathbb E_B)_{\langle 1 \rangle} = \mathbf{B}\mathrm{Top}(n)\times_{\mathbf{B}\mathrm{Top}(n)} B = B.
$$

**例**. 当 $B = {*}$ 时, $\mathbb E_B = \mathbb E_n$. 进一步, 我们不仅可以考虑 $\mathbf{B}\mathrm{Top}(n)$ 的基点这一个点, 还可以同时考虑一族点, 即有函子
$$
  \mathbf{B}\mathrm{Top}(n)\to\mathsf{Operad},
$$
$$
(\theta\colon {*}\to\mathbf{B}\mathrm{Top}(n))\mapsto\mathbb E_{\theta}.
$$
换言之, 有生象群 $\mathrm{Top}(n)$ 在算畴 $\mathbb E_n$ 上的一个[作用](群作用.md).

**例**. 当 $B = \mathbf{B}\mathrm{Top}(n)$, $\theta = \mathrm{id}_{\mathbf{B}\mathrm{Top}(n)}$ 时, $\mathbb E_B = \mathbb B_n$.

### 基本性质

**不交并**. 

## 算畴 $\mathbb E_M$

设 $M$ 为 $n$ 维流形, 记 $\operatorname{Sing}M$ 为 $M$ 表现的[生象](生象.md).

考虑范畴 $\mathbf{B}\mathrm{Top}(n)_{/M}$, 对象为开嵌入 $\mathbb{R}^n\to M$, 态射为开嵌入 $\mathbb{R}^n\to\mathbb{R}^n$ 以及[同痕](同痕.md)
$$
\begin{array}{ccc}
\mathbb{R}^n & \rightarrow & \mathbb{R}^n \\
 & \searrow & \downarrow \\
 &  & M.
\end{array}
$$
注意这个同痕的选择空间一般不平凡.

**命题** ([Lurie HA](LurieHA.md) 5.4.5.2). $\mathbf{B}\mathrm{Top}(n)_{/M}$ 为[生象](生象.md), 且有等价
$$
\mathbf{B}\mathrm{Top}(n)_{/M} \simeq \operatorname{Sing}M, (f\colon \mathbb{R}^n\to M)\mapsto f(0).
$$

这个等价给出映射
$$
\operatorname{Sing}M \to \mathbf{B}\mathrm{Top}(n),
$$
直观上即 $M$ 的[切丛](切丛.md)的分类映射. 记该映射通过前一节所述方式定义的算畴为 $\mathbb E_M$, 即
$$
\mathbb E_M := \mathbb B_n\times_{\mathbf{B}\mathrm{Top}(n)^\sqcup} (\mathbf{B}\mathrm{Top}(n)_{/M})^{\sqcup}.
$$

## 算畴 $\mathsf{Disk}(M)$

考虑算畴 $\mathsf{Disk}(M)\to\Gamma$,
- 其颜色为 $\mathbb{R}^n$ 到 $M$ 的开嵌入 $\mathbb{R}^n\hookrightarrow M$, 或可等价地表述为 $M$ 中同胚于 $\mathbb{R}^n$ 的开集 $U\subset M$ (这里有一个参数化的问题, 但带不带参数化得到的范畴是等价的, 见 [Lurie](LurieHA.md) 的 Remark 5.4.5.8);
- 其 $\langle m\rangle$ 上的对象为 $m$ 个颜色的序列;
- 对于 $\Gamma$ 中的态射 $\alpha\colon \langle m \rangle \to \langle k \rangle$, 为对每个 $i\in\{1,\cdots,m\}$ 指定互不相交的子集 $S_i\subset\{1,\cdots,k\}$, 算畴 $\mathsf{Disk}(M)\to\Gamma$ 在 $\alpha$ 上的态射空间 $\operatorname{Hom}^\alpha((U_i),(V_j))$ 是一个[命题](命题(同伦类型论).md) (也就是要么有一个态射, 要么没有态射): 有一个态射 $(U_i)\to (V_j)$ 当且仅当对任意 $j\in S_i$ 有 $V_j\subset U_i$, 且对同一个 $i$, 所有 $V_j$ 互不相交.

由定义, 算畴 $\mathsf{Disk}(M)\to\Gamma$ 的颜色范畴 $(\mathsf{Disk}(M))_{\langle 1\rangle}$ 为 $M$ 中嵌入圆盘构成的[偏序集](偏序集.md). 注意这里没有同痕, 没有非平凡 $2$-态射, 并且有些 $1$-态射是不可逆的.

由定义有自然的算畴态射
$$
\mathsf{Disk}(M) \to \mathbb B_n,
$$
直观上对每一组嵌入 $(f_i\colon \mathbb{R}^n\hookrightarrow M)$ 仅保留 $\mathbb{R}^n$ 的部分, 同时记住圆盘之间的嵌入.

另外还有算畴态射
$$
\mathsf{Disk}(M) \to (\mathbf{B}\mathrm{Top}(n)_{/M})^{\sqcup},
$$
两边的对象的直观都是一组嵌入 $(f_i\colon \mathbb{R}^n\hookrightarrow M)$, 但左边为 $(1,1)$-范畴, 右边为 $(\infty,1)$-范畴.

进一步, 有交换图
$$
\begin{array}{ccc}
\mathsf{Disk}(M) & \rightarrow & (\mathbf{B}\mathrm{Top}(n)_{/M})^{\sqcup} \\
\downarrow &  & \downarrow \\
\mathbb B_n & \rightarrow & (\mathbf{B}\mathrm{Top}(n))^{\sqcup},
\end{array}
$$
从而由 $\mathbb E_M$ 的定义有唯一的算畴态射
$$
\mathsf{Disk}(M) \to \mathbb E_M.
$$

**引理** (5.4.5.10). 上述算畴态射在颜色范畴上的函子
$$
\mathsf{Disk}(M)_{\langle 1 \rangle}\to(\mathbb E_M)_{\langle 1 \rangle} = \operatorname{Sing}(M)
$$
将[偏序集](偏序集.md) $\mathsf{Disk}(M)_{\langle 1 \rangle}$ [表现的生象](生象完备化.md) (即对全体态射的局部化) 等同于 $\mathbb E_M$ 的颜色范畴即 $\operatorname{Sing}(M)$. 这是一个值得深思的结论, 事实上用[偏序集](偏序集.md)可以表现任何[生象](生象.md).

**引理** (5.4.5.11). 算畴态射 $\mathsf{Disk}(M) \to \mathbb E_M$ 是算畴的弱近似.

**定理** (5.4.5.9). 上述算畴态射给出代数范畴之间的全忠实函子
$$
\mathsf{Alg}_{\mathbb E_n}(\mathcal C) \to \mathsf{Alg}_{\mathsf{Disk}(M)}(\mathcal C),
$$
其像恰为局部常值 $\mathsf{Disk}(M)$-代数的全子范畴. 这里 $\mathsf{Disk}(M)$-代数可理解为对每个圆盘 $U\subset M$ 指定一个对象 $A(U)$, 对每组互不相交的子圆盘 $V_1,\cdots,V_m\subset U$ 指定一个态射 $A(V_1)\otimes\cdots \otimes A(V_m)\to A(U)$, 而局部常值指的是对任意子圆盘 $V\subset U$ 态射 $A(V)\to A(U)$ 为同构.