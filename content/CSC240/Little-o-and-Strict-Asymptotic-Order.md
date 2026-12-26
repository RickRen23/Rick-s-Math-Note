---
title: "Does Big-O without Theta imply little-o?"
aliases:
  - Little-o and strict asymptotic order
  - Arbitrarily small versus eventually small
courses: [CSC240]
tags:
  - csc/asymptotic-analysis
  - math/logic
  - math/real-analysis
  - math/order-theory
---

# Does Big-O without Theta imply little-o?

CSC240 · Exercises 9–10 · [[#Where my proof changed the quantifiers|The missing step]] · [[#Two subsequences settle the question|Counterexample]] · [[#What if the ratio converges?|Repair]]

I tried to prove the converse by elimination. Big-O gives me an upper bound on the ratio. If the functions are not in the same Theta class, the ratio cannot have a positive lower bound. What else can it do but go to zero?

**It can keep coming back to one.**

> [!abstract] The implication that survives
> For $f,g\colon\mathbb N_{>0}\to\mathbb R_{>0}$,
> $$
> f\in o(g)\quad\Longrightarrow\quad
> f\in O(g)\ \land\ f\notin\Theta(g).
> $$
> The converse fails in general. It holds if $f(n)/g(n)$ has a finite limit.

## The forward proof

Set $r_n=f(n)/g(n)$. Since $g(n)>0$, dividing inequalities by $g(n)$ preserves their direction. Here *eventually* means for every $n\ge N$ for some positive integer $N$.

| Statement | Condition on the ratio |
| --- | --- |
| $f\in O(g)$ | For some $C>0$, eventually $r_n\le C$. |
| $f\in\Omega(g)$ | For some $a>0$, eventually $r_n\ge a$. |
| $f\in\Theta(g)$ | Both of the preceding bounds hold. |
| $f\in o(g)$ | For every $c>0$, eventually $r_n<c$. The threshold may depend on $c$. |

Suppose $f\in o(g)$. Taking $c=1$ gives $f\in O(g)$. If $f\in\Theta(g)$, there is some $a>0$ with $r_n\ge a$ for $n\ge N_1$. Taking $c=a$ in the little-o definition gives $r_n<a$ for $n\ge N_2$. At $n=\max\{N_1,N_2\}$ these inequalities contradict each other. $\square$

## Where my proof changed the quantifiers

My argument was correct up to this point.

$$
f\in O(g)\ \land\ f\notin\Theta(g)
\quad\Longrightarrow\quad f\notin\Omega(g).
$$

Now negate the lower bound, keeping the threshold visible.

$$
\begin{aligned}
f\notin\Omega(g)
&\iff \neg\bigl(\exists c>0\ \exists N\ \forall n\ge N,\ r_n\ge c\bigr)\\
&\iff \forall c>0\ \underbrace{\forall N\ \exists n\ge N}_{\text{somewhere in every tail}},\quad r_n<c.\\[5pt]
f\in o(g)
&\iff \forall c>0\ \underbrace{\exists N\ \forall n\ge N}_{\text{everywhere in one tail}},\quad r_n<c.
\end{aligned}
$$

Fix $c=1/2$. In the first statement someone else picks the cutoff and I only have to find **one** later term below $1/2$. In the second I have to pick a cutoff that works for **every** later term. The upper bound from Big-O gives me no control over how often the ratio returns above $1/2$.

## Two subsequences settle the question

Take $g(n)=n$ and let $f$ agree with $g$ on the odd integers but stay at $1$ on the even integers.

$$
f(n)=
\begin{cases}
n & n\text{ odd},\\
1 & n\text{ even}.
\end{cases}
\qquad
r_n=1,\ \frac12,\ 1,\ \frac14,\ 1,\ \frac16,\ldots
$$

1. **Big-O holds.** For every $n\ge1$, $f(n)\le g(n)$. Take $C=1$.
2. **Theta fails.** Given any $a>0$ and any $N$, choose an even $n>\max\{N,1/a\}$. Then $r_n=1/n<a$. This defeats every proposed positive lower bound.
3. **Little-o fails.** Fix $c=1/2$. For every $N$ there is an odd $n\ge N$ with $r_n=1$. No cutoff works for this single $c$.

In analysis language, the infimum of every tail is $0$ and the supremum of every tail is $1$. Thus $\liminf r_n=0$ and $\limsup r_n=1$. Little-o would require both to be zero.

## What if the ratio converges?

My first thought was to take the limit itself as the lower bound. But $n/(n+1)\to1$ and every term is below $1$. I need room on both sides of the limit.

Suppose $r_n\to L\in\mathbb R$. Positivity gives $L\ge0$. If $L>0$, choose $\varepsilon=L/2$. Eventually,

$$
\left|r_n-L\right|<\frac L2
\quad\Longrightarrow\quad
\frac L2\,g(n)<f(n)<\frac{3L}{2}\,g(n).
$$

This proves $f\in\Theta(g)$. Hence $f\notin\Theta(g)$ forces $L=0$, exactly the definition of $f\in o(g)$ for positive functions. In fact, a finite limit already gives an eventual upper bound, so the Big-O hypothesis is redundant here.

## What does strict order mean here?

Write $f\preceq g$ when $f\in O(g)$. Identifying functions that bound each other gives the equivalence classes $[f]=\Theta(f)$. In the resulting partial order,

$$
[f]<[g]\iff f\in O(g)\ \land\ f\notin\Theta(g).
$$

The [[#Two subsequences settle the question|odd and even example]] separates two meanings of “strictly slower.” Strict order rules out a reverse Big-O bound. Little-o additionally requires the ratio to vanish.

## Does individual monotonicity fix the converse?

> [!question] Try the factorial idea again
> Suppose both $f$ and $g$ are strictly increasing and unbounded. Must $[f]<[g]$ now imply $f\in o(g)$?

> [!hint]- Hint
> Multiply both functions in the counterexample by the same positive function. What happens to their ratio?

> [!success]- Solution
> Take $F(n)=n!\,f(n)$ and $G(n)=n!\,g(n)$. Both values at index $n$ lie in $[n!,n\cdot n!]$. Since $n\cdot n!<(n+1)!$, both functions increase strictly and tend to infinity. The ratio $F(n)/G(n)$ is unchanged, so the converse still fails.
>
> If the **ratio itself** is eventually monotone, the situation changes. Positivity and the Big-O bound make its tail bounded, so the monotone convergence theorem gives a finite limit. The [[#What if the ratio converges?|limit argument]] now applies.
