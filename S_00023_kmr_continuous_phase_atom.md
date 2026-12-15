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
# 23. Deconstruction of Unity and Gauge-Balanced Dualities of KMR Operators (The Continuous Phase Atom)
**Author**: Sergei Terikhov  
**Date**: 20.10.2026-15.12.2026

## Abstract

In the canonical KMR model (S_00020–S_00022), the choice between the direct ($\odot$) and inverse ($\oslash$) operators is discrete and determined by a fixed value of $\pm 1$ in the denominator. In this work, the unity element is reinterpreted as an adjustable unit $E$. The identity used is

$$
A/(E \pm AB) = (A/E)/(1 \pm (A/E)B).
$$

The parameter $E$ occupies the position of unity in the denominator and belongs to the atom instance $A$, not to the chain depth $B$. The scaling property

$$
\lambda \cdot (A \odot K) = (\lambda A) \odot (K/\lambda)
$$

expresses a different algebraic symmetry and does not replace the adjustable unit. Decomposition of unity replaces $E$ by

$$
U(\alpha) = 1 - \cos(2\alpha).
$$

This yields the continuous phase atom

$$
F(A,B,\alpha) = \frac{A}{U(\alpha) + AB},
$$

where the sign of $B$ determines direct or inverse behavior. When an independent adjustable unit $E$ and the decomposition via $U(\alpha)$ are retained, the combined form is

$$
F(A,B,E,\alpha) = \frac{A/E}{U(\alpha) + (A/E)B}.
$$

The role of the discrete operator $\pm$ is split between $U(\alpha)$ and $B$. The canonical atom in continuous form is obtained at $U = 1$, that is, at $\alpha = \pi/4$, not at an arbitrary $\alpha$. For real parameters, the matrix in $B$ has a negative determinant and gives two real fixed points; the matrix in $A$ gives the parabolic class at $EU = 1$ and the hyperbolic class at $EU \neq 1$, $U > 0$, $E > 0$. The elliptic class requires complex continuation (S_00022).

---

## 23.1. Replacing Unity by the Adjustable Unit $E$

The basic KMR atom is defined by

$$
A \odot B = \frac{A}{1 + AB}, \qquad A \oslash B = \frac{A}{1 - AB}.
$$

Let

$$
A \odot_{\pm} K = \frac{A}{1 \pm AK}.
$$

Replace unity $1$ by the adjustable unit $E$:

$$
F(A,B,E) = \frac{A}{E \pm AB}.
$$

Then

$$
\frac{A}{E \pm AB}=
\frac{A/E}{1 \pm (A/E)B}=
(A/E) \odot_{\pm} B.
$$

The parameter $E$ is the adjustable unit occupying the position of unity in the denominator. At $E = 1$, the canonical atom is recovered. The scaling property

$$
\lambda \cdot (A \odot K) = (\lambda A) \odot (K/\lambda)
$$

concerns the redistribution of arguments under rewriting and is not identified with $E$.

---

## 23.2. Decomposition of Unity

Decomposition of unity sets

$$
E = U(\alpha)
= \sin^2(\alpha) + \cos^2(\alpha + \pi/2)
= 1 - \cos(2\alpha).
$$

Substitution gives

$$
F(A,B,\alpha) = \frac{A}{U(\alpha) \pm AB}.
$$

The sign $\pm$ is absorbed by the sign of $B$ when the denominator is written with a plus sign:

$$
F(A,B,\alpha) = \frac{A}{U(\alpha) + AB}.
$$

For $B > 0$, direct behavior is obtained; for $B < 0$, inverse behavior is obtained. The discrete operator switch is not required.

If $E$ is regarded as an independent function $E(t)$ or $E(\alpha,\beta)$, changing $E$ is equivalent to controlling the adjustable unit through other arguments of the atom in the form

$$
F(A,B,E) = \frac{A/E}{1 \pm (A/E)B}.
$$

---

## 23.3. The Continuous Phase Atom

For $E = U(\alpha) = 1 - \cos(2\alpha)$ and a positive sign in the denominator,

$$
F(A,B,\alpha)=
\frac{A}{(1 - \cos 2\alpha) + AB}=
\frac{A/U(\alpha)}{1 + (A/U(\alpha))B}.
$$

When an independent adjustable unit $E$ and the decomposition via $U(\alpha)$ are retained,

$$
F(A,B,E,\alpha)=
\frac{A/E}{(1 - \cos 2\alpha) + (A/E)B}.
$$

Equivalently,

