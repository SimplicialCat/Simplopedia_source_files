---
title: Tangle Hypothesis
tag: 讲稿
author: [SimplicialCat](SimplicialCat.md)
---

In this page I collect material for my final presentation of professor Reshetikhin's course "Knots and 3-manifolds" in 2026 fall. I try to list all essential ideas to the story. Due to the time limit, some content may not appear in the actual presentation.

This page contains no AI-generated content.

## Conventions

This talk uses the concept of $(\infty,n)$-categories. To make notation more friendly, we will just call them $n$-categories.

- A $0$-category can be thought of as a space.
- A $1$-category is what we usually call a category.
- An $n$-category can have noninvertible $i$-morphisms for $i\leq n$.

**How to think of an $n$-category?**

To me, the best way to think of an $n$-category $\mathcal C$ is as a rule that assigns every mesh the space of diagrams in $\mathcal C$ of that shape. Technically, it is a presheaf on the category of meshes.

- $\mathcal C (*)$ is the space of objects in $\mathcal C$;
- $\mathcal C (*\to *)$ is the space of morphisms in $\mathcal C$;
- $\mathcal C (\begin{array}{ccc}* & \rightarrow & * \\ \downarrow & \Rightarrow & \downarrow \\ * & \rightarrow & *\end{array})$ is the space of $2$-morphisms in $\mathcal C$;
- $\mathcal C (* \to * \to *)$ is the space of composable pairs of morphisms in $\mathcal C$;
- composition is given by the map $\mathcal C (*\to *\to *) \to \mathcal C (*\to *)$;
- etc.

In this talk, we will informally describe an $n$-category by merely describing its $i$-morphisms. But from the description, the composition is almost evident.

## Framed submanifolds

To fully understand the statement of Tangle Hypothesis, we have to introduce the correct notion of [framed manifolds and submanifolds](标架流形.md).

**Definition**. Let $n,k$ be natural numbers and let $0\leq i\leq k$. An $(n+k)$-framing on an $(n+i)$-dimensional manifold $X$ is a trivialization of $T_X\oplus\mathbb{R}^{k-i}$.

**Definition**. Let $X$ be an $(n+k)$-framed $(n+i)$-manifold and $M\subset X$ be an $i$-dimensional submanifold. A $k$-framing of $M$ is a null homotopy of the Gauss map $M\to\mathrm{Gr}_n (\mathbb{R}^{n+k})$ given by the normal bundle of $M\subset X$. Equivalently, it is a trivialization of the map $\nu_M\hookrightarrow (T_X\oplus\mathbb{R}^{k-i})|_M$ compatible with the given trivialization of $T_X\oplus\mathbb{R}^{k-i}$. The latter formulation helps to define compatibility of framings across boundaries.


A framing of a submanifold is not just a trivialization of its normal bundle. For example, consider $\mathbb{R}^{1+1}$ with the usual $(1+1)$-framing and the submanifold $S^1\subset\mathbb{R}^{1+1}$. The normal bundle is trivial but the Gauss map $S^1\to\mathrm{Gr}_1 (\mathbb{R}^{1+1}) = \mathbb{R}P^1$ is not null-homotopic.

Let us consider $k$-framings of a point in an $(n+k)$-framed $n$-manifold ($n,k\geq 1$). By definition, it is a null homotopy of $*\to\mathrm{Gr}_n (\mathbb{R}^{n+k})$, which is a loop. Up to equivalence there are $\pi_1\mathrm{Gr}_n (\mathbb{R}^{n+k})$ different framings.
We have
$$
\pi_1 \mathrm{Gr}_n (\mathbb{R}^{n+k}) \simeq 
\begin{cases}
\mathbb{Z} / 2 & n+k\geq 3\\
\mathbb{Z} & n+k=2
\end{cases}
.
$$
This means that in almost all cases, a framing of a point can be identified as a $+ / -$ sign, while for $n=k = 1$ a framing is labeled by an integer.

