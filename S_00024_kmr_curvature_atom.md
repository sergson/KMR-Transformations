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

# 24. Curvature Generalization of the Continuous Phase Atom: The Persistent Unity
**Author**: Sergei Terikhov  
**Date**: 20.10.2026 - 15.12.2026

## Abstract

The continuous phase atom of S_00023 contains the adjustable unit $E$ and the decomposition of unity via $U(\alpha) = 1 - \cos(2\alpha)$. In this work, the curvature parameter $k$ and the generalized Pythagorean identity

$$
\cos_k^2(\alpha) + k\sin_k^2(\alpha) = 1
$$

are introduced. Unity $1$ is not eliminated but deformed: $1 \to 1 - \cos_k(2\alpha)$. This yields the curvature atom

$$
F_k(A,B,E,\alpha) = \frac{A/E}{(1 - \cos_k(2\alpha)) + (A/E)B},
$$

defined for $E \neq 0$ and $E \cdot U_k(\alpha) + AB \neq 0$, where $U_k(\alpha) = 1 - \cos_k(2\alpha)$. At $U_k = 0$ — the degenerate case: $F_k = 1/B$ for $A \neq 0$, $B \neq 0$; at $A = 0$ the expression is undefined. For real parameters, the matrix in $B$ at $A \neq 0$, $E \neq 0$ has a negative determinant and gives two real fixed points. The matrix in $A$ for real parameters gives the parabolic class at $E \cdot U_k = 1$, the hyperbolic class at $E \cdot U_k \neq 1$, $E \cdot U_k > 0$, and an orientation-reversing transformation at $E \cdot U_k < 0$. At $k = 0$, $U_0 = 0$, $F_k = 1/B$ (for $A \neq 0$, $B \neq 0$), the matrix $M_A$ is degenerate ($\Delta_A = 0$), while $M_B$ at $A \neq 0$, $E \neq 0$ is non-degenerate ($\Delta_B < 0$) and has two real fixed points $B = \pm 1$. At $k < 0$, $\alpha \neq 0$, $E > 0$, the matrix in $A$ has $\Delta_A < 0$; at $k < 0$, $\alpha \neq 0$, $E < 0$, we have $\Delta_A > 0$. The elliptic class is reached by complex continuation (S_00022).

---

## 24.1. The Inevitability of Curvature

In S_00023, the continuous phase atom is written via the adjustable unit $E$ and the decomposition $U(\alpha) = 1 - \cos(2\alpha)$:

$$
F(A,B,E,\alpha) = \frac{A/E}{(1 - \cos(2\alpha)) + (A/E)B}.
$$

For real $\alpha$, the quantity $U(\alpha) = 1 - \cos(2\alpha)$ lies in $[0,2]$. For real $E \neq 0$ and $\alpha$, the matrix in $A$ has determinant $E \cdot U(\alpha)$ and discriminant $(1 - E \cdot U(\alpha))^2$. For a real Möbius matrix, ellipticity requires simultaneously $\Delta > 0$ and $\tau^2 - 4\Delta < 0$. Here $\tau_A^2 - 4\Delta_A = (1 - E \cdot U(\alpha))^2 \ge 0$, so the elliptic class is impossible regardless of the sign of $\Delta_A$. To obtain other classes, one must either change the sign of the determinant (via $E < 0$) or deform the trigonometric structure itself. The natural path is deformation of unity.

## 24.2. The Persistent Unity

A naive generalization might replace unity by $2k\sin_k^2(\alpha)$. However, this obscures the structural foundation of the atom. Unity $1$ is preserved explicitly:

$$
F_k(A,B,E,\alpha) = \frac{A/E}{(1 - \cos_k(2\alpha)) + (A/E)B}.
$$

Unity remains in the denominator for three reasons:

1. **Structural place:** it can be recursively unfolded in future generalizations.
2. **Explicit deformation:** the transition from flat geometry to curved geometry is a deformation of an entity, not its destruction.
3. **Recoverability:** at $k = 1$ the S_00023 form is recovered with the same $E$; at $E = 1$ the canonical special case $A/(1 + AB)$ is obtained at $\alpha = \pi/4$.

