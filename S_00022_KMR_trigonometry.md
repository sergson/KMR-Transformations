<!-- 
License: CC BY-SA 4.0 (see LICENSE-CC.md)
-->

### For Theoretical Content
- All mathematical formulations and documentation must be licensed under **CC BY-SA 4.0**
- When adding new theoretical content, include the header:
```markdown
<!-- 
License: CC BY-SA 4.0 (see LICENSE-CC.md)
-->
```
# 22. Complex KMR Continuation: The Genesis of Trigonometry

**Author**: Sergei Terikhov  
**Date**: 18.10.2026 - 14.12.2026

## Abstract

We show that complexifying the KMR chain parameter — replacing the real $K$ by $K=jt$ — produces a perfect circle in the complex plane, and that classical sine and cosine appear as rational projections of the complex flow. Here

$$
X=A\odot K=\frac{A}{1+AK}
$$

denotes the KMR transform of a fixed real $A$ by the chain parameter $K$, and the *direct flow* is the one-parameter family

$$
K\mapsto X(K)=A\odot K,\qquad X(0)=A,
$$

i.e. the trajectory of $X$ as the chain parameter $K$ varies. Trigonometry is not imported from outside: it is born from the division operation of the complex projective Abel basis. The construction is self-contained and requires only the chain algebra of S_00020.