If the codimension $n$ tends to infinity, then the concept of a $k$-framed submanifold converges to that of a $k$-framed manifold. This is manifest in e.g. the fact that
$$
\operatorname{colim}_{n\to\infty}\mathrm{Gr}_n(\mathbb{R}^{n+k}) = \mathbf{B}\mathrm{O}(k).
$$

## The category of tangles

Let $n,k$ be natural numbers.
Given an $(n+k)$-framed $n$-manifold $V$, we may define a $k$-category $\mathsf{Tang}_k^V$. It can be roughly described as follows.

- An object $X$ of $\mathsf{Tang}_k^V$ is a $k$-framed compact $0$-dimensional submanifold of $V$.
- A $1$-morphism $X\to Y$ is a $k$-framed $1$-dimensional submanifold of $V\times [0,1]$ that intersects $V\times \{0\}$ at $X$, and $V\times \{1\}$ at $Y$.
- For $i \leq k$, an $i$-morphism between $(i-1)$-morphisms is an $i$-dimensional $k$-framed submanifold of $V\times [0,1]^i$ that intersects the boundary at prescribed places (and satisfies some transversality conditions).

The following picture shows a $1$-morphism of $\mathsf{Tang}_1^{\mathbb{R}^2}$.

<img src="/assets/tangle-Tang-1-E2.svg" alt="" width="270" style="display:block; margin:auto;">

In the case of $\mathsf{Tang}_1^{\mathbb{R}^2}$, the framing on an object can be regarded as the choice of a $+ / -$ sign for each point.

The case $V = \mathbb{R}^n$ is particularly important because of the following fact.

**Fact**. $\mathsf{Tang}_k^{\mathbb{R}^n}$ is a rigid $\mathbb E_n$-monoidal $k$-category.



## $\mathbb E_n$-structure

We now explain the concept of an $\mathbb E_n$-structure. It is an algebraic structure where elements can be "tensored together along $\mathbb{R}^n$".

- An $\mathbb E_1$-monoidal category is just a **monoidal category**: objects can be tensored together along a line (so they must be linearly ordered).
- An $\mathbb E_2$-monoidal category is a **braided monoidal category**: objects can be tensored along a plane (so one object can travel around another in loops, resulting in nontrivial automorphisms).
- An $\mathbb E_n$-monoidal category ($2 < n < \infty$) has more structure than a braiding, but is still not symmetric in general because of higher homotopies.
- An $\mathbb E_\infty$-monoidal category is a **symmetric monoidal category**: objects can be tensored along any direction in any order.

The configuration space of points in $\mathbb{R}^n$
$$
\bigsqcup_{i\geq 0}\operatorname{Conf}_i(\mathbb{R}^n)
$$
gives an important example of an $\mathbb E_n$-monoid (in fact, the free $\mathbb E_n$-monoid generated by one element).

The following picture shows one particular multiplication of two elements in the free $\mathbb E_2$-monoid.

<img src="/assets/E2-monoid.svg" alt="" width="450" style="display:block; margin:auto;">

## Duals and adjoints

The category $\mathsf{Tang}_k^{\mathbb{R}^n}$ has duals for all objects and adjoints for all $i$-morphisms $(i < k)$. (A $k$-morphism in a $k$-category cannot have adjoints unless it is invertible.)

The dual of an object just inverts its $+ / -$ signs.

The folloing picture shows a $1$-morphism $f\colon {\ast\ast}\to\varnothing$ in $\mathsf{Tang}_2^{\mathbb{R}^1}$ and its adjoint $f^\vee\colon \varnothing\to{\ast\ast}$.

<img src="/assets/tangle-adjoint-example.svg" alt="" width="450" style="display:block; margin:auto;">

The next picture shows the counit $f^{\vee}f\to\mathrm{id}_{\ast\ast}$.

<img src="/assets/tangle-adjoint-example-counit.svg" alt="" width="400" style="display:block; margin:auto;">