$$
F(A,B,E,\alpha)=
\frac{A}{E(1 - \cos 2\alpha) + AB}.
$$

The role of the discrete operator $\pm$ is split between $U(\alpha)$ and $B$: $U(\alpha)$ determines the geometric part of the denominator, and $B$ determines the sign of the interaction.

**Interpretation of $A$, $B$, and $E$.** In the atom $F(A,B,E,\alpha)$, the parameter $A$ is the initial state of the atom, and $B$ is the chain depth, that is, the number of compositions of the initial state $A$. The notation $(A/E)B$ in the denominator emphasizes that the adjustable unit $E$ belongs to the atom instance (to $A$), not to the number of its compositions (to $B$). Therefore $E$ determines the curvature of the atom itself depending on the characteristics of the space, whereas $B$ implements iterations, for example in time $t$.

**Canonical atom.** In continuous form, the canonical atom

$$
\frac{A}{1 + AB}
$$

is obtained at $U = 1$, that is, at $\alpha = \pi/4$. For arbitrary $\alpha$, the result is a generalized atom with deformed unity $U(\alpha)$.

**Critical values:**

1. At $\alpha = \pi/2$:

$$
U = 1 - \cos\pi = 2.
$$

$$
F(A,B,E,\pi/2)=
\frac{A/E}{2 + (A/E)B}=
\frac{A}{2E + AB}.
$$

At $E = 1$:

$$
F = \frac{A}{2 + AB}.
$$

2. At $\alpha = 0$:

$$
U = 1 - \cos 0 = 0.
$$

$$
F(A,B,E,0)=
\frac{A/E}{(A/E)B}=
\frac{1}{B}.
$$

The expression passes to the pure division mode.

---

## 23.4. Möbius Matrices and Classification

For

$$
F(A,B,E,\alpha)=
\frac{A/E}{U(\alpha) + (A/E)B},
\qquad
U(\alpha) = 1 - \cos(2\alpha),
$$

consider variation in $B$ with $A$, $E$, and $U$ fixed:

$$
F(B) = \frac{A/E}{U + (A/E)B}.
$$

The matrix is

$$
M_B =
\begin{pmatrix}
0 & A/E \\
A/E & U
\end{pmatrix}.
$$

The trace is

$$
\tau_B = U.
$$

The determinant is

$$
\Delta_B = -(A/E)^2.
$$

For $A \neq 0$ and $E \neq 0$, $\Delta_B < 0$, so the transformation is orientation-reversing. The discriminant is

$$
\tau_B^2 - 4\Delta_B=
U^2 + 4(A/E)^2 > 0.
$$

Therefore there are two real fixed points. By the discriminant convention this is the hyperbolic case; in the standard $PSL(2,\mathbb{R})$ classification, the hyperbolic class usually requires $\Delta > 0$ and $\tau^2 > 4\Delta$. Thus the correct statement is: two real fixed points, $\Delta < 0$, orientation-reversing transformation. At $A = 0$, the matrix $M_B$ is degenerate, and the statement “for all $U$” does not apply.

Now consider variation in $A$ with $B$, $E$, and $U$ fixed:

$$
F(A)=
\frac{A/E}{U + (A/E)B}=
\frac{A}{EU + AB}.
$$

The matrix is

$$
M_A =
\begin{pmatrix}
1 & 0 \\
B & EU
\end{pmatrix}.
$$

The trace is

$$
\tau_A = 1 + EU.
$$

The determinant is

$$
\Delta_A = EU.
$$

The discriminant is

$$
\tau_A^2 - 4\Delta_A = (1 - EU)^2.
$$

Classification for real parameters:

- $U > 0$, $E > 0$: at $EU = 1$, the parabolic class; at $EU \neq 1$, the hyperbolic class.
- $U > 0$, $E < 0$: $\Delta_A = EU < 0$, an orientation-reversing transformation with two real fixed points; this is not the standard hyperbolic class of $PSL(2,\mathbb{R})$.
- $U = 0$: $\Delta_A = 0$, the transformation is degenerate.
- $E = 0$ is not admissible in the form containing $A/E$.

The elliptic class does not arise for real $\alpha$ and $E$: for $M_A$ the discriminant is $(1 - EU)^2 \ge 0$, and for $M_B$ it is positive. The elliptic class is reached by complex continuation (S_00022).

For a Möbius matrix

$$
M = \begin{pmatrix} a & b \\ 
c & d 
\end{pmatrix},
$$

