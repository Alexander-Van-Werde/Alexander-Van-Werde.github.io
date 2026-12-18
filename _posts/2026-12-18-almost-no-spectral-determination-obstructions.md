---
layout: single
title: "Almost no spectral determination obstructions"
author: ziqing
---

**Author:** {{ site.data.authors[page.author].name }}

The goal of this post is to show heuristically that there are no obstructions for spectral determination except potentially at a finite region of $${\rm Spec}\ \mathbb{Z}[x]$$.

**Warning**: Some mild assumptions might be dropped from statements in this post, hence these statements might be slightly incorrect by themselves, and many proofs of the statements in this post are omitted. All graphs are labeled.

## Setup

First, let us recall some concepts from the last post.

A *generalized spectrum* is a pair $$(\phi, \psi)$$ of coprime polynomials of degree $$n$$ with integer coefficients. The exact formula of $$\phi$$ and $$\psi$$ does not matter in this post, since the heuristics below work for all $$\phi$$ and $$\psi$$, as long as they are coprime.

The graph class $${\cal G}$$ is the collection of all (isomorphism classes of) graphs with a fixed $$(\phi, \psi)$$, which we assumed to be nonempty. The ring $${\cal T} := \mathbb{Z}[x] / (\phi, \psi)$$ is finite since $$\phi$$ and $$\psi$$ are coprime. Let $${\rm SA}$$ be the collection of self-annihilating ideals of $${\cal T}$$.

Last post shows that there exists a natural embedding:

$$
{\cal G} \hookrightarrow {\rm SA}.
$$

(In the last post, I forgot to say that $${\cal G}$$ consists only isomorphism classes.)

We would be able to prove that the spectral determination, namely $${\cal G}$$ is of size $$1$$, if we could prove that $${\rm SA}$$ is of size $$1$$. In reality, $${\rm SA}$$ might be larger than $$1$$, but let us work towards showing that $${\rm SA}$$ is of size $$1$$, and we will see at the end of the post that it is "almost correct", but there are some obstacles in a finite region.

## Localization

Since $${\cal T}$$ is a quotient of $$\mathbb{Z}[x]$$, it is natural to study the scheme $${\rm Spec}\ \mathbb{Z}[x]$$. Its closed points are maximal ideals $$(p, \beta)$$, where $$p$$ is a prime and $$\beta$$ is an irreducible polynomial over $$\mathbb{F}_p$$.

The two polynomials correspond to two curves $$V(\phi)$$ and $$V(\psi)$$ in $${\rm Spec}\ \mathbb{Z}[x]$$, and $${\rm Spec}\ {\cal T}$$ is the intersection of these two curves. It has only finitely many closed points (maximal ideals of $${\cal T}$$). From now on, the letter $$m$$ always stands for a maximal ideal of $${\cal T}$$.

Every self-annihilating ideal of $${\cal T}$$ can be shown to be the product of self-annihilating ideals of $${\cal T}_m$$, where $${\cal T}_m$$ is the localization at $$m$$. Let $${\rm SA}_m$$ be the collection of self-annihilating ideals of local $${\cal T}_m$$.

**Thm.** $${\rm SA} = \prod_{m} {\rm SA}_m$$.

## Singularity and quadruple points

Now, suppose that $$V(\phi)$$ is regular at $$m$$. So, the localization of $$\mathbb{Z}[x]/(\phi)$$ at $$m$$ is a discrete valuation ring, and hence $${\cal T}_m$$ is a chain ring in the following sense.

**Def.** A *chain ring* is a ring whose ideals form a total order with respect to inclusion.

The ideals of a local chain ring are just powers of its maximal ideal. For a local chain ring of length $$n$$ with maximal ideal $$\pi$$, the annihilator of $$\pi^i$$ is $$\pi^{n - i}$$. Therefore, a local chain ring has at most one self-annihilating ideal.

The arguments above work the same if we swap $$\phi$$ for $$\psi$$. Hence, we have the following result.

**Thm.** If either $$V(\phi)$$ or $$V(\psi)$$ is regular at $$m$$, then $$\lvert{\rm SA}_m\rvert = 1$$.

Therefore, if $$\lvert{\rm SA}_m\rvert > 1$$, then both $$V(\phi)$$ and $$V(\psi)$$ have singularities at $$m$$. Let $$\phi'$$ and $$\psi'$$ be the derivatives of $$\phi$$ and $$\psi$$. Then, any point $$m$$ with $$\lvert{\rm SA}_m\rvert > 1$$ must be in the quadruple intersection of $$V(\phi), V(\phi'), V(\psi), V(\psi')$$.

**Thm.** $${\rm SA} = \prod_m {\rm SA}_m$$, where $$m$$ runs over quadruple points.

## Number of triple/quadruple points

Let us pretend for now that the curves $$V(\phi)$$, $$V(\phi')$$ and $$V(\psi)$$ are random. We leave out $$V(\psi')$$ since it is kind of determined by the other three curves. Next, we estimate the number of triple/quadruple points.

Given a prime power $$q$$, the probability of a fixed maximal ideal $$(p, \beta)$$ with $$p^{\deg \beta} = q$$ in a random curve in $${\rm Spec}\ \mathbb{Z}[x]$$ is roughly $$q^{-1}$$. So, the probability of a fixed maximal ideal being a triple point is roughly $$q^{-3}$$. Since there are roughly $$q$$ maximal ideals with $$p^{\deg \beta} = q$$, the number of expected triple point is

$$
\sum_{q} q^{-2}.
$$

This number is bounded away from zero. So, we should expect the existence of triple points, and it is indeed the case. However, if we restrict our attention to $$q \geq q_0$$ for a fixed $$q_0$$, then the number of expected triple point is roughly $$q_0^{-1}$$. Therefore, we should expect that there are no triple points with sufficiently large $$q$$.

**Heuristic.** $${\rm SA}_m$$ is of size $$1$$ for all $$m$$ with $$p^{\deg \beta} > q_0$$, where $$q_0$$ is independent of $$\phi$$ and $$\psi$$.

This heuristic can be rephrased as: there are no obstructions to spectral determination at "large" $$m$$.

## Small maximal ideals

When $$q$$ is small, $$\lvert{\rm SA}_m\rvert > 1$$ can happen, hence considering only $${\rm SA}$$ is not enough to prove $$\lvert{\cal G}\rvert = 1$$. In this case, we need to analyze those "graphical self-annihilating ideals" come from $${\cal G} \hookrightarrow {\rm SA} \to {\rm SA}_m$$. This will be the topic in the next post.
