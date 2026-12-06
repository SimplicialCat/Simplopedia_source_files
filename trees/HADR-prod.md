---
title: HADR - 积与余积
tag: 讲稿
author: [SimplicialCat](SimplicialCat.md)
---

## 余积幺半范畴

**注**. 由于方向约定相反, [Lurie HA](LurieHA.md) 所讨论的[积幺半范畴](积幺半范畴.md)在本讲义中为余积幺半范畴.

考虑如下范畴 $\Gamma^\sqcup$:

- 其对象为 $\langle n \rangle$ 配备子集 $I\subset\{1,\cdots,n\}$,
- 态射 $(\langle n \rangle,I) \to (\langle m \rangle,J)$ 为对每个 $i\in\{1,\cdots,n\}$ 指定互不相交的 $S_i\subset \{1,\cdots,m\}$, 满足 $i\in I$ 时 $S_i\subset J$.

函子 $\Gamma^\sqcup\to\Gamma$ 为推前纤维化, 对应函子 $\Gamma \to \mathsf{Poset}$,
$$
    \langle n \rangle \mapsto \operatorname{Sub}(\{1,\cdots,n\}) = \{\top,\bot\}^n.
$$
该纤维化有截面 $s\colon \Gamma\to\Gamma^\sqcup$, $\langle n \rangle\mapsto (\langle n \rangle, \{1,\cdots,n\})$.

**构造** (2.4.1.4). 给定范畴 $\mathcal C$, 我们构造 $\Gamma$ 上的范畴 $\widetilde {\mathcal C}^\sqcup\to\Gamma$, 满足
$$
    \operatorname{Hom}_{\mathsf{Cat}_{/\Gamma}}
    (\mathcal X,\widetilde {\mathcal C}^\sqcup) 
    \simeq
    \operatorname{Hom}_{\mathsf{Cat}}(\mathcal X\times_{\Gamma}\Gamma^\sqcup, \mathcal C).
$$
换言之, 记 $p\colon \Gamma^\sqcup\to \Gamma$, $q\colon \Gamma^\sqcup\to 1$, 则上述操作是 $q_!p^*$ 的右伴随
$p_*q^*$. 直观上, $\widetilde {\mathcal C}^\sqcup = p_* q^* \mathcal C$ 在 $\langle n \rangle$ 上的纤维为函子范畴 $\mathsf{Fun}(\operatorname{Sub}\{1,\cdots,n\},\mathcal C)$.
记
$$
    \mathcal C^\sqcup\subset\widetilde {\mathcal C}^\sqcup
$$
为保持[余积](和(范畴论).md)的函子 $f\colon \operatorname{Sub}(\{1,\cdots,n\}) \to \mathcal C$ 构成的全子范畴. 因此直观上 $\mathcal C^{\sqcup}$ 的一个对象为 $\mathcal C$ 的 $n$ 个对象, 它们具有余积.

**命题**. $\mathcal C^{\sqcup}\to\Gamma$ 构成[对称幺半范畴](对称幺半范畴.md) (即 Segal 纤维化), 当且仅当 $\mathcal C$ 具有[余积](和(范畴论).md).

注意到 $p$ 的截面 $s$ 给出自然变换 $\mathcal X\to \mathcal X\times_{\Gamma}\Gamma^{\sqcup}$, 故 (取 $\mathcal X = \mathcal C^{\sqcup}$) 有自然的函子
$$
    \mathcal C^{\sqcup}\to \mathcal C.
$$
直观上它将 $n$ 个具有余积的对象的余积算了出来.

