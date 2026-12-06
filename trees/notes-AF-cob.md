---
title: 配边假设 (AF)
tag: 笔记
author: [SimplicialCat](SimplicialCat.md)
---

参考文献: [Ayala–Francis, The cobordism hypothesis](AyalaFrancisCob.md)

合集: [](mfd-cat.md)

## 前置内容

本文可视为 Ayala–Francis(–Rozenblyum) [流形与高阶范畴系列文章](mfd-cat.md)的阶段性集成之作, 故在此我们梳理前面作品的主旨.

### AFR1. 分层空间与范畴

参考文献: [Ayala–Francis–Rozenblyum, A stratified homotopy hypothesis](AyalaFrancisRozenblyumStrat.md)

相关笔记: [](strat-cat.md)

把[单形](单纯形范畴.md)做成[分层空间](分层.md), 从而可以[探测](探测.md)一大类我们关心的分层空间. 具体地, 这种分层空间称为**锥光滑分层空间**, 但我们简称为分层空间; 它们构成一个 $(\infty,1)$-范畴 $\mathsf{Strat}$, 其中同伦视为相等, 也就是直线 $\mathbb{R}$ 等价于一个点.

嵌入函子 $\Delta\hookrightarrow\mathsf{Strat}$ 给出一个[脉](脉.md)函子, 称为[出路范畴](出路范畴.md)函子 $\mathrm{Exit}\colon \mathsf{Strat}\to\mathsf{Cat}$.

反过来, 我们又可以通过 $\mathrm{Exit}$, 用分层空间去探测范畴, 给出脉函子 $\mathsf{Cat}\to\mathsf{Psh}(\mathsf{Strat})$.

进一步, 我们可以写出具体的条件判定 $\mathsf{Psh}(\mathsf{Strat})$ 的对象何时来自一个范畴; 除单纯生象的 Segal 条件和完备性 (泛等性) 外, 还有一个新的条件即锥局部性.

通过这个故事, 我们可以通过定义 $\mathsf{Strat}$ 上的满足一些条件的预层来定义一个范畴. 文章用这种方法定义了两个重要的范畴, 万有出路范畴 $\mathsf{Exit}$ 与丛的分类空间 $\mathsf{Bun}$, 函子 $\mathsf{Exit} \to \mathsf{Bun}$ 即万有的可构造丛, 每个可构造丛 $X \to K$ 都给出拉回图
$$
\begin{array}{ccc}
\mathrm{Exit}(X) & \rightarrow & \mathsf{Exit} \\
\downarrow &  & \downarrow \\
\mathrm{Exit}(K) & \rightarrow & \mathsf{Bun}.
\end{array}
$$

### 范畴的分解同调

参考文献: [Ayala–Francis–Rozenblyum, Factorization homology I: higher categories](AyalaFrancisRozenblyumI.md)

相关笔记: [](notes-fact.md)

胞腔实现函子
$$
\langle - \rangle \colon \Theta_n^{\mathrm{op}} \to \mathsf{cDisk}_n^{\mathrm{vfr}}
$$
的脉函子给出
$$
\mathfrak C\colon (\mathsf{cDisk}_n^{\mathrm{vfr}})^{\mathrm{op}} \to \mathsf{Cat}_{(\infty,n)}\subset\mathsf{Psh}(\Theta_n),
$$
进而 $\mathfrak C$ 的[脉](脉.md)函子, 也即沿 $\langle - \rangle$ 的[右 Kan 扩张](Kan扩张.md)给出函子
$$
\mathsf{Cat}_{(\infty,n)} \to \mathsf{Fun}(\mathsf{cDisk}_n^{\mathrm{vfr}},\mathsf{Ani}).\ (\star)
$$

**注**. 作者在勘误中表明 $\langle - \rangle$ 一般**不是**[全忠实函子](全忠实函子.md), 这就导致 $(\star)$ 的全忠实性失败.

一般 $(\infty,n)$-范畴的分解同调就定义为函子
$$
\int \colon \mathsf{Cat}_{(\infty,n)}\to \mathsf{Fun}(\mathsf{cDisk}_n^{\mathrm{vfr}},\mathsf{Ani})\hookrightarrow \mathsf{Fun}(\mathsf{cMfd}_n^{\mathrm{vfr}},\mathsf{Ani}),
$$
其中后一个函子是沿 $\mathsf{cDisk}_n^{\mathrm{vfr}}\hookrightarrow\mathsf{cMfd}_n^{\mathrm{vfr}}$ 的[左 Kan 扩张](Kan扩张.md); 具体地,
$$
\int_M \mathcal C = \operatorname{colim}_{D\in\mathsf{cDisk}_n^{\mathrm{vfr}},D\to M}\operatorname{Hom}(\mathfrak C(D),\mathcal C).
$$

## 3 缠结假设

带基点 $(\infty,k)$-范畴 $\mathbf{B}^n\mathsf{Tang}_k^{\mathrm{fr},\mathbb{R}^n}$ 的万有性质是: 对任意含对偶的 $(\infty,k)$-范畴 $\mathcal C$,

$$
\operatorname{Hom}(\mathbf{B}^n\mathsf{Tang}_k^{\mathrm{fr},\mathbb{R}^n},\mathcal C) = \operatorname{End}^n_{\mathcal C} (1).
$$