In a similar way we can construct the adjoint for any $i$-morphism $(i < k)$ by reflecting it across the boundary on one side. The unit (counit) is obtained by gradually removing the middle part of the composition $ff^\vee$ ($f^\vee f$).

## Statement of the Tangle Hypothesis

Let $\mathcal C$ be an $\mathbb E_n$-monoidal $k$-category with duals. The Tangle Hypothesis states that any object $x$ in $\mathcal C$ determines a unique $\mathbb E_n$-monoidal functor
$$
\mathsf{Tang}_k^{\mathbb R^n} \to \mathcal C
$$
sending the point $*\in\mathbb{R}^n$ to $x$. In other words, $\mathsf{Tang}_k^{\mathbb{R}^n}$ is the free rigid $\mathbb E_n$-monoidal category generated by one object.

Note an interesting special case $k=0$. The space $\mathsf{Tang}_0^{\mathbb E_n}$ is just the free $\mathbb E_n$-monoid generated by one element.

The case $k=1$ deserves some special explanation. By definition, an object of $\mathsf{Tang}_1^{\mathbb{R}^1}$ is a finite set of points on $\mathbb{R}^1$, each labeled with an integer. The point with label $0$ has a left dual $(-1)$ and a right dual $(+1)$ (see the picture below), and the left and right duals are not the same.

<img src="/assets/tangle-hypothesis-example-1.svg" alt="" width="450" style="display:block; margin:auto;">

## The category of (co)bordisms

The category of (co)bordisms $\mathsf{Bord}_k$ is a symmetric monoidal $k$-category.

- An object $X$ of $\mathsf{Bord}_k$ is a framed compact $0$-manifold (where framing means a choice of a $+ / -$ sign for each point).
- A $1$-morphism $f\colon X\to Y$ is a framed $1$-manifold $M$ with $\partial M = \overline{X} \sqcup Y$.
- For $i\leq k$, an $i$-morphism between $(i-1)$-morphisms is a framed $i$-manifold with prescribed boundary.

This category is very much like $\mathsf{Tang}_k^V$, but objects and morphisms are not embedded into any ambient space.
Intuitively, one may think of $\mathsf{Bord}_k$ as $\mathsf{Tang}_k^{\mathbb{R}^\infty}$.

**Fact**. For a fixed compact manifold with boundary $M$, the space of embeddings $M\to\mathbb{R}^\infty$ is contractible.

When the ambient dimension $n$ tends to infinity, an embedded submanifold in $\mathbb{R}^n$ just becomes a manifold.

**Fact**. The category of (co)bordisms is a kind of limit of categories of tangles when the ambient dimension tends to infinity:
$$
\operatorname{colim}_{n\to\infty}\mathsf{Tang}_k^{\mathbb{R}^n} = \mathsf{Bord}_k.
$$

## The Cobordism Hypothesis

Let $\mathcal C$ be a symmetric monoidal $k$-category with duals. The Cobordism Hypothesis states that any object $x$ in $\mathcal C$ determines a unique symmetric monoidal functor
$$
\mathsf{Bord}_k \to \mathcal C
$$
sending the point $*$ to $x$.

Therefore, the Cobordism Hypothesis is a corollary (the limiting case) of the Tangle Hypothesis.

## Ribbon categories

A ribbon category is a rigid $\mathbb E_2$-monoidal category with some extra structures.

The free ribbon category generated by one object may be denoted $\mathsf{Tang}_1^{\mathbb{R}^2,\mathrm{or}}$. It is analogous to $\mathsf{Tang}_1^{\mathbb{R}^2}$ but its morphisms are $1$-dimensional submanifolds in $\mathbb{R}^3$ with a trivialization of their normal bundles.

Given a ribbon category $\mathcal C$, any object $x$ in $\mathcal C$ determines a unique ribbon functor
$$
\mathsf{Tang}_1^{\mathbb R^2,\mathrm{or}} \to \mathcal C
$$
sending the point $*\in\mathbb{R}^n$ to $x$.

This is a consequence of the "oriented" Tangle Hypothesis.