## 24.3. Curvature Deformation and $k$-Trigonometry

The generalized Pythagorean identity is

$$
\cos_k^2(\alpha) + k\sin_k^2(\alpha) = 1,
$$

where the generalized sine and cosine functions depend on the curvature parameter $k \in \mathbb{R}$:

- $k > 0$ (sphere): $\sin_k(\alpha) = \dfrac{\sin(\sqrt{k}\alpha)}{\sqrt{k}}$, $\cos_k(\alpha) = \cos(\sqrt{k}\alpha)$.
- $k = 0$ (plane): $\sin_k(\alpha) = \alpha$, $\cos_k(\alpha) = 1$.
- $k < 0$ (saddle): $\sin_k(\alpha) = \dfrac{\sinh(\sqrt{-k}\alpha)}{\sqrt{-k}}$, $\cos_k(\alpha) = \cosh(\sqrt{-k}\alpha)$.

The generalized double-angle formula is

$$
\cos_k(2\alpha) = \cos_k^2(\alpha) - k\sin_k^2(\alpha).
$$

The deformed unity is

$$
U_k(\alpha) = 1 - \cos_k(2\alpha) = 2k\sin_k^2(\alpha).
$$

The left-hand side is the canonical form used in the atom because it preserves unity. Ranges:

- $k > 0$: $U_k = 1 - \cos(2\sqrt{k}\alpha) \in [0,2]$.
- $k = 0$: $U_0 = 0$ for all $\alpha$.
- $k < 0$: $U_k = 1 - \cosh(2\sqrt{-k}\alpha) \le 0$.

Zeros of $U_k$:

- $k > 0$: $\alpha = \pi n/\sqrt{k}$, $n \in \mathbb{Z}$.
- $k = 0$: all $\alpha$.
- $k < 0$: only $\alpha = 0$.

## 24.4. The Curvature Atom

$$
F_k(A,B,E,\alpha) = \frac{A/E}{(1 - \cos_k(2\alpha)) + (A/E)B} = \frac{A}{E(1 - \cos_k(2\alpha)) + AB}.
$$

Domain: $E \neq 0$, $E \cdot U_k(\alpha) + AB \neq 0$. At $U_k = 0$ the atom reduces to $1/B$ for $A \neq 0$, $B \neq 0$; at $A = 0$ we have $0/0$, and the expression is undefined. At $E = 0$ the form containing $A/E$ is not admissible.

The denominator consists of two terms:

- **Deformed unity** $1 - \cos_k(2\alpha)$, which encodes the geometry of the computational space.
- **Interaction term** $(A/E)B = AB/E$, which encodes the modulation.

The adjustable unit $E$ belongs to the atom instance $A$, not to the chain depth $B$.

## 24.5. Classification by Curvature

For

$$
F_k(A,B,E,\alpha) = \frac{A/E}{U_k(\alpha) + (A/E)B},
\qquad
U_k(\alpha) = 1 - \cos_k(2\alpha),
$$

consider the Möbius matrices for $E \neq 0$ and $E \cdot U_k + AB \neq 0$.

When varying $B$ ($A$, $E$, $U_k$ fixed):

$$
F_k(B) = \frac{A/E}{U_k + (A/E)B}.
$$

$$
M_B = \begin{pmatrix}
0 & A/E \\
A/E & U_k
\end{pmatrix},
\qquad
\tau_B = U_k,
\qquad
\Delta_B = -(A/E)^2.
$$

For $A \neq 0$, $E \neq 0$, we have $\Delta_B < 0$, so the transformation is orientation-reversing. The discriminant is $\tau_B^2 - 4\Delta_B = U_k^2 + 4(A/E)^2 > 0$, so there are two real fixed points. The trace $U_k$ determines the position of the fixed points but not the class. At $A = 0$ the matrix $M_B$ is degenerate.

When varying $A$ ($B$, $E$, $U_k$ fixed):

$$
F_k(A) = \frac{A/E}{U_k + (A/E)B} = \frac{A}{E U_k + AB}.
$$