Before the complex continuation, §22.0 establishes the algebraic origin of the imaginary unit $j$. The direct KMR flow satisfies $X'=-X^2$ (S_00009, §9.3). For real $X$, $X'\le 0$; a positive derivative requires $X^2<0$. Extending the value domain by a symbol $j$ with $j^2=-1$ gives $X=\pm j\sqrt{X'}$, i.e. the two branches of the square root of a negative number. §22.8 shows that for each fixed equation ($A\odot K=X$ or $A\oslash K=X$) the four formal targets $j,-j,1/j,-1/j$ collapse to two distinct values, and hence produce exactly two distinct inverse parameters $K$.

## 22.0. The Flow Equation and the Algebraic Origin of $j$

**Notation.** Throughout this section we write $j$ for the imaginary unit, with $j^2=-1$. This agrees with the convention used in S_00009, S_00020, and S_00021. The symbol $i$ is reserved in the repository for indices (chain step, iteration number), so $j$ is used for the imaginary unit to avoid collision. In the Python reference (§22.7), the built-in `1j` is the same algebraic symbol $j$.

### 22.0.1. The direct flow and its equation

For a fixed real $A$, the direct KMR flow is the one-parameter family of transformations

$$
K\mapsto X(K)=A\odot K=\frac{A}{1+AK},\qquad X(0)=A.
$$

Here $K$ is the chain parameter (the "time" of the flow) and $X(K)$ is the value of the transformed quantity. From S_00009, §9.3, Theorem 2 (Dual Generators), this flow satisfies

$$
\frac{\partial}{\partial K}(A\odot K)=-(A\odot K)^2.
$$

For completeness, derive this directly. Put

$$
X(K)=A\odot K=\frac{A}{1+AK}.
$$

Differentiating with respect to $K$,

$$
\frac{dX}{dK}
=A\frac{d}{dK}(1+AK)^{-1}
=A(-1)(1+AK)^{-2}\cdot A
=-\frac{A^2}{(1+AK)^2}.
$$

Since

$$
X=\frac{A}{1+AK},
\qquad
X^2=\frac{A^2}{(1+AK)^2},
$$

we obtain

$$
X'=-X^2. \qquad (22.0.1)
$$

### 22.0.2. Real trajectories cannot have positive derivative

Assume $A\in\mathbb{R}$, $K\in\mathbb{R}$, and $X(K)\in\mathbb{R}$. Then $X^2\ge 0$, and (22.0.1) gives

$$
X'=-X^2\le 0.
$$

Thus along a real KMR trajectory the function $X(K)$ is non-increasing. A positive derivative $X'>0$ is impossible in the real domain.

### 22.0.3. Positive derivative forces a quadratic extension

Let $K_0\in\mathbb{R}$ be a point at which a positive derivative is required:

$$
X'(K_0)=c>0.
$$

From (22.0.1),

$$
X(K_0)^2=-c.
$$

Since $c>0$, the right-hand side is negative. No real number has a negative square. Therefore $X(K_0)$ cannot be real.

Extend the value domain by a symbol $j$ with

$$
j^2=-1.
$$

Write

$$
X(K_0)=u+jv,\qquad u,v\in\mathbb{R}.
$$

Then

$$
(u+jv)^2=u^2-v^2+2juv.
$$

Equating the real and imaginary parts of

$$
u^2-v^2+2juv=-c+0j
$$

gives

$$
u^2-v^2=-c,\qquad 2uv=0.
$$

From $2uv=0$, either $u=0$ or $v=0$. If $v=0$, then $u^2=-c<0$, which is impossible for real $u$. Hence $u=0$. Substituting into $u^2-v^2=-c$ gives

$$
-v^2=-c,\qquad v^2=c,\qquad v=\pm\sqrt{c}.
$$

Therefore

$$
X(K_0)=\pm j\sqrt{c}. \qquad (22.0.2)
$$

For $c=1$,

$$
X(K_0)^2=-1,\qquad X(K_0)=\pm j. \qquad (22.0.3)
$$

### 22.0.4. The two branches

The equation $X^2=-1$ has exactly two roots in the quadratic extension:

$$
X=j,\qquad X=-j.
$$

They are related by

$$
\frac{1}{j}=\frac{j}{j^2}=\frac{j}{-1}=-j,
\qquad
-\frac{1}{j}=-(-j)=j.
$$

No principal branch is selected here: $j$ is an algebraic symbol, and both signs are retained. At $X=\pm j$ the flow equation gives

$$
X'=-X^2=-(-1)=1>0.
$$

Thus both branches realize the same positive derivative $1$.

### 22.0.5. What the flow equation does and does not select

At a fixed point $K_0$, prescribing $X'(K_0)=c>0$ imposes the algebraic condition

$$
X(K_0)^2=-c.
$$

This condition contains only $X^2$, so it fixes the magnitude $\sqrt{c}$ and leaves the sign $\pm$ free. The sign is fixed only by the target value $X(K_0)$.

**Remark.** The differential equation $X'=-X^2$ itself is not invariant under $X\mapsto -X$. Only the algebraic condition at a fixed derivative is even in $X$. The two branches $X=\pm j$ are therefore not obtained from one another by a global sign flip of a solution; they are two possible target values with the same prescribed slope.

## 22.1. Imaginary Chain Parameter

Let the modulation parameter of the KMR chain become purely imaginary:

$$
K=jt.
$$

Then

$$
f^{t}(x)=\frac{x}{1+jtx}=x\odot(jt),
$$

a homogeneous chain of length $t$ with purely imaginary parameter. Denote $u=1/x$ (real), $z=f^t(x)$ (complex):

$$
\frac{1}{z}=u+jt
\implies
z(t)=\frac{1}{u+jt}=\frac{u-jt}{u^2+t^2}.
$$

Separating real and imaginary parts:

$$
\mathop{\mathrm{Re}} z=\frac{u}{u^2+t^2},
\qquad
\mathop{\mathrm{Im}} z=-\frac{t}{u^2+t^2}.
$$

**Chain reading.** An imaginary parameter rotates the chain in the complex plane. The step $K=jt$ is still a Möbius map, but its trajectory is a circle rather than a hyperbola. This is the precise sense in which trigonometry is a chain phenomenon: the chain $\odot(jt)$ is the generator of rotation.

## 22.2. The Circle Invariant

Squaring and adding:

$$
(\mathop{\mathrm{Re}} z)^2+(\mathop{\mathrm{Im}} z)^2
=\frac{1}{u^2+t^2}.
$$

Reduction to canonical form gives:

$$
\left(\mathop{\mathrm{Re}} z-\frac{1}{2u}\right)^2
+(\mathop{\mathrm{Im}} z)^2
=\left(\frac{1}{2u}\right)^2.
$$

The point $z(t)$ therefore describes a perfect circle in the complex plane with radius $R=1/(2|u|)$, centered at $(1/(2u),0)$, provided $u\neq 0$. (At $u=0$ the flow reduces to $z(t)=-j/t$ on the imaginary axis, and the circle form degenerates.)

**Contrast with real 2D.** The real 2D cross-chain of S_00021 preserves a quadratic form of signature $(+,-)$, giving hyperbolas. The complex chain here preserves a form of signature $(+,+)$, giving circles. The transition is exactly the replacement of a real parameter by a purely imaginary one.

## 22.3. Sine and Cosine as Rational Projections

Classical $\sin$ and $\cos$ are rational projections of the complex KMR flow. Put

$$
\theta(t)=\operatorname{atan2}(t,u),
$$

so that $\theta(t)\in(-\pi,\pi]$ and $\theta(t)=\arctan(t/u)$ when $u>0$. Then

$$
\cos\theta(t)=\frac{u}{\sqrt{u^2+t^2}},
\qquad
\sin\theta(t)=\frac{t}{\sqrt{u^2+t^2}}.
$$

These expressions are exactly the normalizations of $\mathop{\mathrm{Re}} z$ and $-\mathop{\mathrm{Im}} z$ by the modulus $|z|=1/\sqrt{u^2+t^2}$ (not by the circle radius $R=1/(2|u|)$ from §22.2).
In other words, trigonometry is not introduced from outside — circular rotation is born from the division operation of the complex projective Abel basis, i.e. from an **imaginary-parameter chain**.

## 22.4. Relation to Euler's Formula

Let

$$
\theta(t)=\operatorname{atan2}(t,u)
$$

(with $\theta(t)=\arctan(t/u)$ when $u>0$). The complex flow can be written

$$
z(t)=\frac{1}{u+jt}
=\frac{1}{\sqrt{u^2+t^2}}
\left(\cos\theta(t)-j\sin\theta(t)\right).
$$

Equivalently,

$$
\frac{z(t)}{|z(t)|}=e^{-j\theta(t)},
$$

so the complex chain of parameter $jt$ is a rotation by angle $\theta(t)$. Euler's formula is thus the polar form of the KMR complex chain; the Möbius step $x\odot(jt)$ and the rotation $e^{-j\theta(t)}$ are two views of the same object.

**Iteration.** Iterating the chain $n$ times adds the parameter:

$$
x\odot(jt)\odot\cdots\odot(jt)=x\odot(jnt).
$$

In the polar form, $\theta(t)$ is replaced by

$$
\theta(nt)=\operatorname{atan2}(nt,u).
$$

Note that in general $\theta(nt)\neq n\theta(t)$: the parameter is additive, the angle is not. The chain analogue of de Moivre's formula therefore holds at the level of parameter addition, not at the level of angle multiplication.

## 22.5. Conclusion

Complexifying the KMR chain parameter produces:

- a perfect circle in the complex plane (§22.2);
- classical $\sin,\cos$ as rational projections of the flow (§22.3);
- Euler's formula as the polar form of the chain (§22.4);
- the chain analogue of de Moivre's formula: iteration adds the parameter $jt\mapsto jnt$, which is parameter addition in the tangent parametrization (§22.4). This is not the angle law $\theta\mapsto n\theta$; in general $\theta(nt)\neq n\theta(t)$.

Trigonometry is not an external import. It is what the KMR chain looks like when the parameter is imaginary.

## 22.6. Appendix: Summary

| Object | Formula |
| :--- | :--- |
| Complex flow | $z(t)=\dfrac{1}{u+jt}$ |
| Components | $\mathop{\mathrm{Re}} z=\dfrac{u}{u^2+t^2},\quad \mathop{\mathrm{Im}} z=-\dfrac{t}{u^2+t^2}$ |
| Circle radius | $R=\dfrac{1}{2\lvert u\rvert}$ |
| Projections | $\cos\theta=\dfrac{u}{\sqrt{u^2+t^2}},\quad \sin\theta=\dfrac{t}{\sqrt{u^2+t^2}},\quad \theta=\operatorname{atan2}(t,u)$ |
| Euler form | $z/\lvert z\rvert=e^{-j\theta},\quad \theta=\operatorname{atan2}(t,u)$ |

## 22.7. Python Reference

Python's built-in imaginary unit `1j` is the same algebraic symbol $j$.

```python
"""
KMR Complex Continuation: Reference Implementation
License: GPL 3.0 (see LICENSE)
"""
from __future__ import annotations

import math
from typing import Tuple


def complex_flow(u: float, t: float) -> complex:
    """z(t) = 1 / (u + j t)."""
    return 1.0 / complex(u, t)


def complex_components(u: float, t: float) -> Tuple[float, float]:
    """Return (Re z, Im z) for z = 1 / (u + j t)."""
    denom = u * u + t * t
    if denom == 0.0:
        return (float("nan"), float("nan"))
    return (u / denom, -t / denom)


def complex_invariant(u: float, t: float) -> float:
    """|z|^2 = 1 / (u^2 + t^2)."""
    denom = u * u + t * t
    if denom == 0.0:
        return float("nan")
    return 1.0 / denom


def trig_projection(u: float, t: float) -> Tuple[float, float]:
    """(cos theta, sin theta) as projections of the complex flow."""
    norm = math.sqrt(u * u + t * t)
    if norm == 0.0:
        return (float("nan"), float("nan"))
    return (u / norm, t / norm)
```

## 22.8. Two Branches of the Square Root and the Multiplicity of $K$

Here $\overline{z}$ denotes the complex conjugate of $z$.

### 22.8.1. Inverse map for a fixed target

Let $A\neq 0$ and let $X\neq 0$ be a target value. 
The targets used below are $X=\pm j$ with real $A\neq 0$; hence $X\neq 0$ and $X\neq A$, so the divisions in (22.8.1) are legitimate.
From

$$
X=A\odot K=\frac{A}{1+AK}
$$

we solve for $K$ step by step:

$$
X(1+AK)=A,
$$

$$
X+XAK=A,
$$

$$
XAK=A-X,
$$

hence

$$
K=\frac{A-X}{XA}=\frac{1}{X}-\frac{1}{A}. \qquad (22.8.1)
$$

The same expression can be written through $\oslash$ and $\odot$. Indeed,

$$
A\oslash\frac{1}{X}
=\frac{A}{1-A/X}
=\frac{AX}{X-A},
$$

so

$$
-\left(A\oslash\frac{1}{X}\right)^{-1}
=-\frac{X-A}{AX}
=\frac{1}{X}-\frac{1}{A}.
$$

Similarly,

$$
A\odot\left(-\frac{1}{X}\right)
=\frac{A}{1-A/X}
=\frac{AX}{X-A},
$$

and therefore

$$
-\left(A\odot\left(-\frac{1}{X}\right)\right)^{-1}
=\frac{1}{X}-\frac{1}{A}.
$$

Thus

$$
K=\frac{1}{X}-\frac{1}{A}
=-\left(A\oslash\frac{1}{X}\right)^{-1}
=-\left(A\odot\left(-\frac{1}{X}\right)\right)^{-1}.
\qquad (22.8.2)
$$

### 22.8.2. The four formal targets

Using $j^2=-1$, we have

$$
\frac{1}{j}=\frac{j}{j^2}=\frac{j}{-1}=-j,
\qquad
-\frac{1}{j}=-(-j)=j.
$$

The four formal targets collapse to two distinct numbers:
$\{j,-j,1/j,-1/j\}=\{j,-j\}$.

#### Direct equation $A\odot K=X$

From (22.8.2),

$$
K=\frac{1}{X}-\frac{1}{A}
=-\left(A\oslash\frac{1}{X}\right)^{-1}
=-\left(A\odot\left(-\frac{1}{X}\right)\right)^{-1}.
$$

| Target $X$ | $K$ from $A\odot K=X$, written via $\oslash$ | $K$ from $A\odot K=X$, written via $\odot$ | Simplified $K$ |
| :--- | :--- | :--- | :--- |
| $j$ | $-\left(A\oslash(-j)\right)^{-1}$ | $-\left(A\odot j\right)^{-1}$ | $-j-\dfrac{1}{A}$ |
| $-j$ | $-\left(A\oslash j\right)^{-1}$ | $-\left(A\odot(-j)\right)^{-1}$ | $j-\dfrac{1}{A}$ |
| $1/j$ | $-\left(A\oslash j\right)^{-1}$ | $-\left(A\odot(-j)\right)^{-1}$ | $j-\dfrac{1}{A}$ |
| $-1/j$ | $-\left(A\oslash(-j)\right)^{-1}$ | $-\left(A\odot j\right)^{-1}$ | $-j-\dfrac{1}{A}$ |

#### Inverse equation $A\oslash K=X$

Solving $A\oslash K=X$ directly,

$$
K=\frac{1}{A}-\frac{1}{X}
=\left(A\oslash\frac{1}{X}\right)^{-1}
=\left(A\odot\left(-\frac{1}{X}\right)\right)^{-1}.
$$

| Target $X$ | $K$ from $A\oslash K=X$, written via $\oslash$ | $K$ from $A\oslash K=X$, written via $\odot$ | Simplified $K$ |
| :--- | :--- | :--- | :--- |
| $j$ | $\left(A\oslash(-j)\right)^{-1}$ | $\left(A\odot j\right)^{-1}$ | $j+\dfrac{1}{A}$ |
| $-j$ | $\left(A\oslash j\right)^{-1}$ | $\left(A\odot(-j)\right)^{-1}$ | $\dfrac{1}{A}-j$ |
| $1/j$ | $\left(A\oslash j\right)^{-1}$ | $\left(A\odot(-j)\right)^{-1}$ | $\dfrac{1}{A}-j$ |
| $-1/j$ | $\left(A\oslash(-j)\right)^{-1}$ | $\left(A\odot j\right)^{-1}$ | $j+\dfrac{1}{A}$ |

The expressions with $A\oslash(1/X)$ and $A\odot(-1/X)$ require $X\neq A$; for $A\in\mathbb{R}$ and $X=\pm j$ this condition holds automatically. Throughout, $A\neq 0$ and $X\neq 0$ are also assumed.

### 22.8.3. Pairwise identification and two distinct parameters

Because

$$
\frac{1}{j}=-j,
\qquad
-\frac{1}{j}=j,
$$

the four formal targets contain only two distinct numbers:

$$
\{j,-j,1/j,-1/j\}=\{j,-j\}.
$$

For the direct equation $A\odot K=X$, we label the two branches by sign: $K_+^{\odot}$ is the inverse parameter at target $X=+j$, and $K_-^{\odot}$ is the inverse parameter at target $X=-j$.

Each of the two tables therefore collapses pairwise:

$$
\begin{aligned}
A\odot K_+^{\odot} = j = -1/j
&\Longleftrightarrow
K_+^{\odot} = -j-\frac{1}{A},\\
A\odot K_-^{\odot} = -j = 1/j
&\Longleftrightarrow
K_-^{\odot} = j-\frac{1}{A}.
\end{aligned}
$$

For the inverse equation $A\oslash K=X$ the corresponding values are

$$
\begin{aligned}
A\oslash K_+^{\oslash} = j = -1/j
&\Longleftrightarrow
K_+^{\oslash} = j+\frac{1}{A},\\
A\oslash K_-^{\oslash} = -j = 1/j
&\Longleftrightarrow
K_-^{\oslash} = \frac{1}{A}-j.
\end{aligned}
$$

The two parameters are distinct:

$$
K_-^{\odot} - K_+^{\odot}
=\left(j-\frac{1}{A}\right)-\left(-j-\frac{1}{A}\right)
=2j\neq 0,
$$

and likewise

$$
K_+^{\oslash} - K_-^{\oslash}
=\left(j+\frac{1}{A}\right)-\left(\frac{1}{A}-j\right)
=2j\neq 0.
$$

Thus, for each fixed equation, four formal target labels produce exactly two distinct values of $K$. For $A\odot K=X$: targets $j$ and $-1/j$ give $K_+^{\odot}$, and targets $-j$ and $1/j$ give $K_-^{\odot}$. For $A\oslash K=X$: targets $j$ and $-1/j$ give $K_+^{\oslash}$, and targets $-j$ and $1/j$ give $K_-^{\oslash}$. This is not a violation of injectivity of the map $K\mapsto X$: for each fixed target $X$, equation (22.8.1) determines a single $K$. The multiplicity comes from the algebraic identification $1/j=-j$, not from two preimages of the same target.

### 22.8.4. Additional properties

1. **Derivative at both targets.** For $X=\pm j$,

$$
X^2=-1.
$$

For the direct flow $A\odot K=X$,

$$
X'=-X^2=1,
$$

so both inverse parameters of the direct equation correspond to the same positive derivative $X'=1$.

For the inverse operator $A\oslash K=X$ the flow equation has the opposite sign,

$$
X'=X^2=-1,
$$

so both inverse parameters of the inverse equation correspond to the same negative derivative $X'=-1$.

2. **Conjugate symmetry for real $A$.** If $A\in\mathbb{R}$, then conjugation acts as $j\mapsto -j$ and fixes $1/A$. Hence for the direct equation $A\odot K=X$:

$$
K_+^{\odot} = -j - \frac{1}{A},
\qquad
\overline{K_+^{\odot}} = j - \frac{1}{A} = K_-^{\odot}.
$$

For the inverse equation $A\oslash K=X$:

$$
K_+^{\oslash} = j + \frac{1}{A},
\qquad
\overline{K_+^{\oslash}} = \frac{1}{A} - j = K_-^{\oslash}.
$$

In both cases the two parameters are complex conjugates, not equal. Their differences are

$$
K_-^{\odot} - K_+^{\odot}
= K_+^{\oslash} - K_-^{\oslash}
= 2j \neq 0.
$$

3. **Branch selection.** For the direct equation $A\odot K=X$, the condition $X'=1$ fixes $X^2=-1$ but not the sign of $X$. For the inverse equation $A\oslash K=X$, the condition $X'=-1$ likewise fixes $X^2=-1$. In both cases the target specification chooses either $X=+j$ or $X=-j$, and the inverse map then gives two distinct parameters: $K_+^{\odot},K_-^{\odot}$ for the direct equation and $K_+^{\oslash},K_-^{\oslash}$ for the inverse equation.

4. **Imaginary shift.** For the direct equation $A\odot K=X$ the two parameters differ by

$$
K_-^{\odot} - K_+^{\odot} = 2j,
$$

and for the inverse equation $A\oslash K=X$ by

$$
K_+^{\oslash} - K_-^{\oslash} = 2j.
$$

Moving from the branch $X=+j$ to the branch $X=-j$ is a purely imaginary shift of the chain parameter by $2j$.

## 22.9. Supplement Summary

The algebraic origin of $j$ and the inverse multiplicity can be summarized as follows.

| Item | Result |
| :--- | :--- |
| Flow equation | $X'=-X^2$ |
| Real $X$ | $X'\le 0$ |
| Positive derivative | $X^2<0$, hence $X=\pm j\sqrt{X'}$ |
| Two roots at $X'=1$ | $X=\pm j$ |
| Four formal targets | $\{j,-j,1/j,-1/j\}=\{j,-j\}$ |
| Two inverse parameters for $A\odot K=X$ | $K^{\odot}(j)=-j-\dfrac{1}{A},\quad K^{\odot}(-j)=j-\dfrac{1}{A}$ |
| Two inverse parameters for $A\oslash K=X$ | $K^{\oslash}(j)=j+\dfrac{1}{A},\quad K^{\oslash}(-j)=\dfrac{1}{A}-j$ |
| Difference for $A\odot K=X$ | $K^{\odot}(-j)-K^{\odot}(j)=2j$ |
| Difference for $A\oslash K=X$ | $K^{\oslash}(j)-K^{\oslash}(-j)=2j$ |
| Derivative for $A\odot K=X$ at $X=\pm j$ | $X'=1$ |
| Derivative for $A\oslash K=X$ at $X=\pm j$ | $X'=-1$ |

The differences
$$
K^{\odot}(-j)-K^{\odot}(j)=2j,
\qquad
K^{\oslash}(j)-K^{\oslash}(-j)=2j
$$
show that switching between the two branches is a purely imaginary shift of the chain parameter by $2j$ (with opposite sign convention for $\odot$ and $\oslash$). Thus the appearance of $j$ is forced by the sign of the right-hand side of the flow equation, and for each fixed equation the two branches of $\sqrt{-1}$ produce two distinct inverse parameters, not four.