the trace is $\tau = a + d$. Together with the determinant $\Delta = ad - bc$, it determines the conjugacy class; for real matrices, the type is determined by the sign of $\Delta$ and the sign of the discriminant $\tau^2 - 4\Delta$.

Example at $E = 1$:

- $U = 1$ ($\alpha = \pi/4$):

$$
M_A = \begin{pmatrix} 1 & 0 \\
B & 1 
\end{pmatrix},
\qquad
\tau = 2,\quad
\Delta = 1,\quad
\tau^2 - 4\Delta = 0.
$$

This is the parabolic class; it is the canonical atom.

- $U = 2$ ($\alpha = \pi/2$):

$$
M_A = \begin{pmatrix} 1 & 0 \\
B & 2 
\end{pmatrix},
\qquad
\tau = 3,\quad
\Delta = 2,\quad
\tau^2 - 4\Delta = 1.
$$

This is the hyperbolic class.

- $U = 0$ ($\alpha = 0$):

$$
M_A = \begin{pmatrix} 1 & 0 \\
B & 0 
\end{pmatrix},
\qquad
\Delta = 0.
$$

This is the degenerate case.

---

## 23.5. Conclusion

Unity of the canonical KMR atom has been replaced by the adjustable unit $E$:

$$
\frac{A}{E \pm AB}=
\frac{A/E}{1 \pm (A/E)B}.
$$

The parameter $E$ occupies the position of unity in the denominator and belongs to the atom instance $A$, not to the chain depth $B$. The scaling property

$$
\lambda \cdot (A \odot K) = (\lambda A) \odot (K/\lambda)
$$

expresses a separate algebraic symmetry.

Decomposition of unity replaces $E$ by

$$
U(\alpha) = 1 - \cos(2\alpha).
$$

The continuous phase atom is

$$
F(A,B,\alpha) = \frac{A}{U(\alpha) + AB}.
$$

When an independent $E$ and the decomposition are retained,

$$
F(A,B,E,\alpha)=
\frac{A/E}{U(\alpha) + (A/E)B}.
$$

The role of the discrete operator $\pm$ is split between $U(\alpha)$ and $B$. The canonical atom in continuous form is obtained at $U = 1$, that is, at $\alpha = \pi/4$. For real parameters, the matrix in $B$ gives two real fixed points and an orientation-reversing transformation for $A \neq 0$, $E \neq 0$; the matrix in $A$ gives the parabolic class at $EU = 1$ and the hyperbolic class at $EU \neq 1$, $U > 0$, $E > 0$. For $E < 0$, $U > 0$, the transformation is orientation-reversing; at $U = 0$, it is degenerate. The elliptic class is reached by complex continuation.

---

## 23.6. Summary

| Object | Formula |
| :--- | :--- |
| Atom with adjustable unit | $F(A,B,E) = \dfrac{A}{E \pm AB}$ |
| Identity | $F(A,B,E) = \dfrac{A/E}{1 \pm (A/E)B}$ |
| Decomposition of unity | $U(\alpha) = 1 - \cos(2\alpha)$ |
| Continuous phase atom | $F(A,B,\alpha) = \dfrac{A}{(1 - \cos 2\alpha) + AB}$ |
| Combined form | $F(A,B,E,\alpha) = \dfrac{A/E}{(1 - \cos 2\alpha) + (A/E)B} = \dfrac{A}{E(1 - \cos 2\alpha) + AB}$ |
| Sign of $B$ | $B > 0$: direct behavior; $B < 0$: inverse behavior |
| Canonical atom in continuous form | $U = 1$, $\alpha = \pi/4$, $F = \dfrac{A}{1 + AB}$ at $E = 1$ |
| Critical point $\alpha = 0$ | $F = \dfrac{1}{B}$ |
| Matrix in $B$ | $M_B = \begin{pmatrix} 0 & A/E \\ A/E & U \end{pmatrix}$, $\tau_B = U$, $\Delta_B = -(A/E)^2$ |
| Matrix in $A$ | $M_A = \begin{pmatrix} 1 & 0 \\ B & EU \end{pmatrix}$, $\tau_A = 1 + EU$, $\Delta_A = EU$ |
| Classification for real parameters | $M_B$, $A \neq 0$, $E \neq 0$: $\Delta_B < 0$, two real fixed points, orientation-reversing; $A = 0$: degenerate. $M_A$: $U > 0$, $E > 0$: parabolic at $EU = 1$, hyperbolic at $EU \neq 1$; $U > 0$, $E < 0$: orientation-reversing with two real fixed points; $U = 0$: degenerate; $E = 0$ not admissible in the form with $A/E$ |
