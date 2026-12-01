---
layout: single
title: "Initial impressions - New ideas"
date: 2026-12-01
tags:
  - Initial-Impressions
author: alexander
---

**Author:** {{ site.data.authors[page.author].name }}

It took a while for me to get around to writing on the new ideas!
In part, this is because digesting the 96-page manuscript is a substantial task.
Nikita, Ziqing, and I however recently met up in Shenzhen, and made some good progress.
While we still do not understand all details, I would like to report on some of the insights that we have been able to extract.

I'll start by recalling the proof strategy.
Hereafter, I'll discuss some of the new insights in the manuscript for both the deterministic sufficient conditions and the probabilistic theory.

## Reminder: the proof strategy

Recall that the general proof strategy was also outlined in my [previous post](https://almost-all-dgs.net/2026/10/20/InitialImpressionsLiterature.html).
References and some proofs for claims in the subsequent outline can be found in that post.

Let $$e = (1,\ldots,1)^T$$ be the all-ones vector.
Recall that a result by Johnson and Newman ([1980](https://doi.org/10.1016/0095-8956(80)90058-1)) states that graphs $$G,H$$ have the same generalized spectrum if and only if there exists an orthogonal matrix $$Q$$ with $$Qe = e$$ that relates their adjacency matrices by conjugacy:

$$
A_H = Q A_G Q^T.
$$

Moreover, under the mild condition that $$\det(W_G) \neq 0$$ where $$W_G\in \mathbb{Z}^{n\times n}$$ is the so-called *walk matrix* with columns $$e, A_Ge,\ldots,A_G^{n-1}e$$, the orthogonal matrix has rational entries $$Q\in \mathbb{Q}^{n\times n}$$.
The condition $$\det(W_G)\neq 0$$ holds with high probability as $$n\to \infty$$, due to O'Rourke and Touri ([2015](https://arxiv.org/abs/1511.05080)), so we work on this event from here on.

The key challenge is then to bound the *level* of the rational orthogonal matrix $$Q$$:

$$
\ell := \min\{L\geq 1: LQ \in \mathbb{Z}^{n\times n} \}.
$$

A line of work by Wang and others developed deterministic sufficient conditions to this end.
For example, the theory of the walk matrix shows that $$\ell \mid \det(W_G)$$ and moreover every prime divisors $$p\mid \ell$$ satisfies $$p^2 \mid \det(W_G)$$.
Thus,

$$
\ell \leq \prod_p p^{e_p} \ \textnormal{ with }\ e_p :=
\begin{cases}
    0 & \textnormal{ if } p^2\nmid \det(W)\\
    \max\{e\geq 2: p^e \mid \det(W_G) \} & \textnormal{ if }p^2 \mid \det(W_G).
\end{cases}
$$

Previous work of Nikita and myself ([2026](https://arxiv.org/abs/2603.26932)) developed methods to study the law of $$\det(W_G)$$ when $$G$$ is a random graph by connecting to random $$\mathbb{Z}[x]$$-modules.
One could hope to use such an approach to show that $$\det(W_G)$$ is square-free with non-zero probability.
Moreover, when $$\det(W_G)$$ is not square-free, there should only be finitely many nonzero exponents $$e_p$$ and one should expect that these are all relatively small.
If one could prove this, then this would imply that almost all graphs are determined by their generalized spectrum, since it is known due to Wang and Zhao ([2025](https://arxiv.org/abs/2509.05781)) that cospectrality through a rational orthogonal matrix with a fixed level has asymptotic probability zero.

To actually make this idea rigorous however still required a substantial amount of work.
For one thing, one would likely require different probabilistic arguments to understand the event where $$p^e \mid \det(W_G)$$ for a fixed prime $$p$$ (which can happen with non-negligible probability) and separately to rule out the potential contribution of large primes $$p$$ that are growing with $$n$$ (which should ultimately not happen, but proving this tends to be technical).

## Brief summary of some new ideas

What follows below discusses two key new ideas that are present in the LLM output:

1. There is some new deterministic theory that works with ideals in a quotient of $$\mathbb{Z}[x]$$ instead of $$\det(W_G)$$.
   This theory has some appealing aspects that are of independent interest.
   I will discuss these aspects and the relation to previous literature.
2. Large prime arguments are done using a different sufficient condition, which has the notable advantage that it only relies on the reduction of the matrix modulo $$p$$ instead of the reduction modulo $$p^2$$.

In passing, I would also like to briefly point out that many ideas used in the preprint relate closely to previous literature in classical random matrix theory.
To name just one example, a trick that is used in the probabilistic arguments to replace the role of the the all-ones vector by a random $$\pm 1$$ vector.
This trick it is also prominently used in the proofs by O'Rourke and Touri on the controllability of random graphs.
It is useful in the probabilistic arguments as it gives additional randomness different from the matrix that can be exploited.

There are also many other relations to previous literature.
I will however not expand on these points in the present post, and constraint myself to the two key ideas above.

## Deterministic theory: Ideals parametrize cospectral mates

It can be shown that two graphs are generalized cospectral if and only if they have share characteristic polynomials $$\det(xI - A)$$, and moreover the polynomials defined by $$e^T \operatorname{adj}(xI - A) e$$ are equal.
Here, $$\operatorname{adj}(\cdot)$$ refers to the adjugate matrix.

Let us fix some pair of integer polynomials $$\varphi, \psi \in \mathbb{Z}[x]$$.
As was alluded to in a previous post by Ziqing, the deterministic sufficient condition used in the manuscript associates to every graph $$G$$ with $$\det(xI - A_G) = \varphi$$ and $$e^T \operatorname{adj}(xI - A_G ) e = \psi$$ an ideal $$I_G$$ in the ring $$T := \mathbb{Z}[x]/(\varphi, \psi)$$.
Moreover, this ideal $$I_G$$ is equal to its own annihilator in $$T$$.

It turns out that the map from graphs in a fixed generalized cospectrality class to self-annihilating ideals in $$T$$ is injective.
This implies the following sufficient condition:

**Proposition 1.** *If the ring $$T$$ has the property that there is a unique ideal $$I\subseteq T$$ with $$I = \operatorname{Ann}_T(I)$$, then $$G$$ is characterized by its generalized spectrum.*

It can happen with non-negligible probability that the ring $$T$$ has multiple self-annihilating ideals, but it turns out that this is typically only mildly so.
That is, if one considers the maximal ideals of $$\mathfrak{m} = (p,\beta(x))$$ of $$\mathbb{Z}[x]$$ then it turns out that there are typically only finitely many such maximal ideals where the localized ring $$T_{\mathfrak{m}}$$ fails to have a unique self-annihilating ideal.
In such a case, one can still establish effective bounds on the level $$\ell$$ of potential rational orthogonal matrices, which is sufficient to boost the probability to one.

It appears to us that this new deterministic theory is not absolutely necessary for the probabilistic arguments.
The theory for the walk matrix could also have enabled level bounds.

This being said, the ideal-theoretic approach has some appealing parallels to the classical *Latimer–MacDuffee correspondence* ([1933](https://en.wikipedia.org/wiki/Latimer%E2%80%93MacDuffee_theorem)).
Consider an integer matrix $$M\in \mathbb{Z}^{n\times n}$$, not necessarily symmetric.
Then, it holds for every $$G\in \operatorname{GL}_n(\mathbb{Z})$$ that $$G M G^{-1}$$ is trivially again an integer matrix with the same characteristic polynomial.
These cospectral mates could be viewed as the trivial mates, similar to how conjugating the adjacency matrix of a graph by a permutation corresponds to an isomorphic graph which trivially has the same spectrum.
It turns out that non-trivial cospectral mates are parametrized by ideals!

Matrices $$M_1,M_2\in \mathbb{Z}^{n\times n}$$ are said to be *$$\operatorname{GL}(\mathbb{Z})$$-equivalent* if there exists some $$G\in \operatorname{GL}_n(\mathbb{Z})$$ with $$M_2 = G M_1 G^T$$.
Further, let us say that ideals $$I_1,I_2 \subseteq R$$ in a commutative integral domain are in the same *ideal class* if there exists some $$k$$ in the fraction field $$\operatorname{Frac}(R)$$ with $$I_2 = k I_1$$.

**Theorem 1. (Latimer–MacDuffee)** *Consider an irreducible monic polynomial $$\varphi\in \mathbb{Z}[x]$$. Then, there is an explicit bijective correspondence between the $$\operatorname{GL}(\mathbb{Z})$$-equivalence classes of integer matrices with characteristic polynomial $$\varphi$$ and ideal classes of the ring $$\mathbb{Z}[x]/\varphi\mathbb{Z}[x]$$.*

See Taussky ([1949](https://doi.org/10.4153/CJM-1949-026-1)) for a short proof.
One may wonder if ideal-theoretic perspectives can also give a one-to-one correspondence for generalized cospectral mates of undirected graphs?
We are working on this and believe that it is indeed possible, although some additional constraints are needed on the ideal beyond only being self-annihilating.
The bijective nature of such a correspondence would suggest that ideals provide the "correct" algebraic perspective.

**Remark.** Ideal-theoretic methods can also be used to give sufficient conditions to rule out classical adjacency cospectrality.
(That is, without generalized spectrum.)
This is the subject of an forthcoming work whose inception predates the present preprint.

## Probabilistic theory for large primes and maximal ideals

As was explained following Proposition 1, one can still establish level bounds if the sufficient condition fails to apply by quantifying how badly it fails.
The latter is done by studying the local rings $$T_{\mathfrak{m}}$$ indexed by maximal ideals $$\mathfrak{m} = (p,\beta(x))$$ of $$\mathbb{Z}[x]$$.
Here, $$p\in \mathbb{Z}$$ is a prime number and $$\beta(x)\in \mathbb{Z}[x]$$ is a monic polynomial with irreducible reduction modulo $$p$$.

Ultimately, only a small number maximal ideals $$\mathfrak{m}$$ will actually contribute.
Proving this however requires ruling out the contribution of "large maximal ideals" with large $$p$$ or large $$\beta$$.
This involves large prime problems, which tend to be very technical as mentioned in the outline of the proof strategy.

Such large prime problems would also be necessary in the theory based on the square-freeness of $$\det(W_G)$$.
To study the latter, however, one needs to do large prime problems which truly depend on the reduction of the matrix modulo $$p^2$$.
As I sketched in my previous post on previous literature, large prime problems that depend on "mod $$p^2$$ reasons" are particularly technical.
For example, the simpler question to rigorously prove how frequently $$\det(A)$$ is square-free when $$A$$ is the adjacency matrix of a random graph is open for this reason.

For this reason, it was interesting to observe that the manuscript rather had a method to only have to deal with "mod $$p$$ reasons" in the large prime problems.
This exploited the following sufficient condition:

**Lemma.** *Assume that $$p\mid \ell$$. Then, there exists some non-zero subspace $$U \subseteq \mathbb{F}_p^n$$ with the following properties: (i) The subspace is $$A$$-invariant, $$AU \subseteq U$$. (ii) It is totally isotropic, $$u^T v = 0$$ for all $$u,v \in U$$. (iii) It orthogonal to the all-ones vector, $$u^T e = 0$$ for all $$u\in U$$.*

The existence of such $$U$$ is not too hard to check using that generalized cospectrality implies the existence of a rational orthogonal matrix with $$Qe = e$$ and $$Q A_G Q^T \in \mathbb{Z}^{n\times n}$$.
Specifically, one can consider $$U = \operatorname{Im}(\ell Q)$$.

The lemma's contraposition implies that the non-existence of such an $$U$$ is sufficient to rule out the event where $$p\mid \ell$$.
Note that this only depends on the reduction of $$A\bmod p$$, not on the reduction modulo $$p^2$$.
This large prime problem hence only requires "mod $$p$$ reasons"!
As explained in my [previous post](https://almost-all-dgs.net/2026/10/20/InitialImpressionsLiterature.html), large prime problems mod $$p^2$$ are very difficult and only known in a few examples.

While it still takes significant effort to rule out large primes, the fact that it can be done using only "mod $$p$$" obstructions is helpful.
This idea was new to me.
Nikita and I had not realized that "mod $$p$$" suffices before the current preprint, which contributed to our feeling that a full resolution would still take many years.
(Well, the result would also have taken a long time to work out given the idea that "mod $$p$$" suffices for large primes, but less long.)