$$
M_A = \begin{pmatrix}
1 & 0 \\
B & E \cdot U_k
\end{pmatrix},
\qquad
\tau_A = 1 + E \cdot U_k,
\qquad
\Delta_A = E \cdot U_k.
$$

The discriminant is

$$
\tau_A^2 - 4\Delta_A = (1 - E \cdot U_k)^2.
$$

Classification for real parameters ($E \neq 0$, $E \cdot U_k + AB \neq 0$):

- $U_k = 0$: degenerate case ($\Delta_A = 0$).
- $U_k \neq 0$, $E \cdot U_k = 1$: parabolic class; at $B = 0$ the matrix $M_A$ is the identity, so it is the identity transformation, not a nontrivial parabolic translation.
- $U_k \neq 0$, $E \cdot U_k > 0$, $E \cdot U_k \neq 1$: hyperbolic class.
- $U_k \neq 0$, $E \cdot U_k < 0$: orientation-reversing transformation with two real fixed points.
- $E = 0$: not admissible in the form containing $A/E$.

Role of curvature $k$:

- **$k > 0$ (sphere):** $U_k(\alpha) = 1 - \cos(2\sqrt{k}\alpha) \in [0,2]$. Zeros of $U_k$: $\alpha = \pi n/\sqrt{k}$, $n \in \mathbb{Z}$ — degenerate case. For $U_k > 0$ and $E > 0$: $E \cdot U_k > 0$; parabolic class at $E \cdot U_k = 1$, hyperbolic at $E \cdot U_k \neq 1$. For $U_k > 0$ and $E < 0$: $E \cdot U_k < 0$, orientation-reversing transformation; the parabolic class $E \cdot U_k = 1$ is impossible because $E \cdot U_k < 0$.
- **$k = 0$ (plane):** $U_0(\alpha) = 0$ for all $\alpha$. The atom is degenerate: $F_k = 1/B$ for $A \neq 0$, $B \neq 0$; at $A = 0$ the expression is undefined. The matrix $M_B = \begin{pmatrix} 0 & A/E \\ A/E & 0 \end{pmatrix}$ at $A \neq 0$, $E \neq 0$ is non-degenerate: $\Delta_B = -(A/E)^2 < 0$, two real fixed points $B = \pm 1$. The matrix $M_A = \begin{pmatrix} 1 & 0 \\ B & 0 \end{pmatrix}$ is degenerate: $\Delta_A = 0$.
- **$k < 0$ (saddle):** $U_k(\alpha) = 1 - \cosh(2\sqrt{-k}\alpha) \le 0$; $U_k = 0$ only at $\alpha = 0$ — degenerate case. At $\alpha \neq 0$ and $E > 0$: $E \cdot U_k < 0$, orientation-reversing transformation with two real fixed points. At $\alpha \neq 0$ and $E < 0$: $E \cdot U_k > 0$; parabolic class at $E \cdot U_k = 1$ and hyperbolic at $E \cdot U_k \neq 1$ are possible.

The elliptic class does not arise for real $\alpha$, $k$, $E \neq 0$: for $M_A$ the discriminant is $(1 - E \cdot U_k)^2 \ge 0$, and for $M_B$ it is positive. For a real Möbius matrix, ellipticity requires simultaneously $\Delta > 0$ and $\tau^2 - 4\Delta < 0$; here the second condition fails. The elliptic class is reached by complex continuation (S_00022).

