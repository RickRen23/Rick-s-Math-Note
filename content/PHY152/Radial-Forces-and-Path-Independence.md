---
title: "Does a conservative radial force need an inverse-square law?"
aliases:
  - Conservative radial forces
  - From Coulomb's law to a general radial force
courses: [PHY151, PHY152]
tags:
  - physics/mechanics
  - physics/electrostatics
  - math/line-integrals
---

[[Physics-Index|Physics index]] · PHY151 / PHY152

# Does a conservative radial force need an inverse-square law?

## Where does the inverse square enter the proof?

While working through the proof for a point charge, I tried replacing $kQq/r^2$ with an arbitrary continuous function $f(r)$. Could I still do the integral using only the initial and final distances?

**Yes.** The inverse square first matters when we want an explicit formula for the Coulomb potential. By then, we have already proved path independence.

For a fixed source charge $Q$ at the origin and a moving charge $q$, write $k=1/(4\pi\varepsilon_0)$. The electric field is $\mathbf E=kQ\,\mathbf e_r/r^2$. The force that does work is $\mathbf F=q\mathbf E$. Watch what happens to the two factors in the work integral:

$$
W_{A\to B}
=\int_C
\underbrace{\frac{kQq}{r^2}}_{\text{depends only on }r}
\underbrace{\mathbf e_r\cdot d\boldsymbol\ell}_{dr}.
$$

The second factor is the geometric step. Along a circular arc centered at the origin, the particle moves but its distance from the origin stays fixed. Along an inward segment, that distance decreases. So the projection must be **signed**.

> [!note]- Original sketch · Projecting a displacement onto the radius
> ![[Radial-Force-Sketch.webp]]
> The sketch records the first attempt. In the derivation below, the radial projection is signed, and the change in potential energy is the negative of the work done by the electric force.

## Why the projection equals the change in radius

Let $\mathbf x$ be the position relative to the fixed center, $r=\|\mathbf x\|>0$, $\mathbf e_r=\mathbf x/r$, and $d\boldsymbol\ell=d\mathbf x$. Differentiate $r^2=\mathbf x\cdot\mathbf x$:

$$
2r\,dr=2\mathbf x\cdot d\mathbf x
\quad\Longrightarrow\quad
\boxed{\mathbf e_r\cdot d\boldsymbol\ell=dr}.
$$

Here $dr$ can be negative, while the length $\|d\boldsymbol\ell\|$ is always nonnegative. Replacing $dr$ by $|dr|$ would make an outward trip and its exact reversal contribute with the same sign.

## The general theorem

> [!abstract] Radial forces with radius-dependent strength
> Let $f:(0,\infty)\to\mathbb R$ be continuous. On $\mathbb R^n\setminus\{0\}$, the force $\mathbf F(\mathbf x)=f(r)\mathbf e_r$ is conservative. The scalar $f(r)$ is the signed radial component, positive outward and negative inward.

Choose a reference radius $r_0>0$ and define $G(r)=\int_{r_0}^{r}f(s)\,ds$. For any piecewise smooth path $\mathbf x(t)$ from $A$ to $B$ avoiding the origin, the chain rule gives

$$
\begin{aligned}
\mathbf F(\mathbf x(t))\cdot\mathbf x'(t)
&=f(r(t))\,r'(t)\\
&=\frac{d}{dt}G(r(t)).
\end{aligned}
$$

Integrating in time gives

$$
\boxed{W_{A\to B}=G(r_B)-G(r_A)=\int_{r_A}^{r_B}f(s)\,ds.}
$$

The radius may turn around any number of times. Each excursion that returns to the same radius contributes zero net work, even if it ends at a different point on the sphere.

## One proof for three forces

The work done by the field and the change in potential energy have opposite signs:

$$
\Delta U=U(B)-U(A)=-W_{A\to B},
\qquad U(r)=-G(r)+C.
$$

| Force | Signed radial component $f(r)$ | Potential energy $U(r)$ up to a constant |
| --- | --- | --- |
| Coulomb force | $kQq/r^2$ | $kQq/r$ |
| Newtonian gravity | $-GMm/r^2$ | $-GMm/r$ |
| Isotropic spring with zero rest length | $-\kappa r$ | $\tfrac12\kappa r^2$ |

For the original point charge, moving from $r_1$ to $r_2$ gives

$$
W_{1\to2}=kQq\left(\frac1{r_1}-\frac1{r_2}\right),
\qquad
\Delta U=kQq\left(\frac1{r_2}-\frac1{r_1}\right).
$$

**Sign check.** Two positive charges repel. As they move farther apart, the electric force does positive work and their potential energy decreases.

## Can the strength vary with angle?

> [!question] Try this with two concentric circles
> Suppose $\mathbf F=f(r,\theta)\mathbf e_r$ is continuous on the punctured plane. Prove that it is conservative if and only if $f$ is independent of $\theta$. The projection identity still holds. Which step of the proof above could fail?

> [!hint]- Hint
> Move outward from radius $a$ to $b$ along the ray at angle $\alpha$. Follow the outer circle to angle $\beta$, return inward along that ray, then close the path on the inner circle. Which two pieces do work?

> [!success]- Proof and a counterexample
> The circular arcs contribute zero. If the field is conservative, for every $0<a<b$ we get
>
> $$
> 0=\oint_C\mathbf F\cdot d\boldsymbol\ell
> =\int_a^b\bigl[f(r,\alpha)-f(r,\beta)\bigr]dr.
> $$
>
> Fix $a$ and differentiate with respect to $b$. Continuity gives $f(b,\alpha)=f(b,\beta)$. Since we can choose any $a<b$ and any two angles, the radial component depends only on radius. The converse follows from the general theorem.
>
> For a concrete counterexample, take $f(r,\theta)=F_0(2+\cos\theta)$ with $F_0>0$. The force points outward everywhere. Go out at $\alpha=0$ and return at $\beta=\pi$. The work around the loop is $3F_0(b-a)-F_0(b-a)=2F_0(b-a)>0$.

## Back to electrostatics

A pair of fixed source charges generally produces a field with no single radial center. Each charge still contributes an endpoint difference measured from its own position. Adding those differences gives another endpoint difference. This explains why superposition preserves conservativity even when it destroys radial symmetry.
