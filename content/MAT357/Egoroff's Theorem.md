---
tags:
  - MAT357
  - measure-theory
  - real-analysis
aliases:
  - Egoroff's Theorem
  - Egorov's Theorem
---

# 2.33 Egoroff's Theorem

> **Theorem 2.33 (Egoroff).** Suppose that $\mu(X)<\infty$, and $f_1,f_2,\dots$ and $f$ are measurable complex-valued functions on $X$ such that $f_n\to f$ a.e. Then for every $\varepsilon>0$ there exists $E\subset X$ such that $\mu(E)<\varepsilon$ and $f_n\to f$ uniformly on $E^c$.

## Idea of the proof

For each accuracy $1/k$, the points at which $|f_j-f|\ge 1/k$ for some $j\ge n$ form a decreasing sequence of measurable sets whose intersection is null. Since $\mu(X)<\infty$, continuity of $\mu$ from above lets us choose a starting index $n_k$ so that this "bad tail" has measure less than $\varepsilon/2^k$. Removing the union of these bad tails leaves a set on which the convergence is uniform; the union itself has measure less than $\varepsilon$.

## Proof

Fix $\varepsilon>0$. For integers $n,k\ge 1$, define
$$
A_{n,k}
= \left\{x\in X : |f_j(x)-f(x)|\ge \frac{1}{k}\ \text{for some }j\ge n\right\}
= \bigcup_{j=n}^{\infty}\left\{x\in X : |f_j(x)-f(x)|\ge \frac{1}{k}\right\}.
$$
Because $f_j$ and $f$ are measurable, each $f_j-f$ is measurable, and hence every $A_{n,k}$ is measurable.

For each fixed $k$, the sets $A_{n,k}$ decrease as $n$ increases:
$$
A_{1,k}\supset A_{2,k}\supset A_{3,k}\supset\cdots.
$$
Moreover,
$$
\bigcap_{n=1}^{\infty} A_{n,k}
= \left\{x\in X : |f_j(x)-f(x)|\ge \frac{1}{k}\ \text{for infinitely many }j\right\}.
$$
Every point of this intersection is a point at which $f_j(x)$ does not converge to $f(x)$. Since $f_j\to f$ almost everywhere, the set of non-convergence is contained in a measurable null set, so
$$
\mu\left(\bigcap_{n=1}^{\infty} A_{n,k}\right)=0.
$$
Also $\mu(A_{1,k})\le \mu(X)<\infty$. Therefore, by continuity of $\mu$ from above,
$$
\lim_{n\to\infty}\mu(A_{n,k})=0.
$$

For each $k\ge 1$, choose $n_k\ge 1$ so large that
$$
\mu(A_{n_k,k})<\frac{\varepsilon}{2^k}.
$$
(We may choose $n_1<n_2<\cdots$; if necessary, increase the previously chosen indices, since the sets $A_{n,k}$ decrease with $n$.) Now set
$$
E=\bigcup_{k=1}^{\infty} A_{n_k,k}.
$$
Then $E$ is measurable, and by countable subadditivity,
$$
\mu(E)
\le \sum_{k=1}^{\infty}\mu(A_{n_k,k})
< \sum_{k=1}^{\infty}\frac{\varepsilon}{2^k}
= \varepsilon.
$$

It remains to prove that $f_n\to f$ uniformly on $E^c$. Let $x\in E^c$. Then $x\notin A_{n_k,k}$ for every $k\ge 1$, which means precisely that
$$
|f_j(x)-f(x)|<\frac{1}{k}\qquad\text{for all }j\ge n_k.
$$
Now let $\eta>0$. Choose $k\ge 1$ such that $1/k<\eta$. Then for every $j\ge n_k$ and every $x\in E^c$,
$$
|f_j(x)-f(x)|<\frac{1}{k}<\eta.
$$
Thus, for every $\eta>0$ there is an index $n_k$ (independent of $x\in E^c$) such that $|f_j(x)-f(x)|<\eta$ for all $j\ge n_k$ and all $x\in E^c$. This is exactly uniform convergence on $E^c$. $\square$

## Remarks

1. **The exceptional null set is absorbed into $E$.** The proof does not assume that $f_j\to f$ everywhere; the points where convergence fails are contained in $\bigcup_{k\ge1}A_{n_k,k}=E$ and therefore do not affect the uniform convergence on $E^c$.

2. **Where finiteness of $\mu(X)$ is used.** It is used in the step $\mu(A_{n,k})\to 0$, which follows from continuity from above only when $\mu(A_{1,k})<\infty$. The result can fail on infinite measure spaces. For example, on $\mathbb R$ with Lebesgue measure, let $f_n=\mathbf 1_{(n,\infty)}$. Then $f_n\to 0$ pointwise, but for every set $E$ with finite measure and every $n$, the ray $(n,\infty)$ has infinite measure and therefore meets $E^c$. Hence
   $$
   \sup_{x\in E^c}|f_n(x)-0|=1\qquad\text{for all }n,
   $$
   so the convergence is not uniform on $E^c$.