| Curvature $k$ | Geometry | $U_k(\alpha)$ | $M_B$ ($A,E \neq 0$) | $M_A$ ($E \neq 0$) |
| :--- | :--- | :--- | :--- | :--- |
| $k > 0$ | Sphere | $1 - \cos(2\sqrt{k}\alpha) \in [0,2]$; zeros $\alpha = \pi n/\sqrt{k}$ | $\Delta_B < 0$, two real fixed points | at $U_k = 0$ degenerate; at $U_k > 0$, $E \cdot U_k = 1$ parabolic (at $B = 0$ identity transformation); at $U_k > 0$, $E \cdot U_k > 0$, $E \cdot U_k \neq 1$ hyperbolic; at $U_k > 0$, $E \cdot U_k < 0$ orientation-reversing |
| $k = 0$ | Plane | $0$ | $\Delta_B = -(A/E)^2 < 0$, two real fixed points $B = \pm 1$ | degenerate ($\Delta_A = 0$); $F_k = 1/B$ for $A \neq 0$, $B \neq 0$ |
| $k < 0$ | Saddle | $1 - \cosh(2\sqrt{-k}\alpha) \le 0$; zero only at $\alpha = 0$ | $\Delta_B < 0$, two real fixed points | at $\alpha = 0$ degenerate; at $\alpha \neq 0$, $E > 0$: $E \cdot U_k < 0$, orientation-reversing; at $\alpha \neq 0$, $E < 0$: $E \cdot U_k > 0$, parabolic at $E \cdot U_k = 1$, hyperbolic at $E \cdot U_k \neq 1$ |

## 24.6. The Classical Atom as a Topological Waypoint

In the regime $k > 0$, the deformed unity $U_k = 1 - \cos_k(2\alpha)$ passes through the value $1$. This occurs when $\cos(2\sqrt{k}\alpha) = 0$, that is, at

$$
\alpha = \frac{\pi}{4\sqrt{k}} + \frac{\pi n}{2\sqrt{k}}, \qquad n \in \mathbb{Z}.
$$

At this phase,

$$
F_k\left(A,B,E,\alpha\right)=
\frac{A/E}{1 + (A/E)B}=
\frac{A}{E + AB}.
$$

This is the atom with adjustable unit $E$. At $E = 1$ the canonical atom $A/(1 + AB)$ is obtained. If a continuous transition from $U_k < 1$ to $U_k > 1$ crosses the level $U_k = 1$, then by the intermediate value theorem it necessarily passes through this point. For $k \le 0$ there is no such point: at $k = 0$ we have $U_0 = 0$, and at $k < 0$ we have $U_k \le 0$.

## 24.7. Recursive Unfolding (Heuristic Scheme)

Since unity $1$ is preserved, the curvature deformation can be applied recursively. At each level, unity is replaced by $U_k = 1 - \cos_k(2\alpha)$. Schematically,

$$
1 \to U_{k_1}(\alpha_1) \to U_{k_2}(\alpha_2; U_{k_1}) \to \cdots
$$

where $U_{k_2}(\alpha_2; U_{k_1})$ denotes the deformation with curvature $k_2$ applied to the unity $U_{k_1}$. A strict recursive definition requires verification that at each level the generalized Pythagorean identity is preserved when $1$ is replaced by the previous deformed unity; in its current form this is a heuristic scheme for a future generalization, not a verified formula. Each step adds a new curvature layer; unity is not eliminated but serves as the base of the next unfolding. This gives a heuristic mechanism for modeling systems with multiple curvature scales.

## 24.8. Conclusion

Rigid unity is not a constant to be eliminated but a structural anchor to be deformed. The curvature atom

$$
F_k(A,B,E,\alpha)=
\frac{A/E}{(1 - \cos_k(2\alpha)) + (A/E)B}=
\frac{A}{E(1 - \cos_k(2\alpha)) + AB}
$$

is defined for $E \neq 0$, $E \cdot U_k + AB \neq 0$. The parameter $k$ controls the geometry via $U_k = 1 - \cos_k(2\alpha)$; the adjustable unit $E$ belongs to the atom instance $A$; the phase $\alpha$ sets the position within a given curvature. For real parameters, the matrix in $B$ at $A \neq 0$, $E \neq 0$ has $\Delta_B < 0$ and gives two real fixed points. The matrix in $A$ gives the parabolic class at $E \cdot U_k = 1$, the hyperbolic class at $E \cdot U_k \neq 1$, $E \cdot U_k > 0$, and an orientation-reversing transformation at $E \cdot U_k < 0$. At $U_k = 0$ — the degenerate case. At $k = 0$, $U_0 = 0$, $F_k = 1/B$ for $A \neq 0$, $B \neq 0$; $M_A$ is degenerate ($\Delta_A = 0$), while $M_B$ at $A \neq 0$, $E \neq 0$ is non-degenerate ($\Delta_B < 0$) and has two real fixed points $B = \pm 1$. At $k < 0$, $\alpha \neq 0$, $E > 0$, we have $\Delta_A = E \cdot U_k < 0$; at $k < 0$, $\alpha \neq 0$, $E < 0$, we have $\Delta_A > 0$. The elliptic class is reached by complex continuation.

---

## 24.9. Appendix: Summary of Key Formulas

| Object | Formula |
| :--- | :--- |
| Generalized Pythagorean identity | $\cos_k^2(\alpha) + k\sin_k^2(\alpha) = 1$ |
| Generalized double angle | $\cos_k(2\alpha) = \cos_k^2(\alpha) - k\sin_k^2(\alpha)$ |
| Deformed unity | $U_k(\alpha) = 1 - \cos_k(2\alpha) = 2k\sin_k^2(\alpha)$ |
| Ranges of $U_k$ | $k > 0$: $[0,2]$, zeros $\alpha = \pi n/\sqrt{k}$; $k = 0$: $0$; $k < 0$: $(-\infty, 0]$, zero only at $\alpha = 0$ |
| Curvature atom | $F_k(A,B,E,\alpha) = \dfrac{A/E}{U_k(\alpha) + (A/E)B} = \dfrac{A}{E U_k(\alpha) + AB}$, $E \neq 0$, $E U_k + AB \neq 0$ |
| Degenerate case $U_k = 0$ | $F_k = 1/B$ for $A \neq 0$, $B \neq 0$; at $A = 0$ undefined |
| Matrix in $B$ | $M_B = \begin{pmatrix} 0 & A/E \\ A/E & U_k \end{pmatrix}$, $\tau_B = U_k$, $\Delta_B = -(A/E)^2$; at $A,E \neq 0$: $\Delta_B < 0$, two real fixed points |
| Matrix in $A$ | $M_A = \begin{pmatrix} 1 & 0 \\ B & E \cdot U_k \end{pmatrix}$, $\tau_A = 1 + E \cdot U_k$, $\Delta_A = E \cdot U_k$ |
| Discriminant of $M_A$ | $(1 - E \cdot U_k)^2$ |
| Classification of $M_A$ (real parameters) | $U_k = 0$: degenerate; $U_k \neq 0$, $E \cdot U_k = 1$: parabolic (at $B = 0$ identity transformation); $U_k \neq 0$, $E \cdot U_k > 0$, $\neq 1$: hyperbolic; $U_k \neq 0$, $E \cdot U_k < 0$: orientation-reversing; $E = 0$: not admissible |
| Ellipticity condition | For a real Möbius matrix, $\Delta > 0$ and $\tau^2 - 4\Delta < 0$ are required; here for $M_A$ the discriminant is $(1 - E U_k)^2 \ge 0$, and for $M_B$ it is positive, so the elliptic class does not arise for real parameters |
| Classical waypoint | $k > 0$, $\alpha = \dfrac{\pi}{4\sqrt{k}} + \dfrac{\pi n}{2\sqrt{k}}$: $U_k = 1$, $F_k = \dfrac{A}{E + AB}$; at $E = 1$: $\dfrac{A}{1 + AB}$ |
| $k = 0$ | $U_0 = 0$, $F_k = 1/B$ (for $A \neq 0$, $B \neq 0$); $M_A$ degenerate ($\Delta_A = 0$); $M_B$ at $A, E \neq 0$ non-degenerate ($\Delta_B < 0$), fixed points $B = \pm 1$ |
| $k < 0$ | $U_k \le 0$; at $\alpha \neq 0$, $E > 0$: $\Delta_A < 0$, orientation-reversing; at $\alpha \neq 0$, $E < 0$: $\Delta_A > 0$, parabolic at $E U_k = 1$, hyperbolic at $E U_k \neq 1$; at $\alpha = 0$: degenerate |
| Recursive unfolding | $1 \to U_{k_1}(\alpha_1) \to U_{k_2}(\alpha_2; U_{k_1}) \to \cdots$ — heuristic scheme; strict verification of identity preservation has not been carried out |
