<!-- 
License: CC BY-SA 4.0 (see LICENSE-CC.md)
-->

# KMR Transformations: Properties and Formulas Reference
**Author**: Sergei Terikhov  
**Date**: 2025-2026  

## Introduction
This document provides a comprehensive reference of all properties and formulas derived for KMR (K-modulated Möbius Reduction) operators. It serves as a centralized knowledge base for the algebraic structure of KMR transformations, facilitating both theoretical research and practical implementation.

## Notation
- $A, B, C, K, X, Y, Z$: Real numbers unless otherwise specified
- $⊙$: Direct KMR operator
- $⊘$: Inverse KMR operator
- $f^K$: K-fold composition of function $f$
- $u, v$: Inverse (Abel) coordinates, e.g., $u = 1/A$
- $\mathbb{R}$: Real numbers
- $\mathbb{Z}$: Integers
- $\mathbb{C}$: Complex numbers
- $j$ — imaginary unit, $j^2=-1$; $1/j=-j$
- $\bar{z}$ — complex conjugate of $z$; $\bar{j}=-j$, and for $A\in\mathbb{R}$ one has $\overline{1/A}=1/A$
---

## Complete Reference Table

### 1. Basic Definitions and Duality
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $A ⊙ K ≔ \frac{A}{1 + K \cdot A}$ | Direct KMR operator definition | 3.1 |
| $A ⊘ K ≔ \frac{A}{1 - K \cdot A}$ | Inverse KMR operator definition | 3.2 |
| $A ⊙ 1 = \frac{A}{1 + A}$ | Single application of direct operator | 2.1 |
| $A ⊘ 1 = \frac{A}{1 - A}$ | Single application of inverse operator | 2.2 |

### 2. Сonvert equivalent algebraic expressions
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $A ⊙ K = A ⊘ (-K)$ | Duality between operators | 9.2 |
| $A ⊘ K = A ⊙ (-K)$ | Duality (symmetric form) | 9.2 |
| $-(A\odot K)=(-A)\oslash K$ | Sign-pull identity for the direct atom | 29.6a.5 |
| $-(A\oslash K)=(-A)\odot K$ | Sign-pull identity for the inverse atom | 29.6a.5 |
| $-(A\odot K)=(-A)\odot(-K)$ | Scaling form of the sign-pull identity for the direct atom | 29.6a.5 |
| $-(A\oslash K)=(-A)\oslash(-K)$ | Scaling form of the sign-pull identity for the inverse atom | 29.6a.5 |

### 3. Fundamental Algebraic Properties
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $A ⊙ 0 = A$ | Identity element for direct operator | 5.1 |
| $A ⊘ 0 = A$ | Identity element for inverse operator | 5.2 |
| $(A ⊘ K) ⊙ K = A$ | Inversion identity | 5.2 |
| $(A ⊙ K) ⊘ K = A$ | Inversion identity (dual form) | 10.2.2 |
| $\lambda \cdot (A ⊙ K) = (\lambda A) ⊙ (K/\lambda)$ | Scaling property for direct operator | 10.2.2 |
| $\lambda \cdot (A ⊘ K) = (\lambda A) ⊘ (K/\lambda)$ | Scaling property for inverse operator | 10.2.2 |
| $A ⊙ K \in \mathbb{R}$ for $A,K\in\mathbb{R}$ and $1+KA\neq 0$ | Closure property | 5.1 |
| $(A ⊙ K) ⊙ C \neq A ⊙ (K ⊙ C)$ | Non-associativity | 5.1 |
| $A ⊙ K \neq K ⊙ A$ | Non-commutativity | 5.1 |
| $A ⊙ X = X \implies X = 0$ | Fixed point property | 5.3 |

### 4. Composition Laws and Iterations
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $(A ⊙ K) ⊙ C = A ⊙ (K + C)$ | Group property for direct operator | 9.2, 20.3 |
| $(A ⊘ K) ⊘ C = A ⊘ (K + C)$ | Group property for inverse operator | 9.5 |
| $A ⊙ K ⊙ C = \frac{A}{1 + A(K + C)}$ | Sequential application formula | 5.3 |
| $A ⊙ (K ⊘ C) = \dfrac{A(1 - C K)}{1 + K(A - C)}$ | Mixed operation formula | 5.3 |
| $A ⊙ \underbrace{K ⊙ \dots ⊙ K}_{n} = A ⊙ (Kn)$ | Iterated direct operator | 5.3 |
| $A ⊘ \underbrace{K ⊘ \dots ⊘ K}_{n} = A ⊘ (Kn)$ | Iterated inverse operator | 5.3 |
| $(A ⊙ (K⋅C)) ⊘ (K⋅D) = A ⊙ (K⋅(C-D))$ | Composition with scaled parameters (difference) | 14.5 |
| $(A ⊙ (K⋅C)) ⊙ (K⋅D) = A ⊙ (K⋅(C+D))$ | Composition with scaled parameters (sum) | 14.5 |
| $(A ⊙ K) ⊘ C \neq A ⊙ (K ⊘ C)$ | Non-commutativity of mixed chains | 20.4 |
| $\left( \left( (A ⊙ K) ⊙ (A ⊙ C) \right) ⊘ A^{-1} \right)^{-1} = \frac{K + A + KAC}{1 + AC}$ | Composition identity for direct operators | 14.8.4.1 |
| $\left( \left( (A ⊙ K) ⊘ (A ⊙ C) \right) ⊘ A^{-1} \right)^{-1} = K - (A ⊙ C)$ | Composition identity for mixed operators | 14.8.4.2 |
| $\left( \left( (A ⊘ K) ⊙ (A ⊘ C) \right) ⊘ A^{-1} \right)^{-1} = (A ⊘ C) - K$ | Composition identity for inverse operators | 14.8.4.3 |

### 5. Differential and Integral Properties
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $\frac{\partial}{\partial K}(A ⊙ K) = -(A ⊙ K)^2$ | Flow equation for direct operator | 9.3, 13.2 |
| $\frac{\partial}{\partial K}(A ⊘ K) = (A ⊘ K)^2$ | Flow equation for inverse operator | 9.3, 13.2 |
| $A ⊙ (-A^{-1} + \varepsilon) = \frac{1}{\varepsilon}$ | Laurent expansion at direct singularity | 9.4 |
| $A ⊘ (A^{-1} + \varepsilon) = -\frac{1}{\varepsilon}$ | Laurent expansion at inverse singularity | 9.4 |
| $y'' = 2y^3$ | Differential equation solved by $y = A ⊘ K$ | 13.6.2 |

### 6. Parameter Extraction (Tunneling)
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $K = \frac{1}{X} - \frac{1}{A}$ from $A ⊙ K = X$ | Parameter extraction for direct operator | 10.2.2 |
| $K = \frac{1}{A} - \frac{1}{X}$ from $A ⊘ K = X$ | Parameter extraction for inverse operator | 10.2.2 |
| $K = (X ⊘ A^{-1})^{-1}$ from $A ⊙ K = X$ | KMR form of direct parameter extraction | 10.2.2 |
| $K = -(X ⊘ A^{-1})^{-1}$ from $A ⊘ K = X$ | KMR form of inverse parameter extraction | 10.2.2 |
| $\mathcal{E}_{A}(X) = \left( X ⊘ A^{-1} \right)^{-1} = \frac{1}{X} - \frac{1}{A}$ | Parameter extraction operator (General) | 17.1, 18.1 |
| $\mathcal{E}_{1}(X) = \frac{1}{X} - 1$ | Extraction operator with anchor $A=1$ | 17.1, 18.1 |
| $Y ⊙ X ⊘ Y^{-1} = X^{-1}$ | General tunneling property | 11.1 |
| $X^{-1} = 1 ⊙ X ⊘ 1^{-1}$ | Special case of tunneling with Y=1 | 11.2.4 |
| $(A_1 ⊙ \dots ⊙ A_n) ⊙ X ⊘ (A_1 ⊙ \dots ⊙ A_n)^{-1} = X^{-1}$ | Chain tunneling property | 11.1 |
| $A_1 = X ⊘ A_n ⊘ \dots ⊘ A_2$ | Extract first element from chain | 11.3.2 |
| $A_k = \frac{1}{X ⊘ A_n ⊘ \dots ⊘ A_{k+1}} - \frac{1}{A_1 ⊙ \dots ⊙ A_{k-1}}$ | Extract intermediate element ($1 < k < n$) | 11.3.4 |
| $A_n = X^{-1} - Z^{-1}, Z = A_1 ⊙ ... ⊙ A_{n-1}$ | Extracting the Last Element | 11.3.1 |

### 7. Extraction via Imaginary Atom (S_00028)
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $z\in\{j,-j\},\quad z^2=-1,\quad 1/z=-z$ | Imaginary atom (unit-modulus tunneling probe) | 28.1 |
| $Y\odot\left(-(Y\odot z)^{-1}\right)=z$ | Imaginary-atom identity (direct) | 28.1 (28.1) |
| $Y\oslash\left((Y\oslash z)^{-1}\right)=-z$ | Imaginary-atom identity (inverse) | 28.1 (28.2) |
| $F\odot\left(-\bigl((A\odot X)\odot z\bigr)^{-1}\right)=C+z$ | Direct extraction equation; $C$ is the gauge defect | 28.4.1 (28.3) |
| $X=\dfrac1F-\dfrac1{C+z}-\dfrac1A-z$ | Direct extraction solution | 28.4.1 (28.4) |
| $X=b-\dfrac1{C+z}-z$ (for $F=A\odot b$) | Direct extraction, simplified | 28.4.1 (28.5) |
| $F\oslash\left(\bigl((A\oslash X)\oslash z\bigr)^{-1}\right)=C-z$ | Inverse extraction equation | 28.4.2 (28.6) |
| $X=\dfrac1A-\dfrac1F+\dfrac1{C-z}-z$ | Inverse extraction solution | 28.4.2 (28.7) |
| $X=b+\dfrac1{C-z}-z$ (for $F=A\oslash b$) | Inverse extraction, simplified | 28.4.2 (28.8) |
| $C=0\Rightarrow X=b$ | Zero-defect exact recovery | 28.4 |
| $\dfrac{1}{C+z}=(-z)\odot C,\quad \dfrac{1}{C-z}=z\odot C$ | Reciprocal terms as direct atoms | 28.6 |
| $z+\dfrac{1}{C+z}=C\odot(-z),\quad \dfrac{1}{C-z}-z=C\odot z$ | Collapsed sums of reciprocal terms | 28.6 |
| $X=-\left(\left(\left(G\oslash \mathcal E_A(F)\right)\odot\left(C\odot(-z)\right)\right)\oslash G^{-1}\right)^{-1}$ | Direct extraction in KMR form | 28.6 (28.9) |
| $X=-\left(\left(\left(G\oslash (C\odot z)\right)\odot \mathcal E_A(F)\right)\oslash G^{-1}\right)^{-1}$ | Inverse extraction in KMR form | 28.6 (28.11) |
| $C_z^+(E)=\dfrac{A}{E-1-zA}-z,\quad \widehat E_+(z)=1+zA+\dfrac{A}{C+z}$ | Gauge defect and estimate of $E$ (direct-like atom) | 28.7.1 (28.13)–(28.14) |
| $C_z^-(E)=\dfrac{A}{E-1+zA}+z,\quad \widehat E_-(z)=1-zA+\dfrac{A}{C-z}$ | Gauge defect and estimate of $E$ (inverse-like atom) | 28.7.2 (28.15)–(28.16) |
| $C=0\Leftrightarrow E=1$ | Canonical limit: zero defect at $E=1$ | 28.7 |
| Domains: $E\neq0$, $E\pm Ab\neq0$; $F\neq0$; $C\pm z\neq0$; $E-1\mp zA\neq0$ | Admissibility conditions | 28.1, 28.4, 28.7 |

### 8. Arithmetic via KMR
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $K + C = \left(((A ⊙ K) ⊙ C) ⊘ A^{-1}\right)^{-1}$ | Addition through KMR operators | 10.3.1 |
| $K - C = -\left(((A ⊘ K) ⊙ C) ⊘ A^{-1}\right)^{-1}$ | Subtraction through KMR operators | 10.4.1 |
| $K - C = \left(((-A ⊘ K) ⊙ C) ⊘ A^{-1}\right)^{-1}$ | Alternative subtraction form | 10.4.1 |
| $t - c = (A ⊙ t)^{-1} - (A ⊙ c)^{-1}$ | Subtraction via affine deformation | 19.4.1 |
| $t = (A ⊙ t)^{-1} - (A ⊙ 0)^{-1}$ | Subtraction of zero (zero as $1/A$) | 19.2.1 |
| $t = (A ⊘ 0)^{-1} - (A ⊘ t)^{-1}$ | Subtraction of zero (inverse dual form) | 19.2.3 |
| $\frac{A}{t-c} = \Big( (A^2 \odot t/A)^{-1} - (A^2 \odot c/A)^{-1} \Big)^{-1}$ | Fractional-Linear Generalization | 19.4.3 |
| $K \cdot C = \left( \left( A ⊙ (K \cdot C) \right) ⊘ A^{-1} \right)^{-1}$ | Multiplication (tunneling form) | 14.3 |
| $K \cdot C = \left( \left( A ⊙ \underbrace{K ⊙ K ⊙ \cdots ⊙ K}_{C \text{ times}} \right) ⊘ A^{-1} \right)^{-1}$ | Multiplication (iterative form for integer C) | 14.3 |
| $\frac{1}{C} = A ⊙ C ⊘ A^{-1}$ | Reciprocal operation | 14.4 |
| $\frac{K}{C} = K \cdot \frac{1}{C}$ | Division as multiplication by reciprocal | 14.4 |
| $\frac{K}{C} = -\left( \left( (A ⊘ K) ⊙ \frac{1}{C} \right) ⊘ A^{-1} \right)^{-1}$ | Division (tunneling form) | 14.4 |
| $\frac{K}{C} = \left( \left( A ⊙ \underbrace{\frac{1}{C} ⊙ \cdots ⊙ \frac{1}{C}}_{K \text{ times}} \right) ⊘ A^{-1} \right)^{-1}$ | Division (iterative form for integer K) | 14.4 |
| $\frac{K}{C} = \left( \left( (A ⊘ K) ⊙ C^{-1} \right) ⊘ A^{-1} \right)^{-1}$ | Division (alternative direct form) | 14.4 |

### 9. Power Functions and Exponential Chains
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $K^2 = \Bigl( \bigl( A \odot \underbrace{K \odot \cdots \odot K}_{K \text{ times}} \bigr) \oslash A^{-1} \Bigr)^{-1}$ | Integer square chain | 17.2, 18.1 |
| $K^2 = \Bigl( \bigl( 1 \odot \underbrace{\tfrac{K}{M} \odot \cdots \odot \tfrac{K}{M}}_{KM \text{ times}} \bigr) \oslash 1^{-1} \Bigr)^{-1}$ | Square chain for real $K$ (step $K/M$) | 18.1 |
| $K^n = \Bigl( \bigl( A \odot \underbrace{K \odot \cdots \odot K}_{K^{n-1} \text{ times}} \bigr) \oslash A^{-1} \Bigr)^{-1}$ | Higher power chain | 17.3 |
| $K^r = \mathcal{E}_{A}\bigl( A \odot (K^r) \bigr)$ | Real extension | 17.4 |
| $A \odot K^{r} = \bigl( A \odot K^{n} \bigr) \odot \Delta_{\text{flow}}$ | Spectral isomorphic relation ($\Delta_{\text{flow}} = K^{r} - K^{n}$) | 17.4 |
| $K^2 = \Bigl( \bigl( (A \odot \underbrace{K \odot \cdots \odot K}_{D \text{ times}}) \odot (K \cdot F) \bigr) \oslash A^{-1} \Bigr)^{-1}$ | Real square decomposition ($K = D + F$) | 14.8.5.1 |

### 10. Decomposition and Iteration Properties
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $A ⊙ (K \cdot (D + F)) = \left( A ⊙ (K \cdot D) \right) ⊙ (K \cdot F)$ | Decomposition theorem | 14.3 |
| $A ⊙ (K \cdot C) = A ⊙ K ⊙ (K \cdot (C-1))$ | Recursive form | 14.3 |
| $A ⊙ (K \cdot C) = \underbrace{((A ⊙ K) ⊙ K) \dots ⊙ K}_{C \text{ times}}$ | Iteration decomposition | 14.5 |

### 11. Iterators and Flows (Chain Paradigm)
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $\alpha(f(x)) = \alpha(x) + 1$ | Abel functional equation | 20.1 |
| $\alpha(x) = \frac{1}{x}, \quad \alpha^{-1}(u) = \frac{1}{u}$ | Abel function (linearization coordinate) | 20.2 |
| $f^t(x) = x \odot t = \frac{x}{1 + tx}$ | Continuous 1D KMR flow (homogeneous chain) | 20.3 |
| $x_{n+1} = x \odot x_n = \frac{x}{1 + x x_n}$ | Self-referential iteration (fixed parameter) | 20.6 |
| $x_\infty = \frac{\sqrt{1 + 4x^2} - 1}{2x}$ | Attractor of self-referential chain | 20.6 |
| $T(x)=1\oslash(x\odot1)=x+1$ | Two-tick slot-alternating increment cycle; canonical increment identity; domain $x\neq -1$; no external inversion | 29.3.2 |
| $T^{\circ n}(x)=x+n$ | $n$-fold full-cycle increment; domain excludes $x\in\{-1,-2,\dots,-n\}$ | 29.4.1 |
| $T^{\circ n}(x)=\underbrace{1\oslash\bigl(\cdots(1\oslash(x\odot1))\odot1\cdots\bigr)}_{n\ \text{cycles}}=x+n$ | Expanded notation of the $n$-fold increment cycle | 29.4.1 |
| $a_{2m}=x+m,\quad a_{2m+1}=\dfrac{x+m}{x+m+1}$ | Atomic sawtooth chain of the increment cycle; even nodes are integers, odd nodes are compressed fractions | 29.4.2 |
| $T_-(x)=(-1)\oslash\bigl(x\odot(-1)\bigr)=x-1$ | Two-tick slot-alternating decrement cycle; consistent sign change $1\mapsto -1$ in both slots | 29.6 |
| $T_-^{\circ n}(x)=x-n$ | $n$-fold full-cycle decrement | 29.6 |
| $T_-^{\circ n}(x)=\underbrace{(-1)\oslash\bigl(\cdots((-1)\oslash(x\odot(-1)))\odot(-1)\cdots\bigr)}_{n\ \text{cycles}}=x-n$ | Expanded notation of the $n$-fold decrement cycle | 29.6 |
| $M=1\oslash\bigl(1\oslash(1\odot1)\bigr)=-1$ | KMR negative-unit atom; formula label **(29.NU)** | 29.6a.4 |
| $T_-(x)=M\oslash\bigl(x\odot M\bigr)=x-1$ | Decrement in KMR-only notation without literal negative unit | 29.6a |
| $T_-(x)=M\oslash(x\oslash1)=x-1$ | Decrement via the KMR negative-unit atom $M$ | 29.6a.4 |
| $T_-(x)=-(1\odot(x\oslash1))=x-1$ | Negated direct outer atom gives the decrement | 29.6a.5 |
| $T_-(x)=(-1)\oslash(x\oslash1)=x-1$ | Decrement via negative-unit outer inverse atom and inverse inner atom | 29.6a.3 |
| $R(x)=1\odot(x\oslash1)=1-x$ | Reflection about $1/2$; involution $R(R(x))=x$; not a decrement; $1\odot(x\oslash1)\neq x-1$ | 29.6a |
| $R_{-1/2}(x)=-(1\oslash(x\odot1))=-x-1$ | Reflection about $-1/2$ | 29.6a.5 |
| $R_{-1/2}(x)=(-1)\odot(x\odot1)=-x-1$ | Negative increment; reflection about $-1/2$ | 29.6a.3 |
| $R_{-1/2}(R_{-1/2}(x))=x$ | Involution  | 29.6a.5 |
| $1\odot\bigl(-(x\oslash1)\bigr)=\dfrac{1-x}{1-2x}$ | Not a increment or decrement; Möbius transformation with pole at $x=1/2$ | 29.6a.3 |

### 12. Continuous Phase Atom (S_00023)
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $F(A,B,E)=\dfrac{A}{E\pm AB}=\dfrac{A/E}{1\pm (A/E)B}$ | Atom with adjustable unit $E$; $E$ occupies the unity position in the denominator | 23.1 |
| $\lambda\cdot(A\odot K)=(\lambda A)\odot(K/\lambda)$ | Scaling property; separate algebraic symmetry, not identified with $E$ | 23.1 |
| $U(\alpha)=\sin^2(\alpha)+\cos^2(\alpha+\pi/2)=1-\cos(2\alpha)$ | Decomposition of unity | 23.2 |
| $F(A,B,\alpha)=\dfrac{A}{U(\alpha)+AB}=\dfrac{A/U(\alpha)}{1+(A/U(\alpha))B}$ | Continuous phase atom | 23.3 |
| $F(A,B,E,\alpha)=\dfrac{A/E}{U(\alpha)+(A/E)B}=\dfrac{A}{E U(\alpha)+AB}$ | Combined form; domain $E\neq0$, $E U(\alpha)+AB\neq0$ | 23.3 |
| $B>0\Rightarrow\odot\text{-like},\quad B<0\Rightarrow\oslash\text{-like}$ | Sign of $B$ as operator-duality switch | 23.3 |
| $U=0$: $F=1/B$ for $A\neq0$, $B\neq0$; $A=0$ undefined | Degenerate case at $\alpha=0$ | 23.3 |
| $U=1$ ($\alpha=\pi/4$): $F=\dfrac{A}{E+AB}$; at $E=1$: $\dfrac{A}{1+AB}$ | Canonical atom as continuous waypoint | 23.3 |
| $U=0$ degenerate; $EU=1$ parabolic ($B=0$ identity); $EU>0$, $EU\neq1$ hyperbolic; $EU<0$ orientation-reversing; $E=0$ inadmissible | Classification for real parameters | 23.4 |
| Elliptic class requires $\Delta>0$ and $\tau^2-4\Delta<0$; not attained for real parameters; complex continuation | Real-parameter limitation | 23.4 |

$$
M_B=\begin{pmatrix}0 & A/E \\
A/E & U(\alpha)
\end{pmatrix}
$$ 

$\tau_B=U(\alpha)$, $\Delta_B=-(A/E)^2$ 
Möbius matrix in $B$; for $A,E\neq0$: $\Delta_B<0$, two real fixed points, orientation-reversing; $A=0$ degenerate, section 23.4.

$$
M_A=\begin{pmatrix}1 & 0 \\
B & E U(\alpha)
\end{pmatrix}
$$

$\tau_A=1+E U(\alpha)$, $\Delta_A=E U(\alpha)$
Möbius matrix in $A$; discriminant $(1-EU(\alpha))^2$, section 23.4

### 13. Curvature Atom (S_00024)
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $\cos_k^2(\alpha)+k\sin_k^2(\alpha)=1$ | Generalized Pythagorean identity | 24.3 |
| $\cos_k(2\alpha)=\cos_k^2(\alpha)-k\sin_k^2(\alpha)$ | Generalized double-angle formula | 24.3 |
| $U_k(\alpha)=1-\cos_k(2\alpha)=2k\sin_k^2(\alpha)$ | Deformed unity | 24.3 |
| $k>0$: $U_k\in[0,2]$, zeros $\alpha=\pi n/\sqrt{k}$; $k=0$: $U_0=0$; $k<0$: $U_k\le0$, zero only $\alpha=0$ | Ranges and zeros of $U_k$ | 24.3 |
| $F_k(A,B,E,\alpha)=\dfrac{A/E}{U_k(\alpha)+(A/E)B}=\dfrac{A}{E U_k(\alpha)+AB}$ | Curvature atom; domain $E\neq0$, $E U_k(\alpha)+AB\neq0$ | 24.4 |
| $U_k=0$: $F_k=1/B$ for $A\neq0$, $B\neq0$; $A=0$ undefined | Degenerate case | 24.4 |
| $U_k=0$ degenerate; $EU_k=1$ parabolic ($B=0$ identity); $EU_k>0$, $EU_k\neq1$ hyperbolic; $EU_k<0$ orientation-reversing; $E=0$ inadmissible | Classification for real parameters | 24.5 |
| $k>0$, $\alpha=\dfrac{\pi}{4\sqrt{k}}+\dfrac{\pi n}{2\sqrt{k}}$: $U_k=1$, $F_k=\dfrac{A}{E+AB}$; at $E=1$: $\dfrac{A}{1+AB}$ | Classical waypoint | 24.6 |
| $1\to U_{k_1}(\alpha_1)\to U_{k_2}(\alpha_2;U_{k_1})\to\cdots$ | Recursive unfolding; heuristic scheme, not a verified formula | 24.7 |
| Elliptic class not attained for real parameters; complex continuation | Real-parameter limitation | 24.5 |

$$
M_B=\begin{pmatrix}0 & A/E \\
A/E & U_k(\alpha)
\end{pmatrix}
$$

$\tau_B=U_k(\alpha)$, $\Delta_B=-(A/E)^2$ Matrix in $B$; for $A,E\neq0$: $\Delta_B<0$, two real fixed points, orientation-reversing, section 24.5

$$
M_A=\begin{pmatrix}1 & 0 \\
B & E U_k(\alpha)
\end{pmatrix}
$$

$\tau_A=1+E U_k(\alpha)$, $\Delta_A=E U_k(\alpha)$ Matrix in $A$; discriminant $(1-EU_k(\alpha))^2$, section 24.5

### 14. Dimensional Modulations (2D and 3D Cross-Chains)
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $u_1(t)\, u_2(t) = C$ | True invariant of real 2D cross-chain (hyperbolic) | 21.2.3 |
| $u_1(t) = u_1(0)\, e^{t/C}, \; u_2(t) = u_2(0)\, e^{-t/C}$ | Explicit 2D exponential solution | 21.2.3 |
| $v_+^2 - v_-^2 = 2C$ | 2D invariant in canonical (Minkowski) form | 21.2.3 |
| $u_1 + u_3 = C$ | True invariant of real 3D mediated cascade (linear) | 21.3.4 |
| $u_1^2 + u_2^2 + u_3^2 \neq \text{const}$ | Failed spherical invariant in 3D | 21.3.3 |

### 15. Complex Continuation and Trigonometry (S_00022)
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $z(t) = \frac{1}{u + jt} = \frac{u - jt}{u^2 + t^2}$ | Complex KMR flow (imaginary parameter $K=jt$) | 22.1 |
| $\left( \mathop{\mathrm{Re}} z - \frac{1}{2u} \right)^2 + (\mathop{\mathrm{Im}} z)^2 = \left( \frac{1}{2u} \right)^2$ | Circle invariant in the complex plane | 22.2 |
| $R = \frac{1}{2\lvert u\rvert}$ | Radius of the complex circle ($u\neq 0$) | 22.2 |
| $\cos\theta = \frac{u}{\sqrt{u^2 + t^2}}, \quad \sin\theta = \frac{t}{\sqrt{u^2 + t^2}}$, where $\theta = \mathrm{atan2}(t,u)$ | Sine and cosine as rational projections of the flow | 22.3 |
| $\frac{z(t)}{\lvert z(t) \rvert} = e^{-j\theta}$, where $\theta = \mathrm{atan2}(t,u)$ | Euler's formula as polar form of the chain | 22.4 |

### 16. Algebraic Origin of j and Inverse Multiplicity (S_00022)
| Formula | Property Description | Section Reference |
|---------|---------------------|-------------------|
| $X' = -X^2,\; X = A \odot K$ | Flow equation in target variable (see §4) | 22.0.1 |
| $X' \le 0$ for $X \in \mathbb{R}$ | Real trajectories are non-increasing | 22.0.2 |
| $X' > 0 \Rightarrow X^2 = -X' < 0$ | Positive derivative forces negative $X^2$ | 22.0.3 |
| $X^2 = -X',\; X = \pm j\sqrt{X'}$ | Two branches of the square root for $X' > 0$ | 22.0.2 |
| $X = \pm j,\; X' = 1$ | Two roots of $X^2 = -1$ with unit slope | 22.0.3, 22.0.4 |
| $1/j = -j,\; -1/j = j$ | Identifications of the two branches | 22.0.4 |
| $K = \bigl(A \oslash \tfrac{1}{X}\bigr)^{-1} = \dfrac{1}{A} - \dfrac{1}{X}$ | Inverse map for $A\oslash K=X$, written via $\oslash$ | 22.8.1 |
| $K = -\bigl(A \odot (-\tfrac{1}{X})\bigr)^{-1} = \dfrac{1}{X} - \dfrac{1}{A}$ | Inverse map for $A\odot K=X$, written via $\odot$ | 22.8.1 |
| $K = \bigl(A \oslash (-j)\bigr)^{-1} = j + \dfrac{1}{A}$ | Case 1: target $X = j$, via $\oslash$ | 22.8.3 |
| $K = -\bigl(A \odot j\bigr)^{-1} = -j - \dfrac{1}{A}$ | Case 2: target $X = j$, via $\odot$ | 22.8.3 |
| $K = \bigl(A \oslash j\bigr)^{-1} = \dfrac{1}{A} - j$ | Case 3: target $X = -j$, via $\oslash$ | 22.8.3 |
| $K = -\bigl(A \odot (-j)\bigr)^{-1} = j - \dfrac{1}{A}$ | Case 4: target $X = -j$, via $\odot$ | 22.8.3 |
| $K = \bigl(A \oslash j\bigr)^{-1} = \dfrac{1}{A} - j$ | Case 5: target $X = 1/j = -j$, via $\oslash$ (same as Case 3) | 22.8.3 |
| $K = -\bigl(A \odot (-j)\bigr)^{-1} = j - \dfrac{1}{A}$ | Case 6: target $X = 1/j = -j$, via $\odot$ (same as Case 4) | 22.8.3 |
| $K = \bigl(A \oslash (-j)\bigr)^{-1} = j + \dfrac{1}{A}$ | Case 7: target $X = -1/j = j$, via $\oslash$ (same as Case 1) | 22.8.3 |
| $K = -\bigl(A \odot j\bigr)^{-1} = -j - \dfrac{1}{A}$ | Case 8: target $X = -1/j = j$, via $\odot$ (same as Case 2) | 22.8.3 |
| $K = -j - \dfrac{1}{A}$ | Simplified value via $\odot$ for targets $X=j$ and $X=-1/j$ | 22.8.3 |
| $K = j - \dfrac{1}{A}$ | Simplified value via $\odot$ for targets $X=-j$ and $X=1/j$ | 22.8.3 |
| $K = j + \dfrac{1}{A}$ | Simplified value via $\oslash$ for targets $X=j$ and $X=-1/j$ | 22.8.3 |
| $K = \dfrac{1}{A} - j$ | Simplified value via $\oslash$ for targets $X=-j$ and $X=1/j$ | 22.8.3 |
| $\left(j - \dfrac{1}{A}\right) - \left(-j - \dfrac{1}{A}\right) = 2j$ | Difference between the two distinct parameters via $\odot$ | 22.8.4 |
| $\left(j + \dfrac{1}{A}\right) - \left(\dfrac{1}{A} - j\right) = 2j$ | Difference between the two distinct parameters via $\oslash$ | 22.8.4 |
| $X' = -X^2 = 1$ at $X = \pm j$ | Same positive derivative at both targets for the direct operator $A\odot K=X$ | 22.8.4 |
| $X' = X^2 = -1$ at $X = \pm j$ | Same negative derivative at both targets for the inverse operator $A\oslash K=X$ | 22.8.4 |
| $K_j = -j - \dfrac{1}{A},\quad \bar K_j = j - \dfrac{1}{A}$ for $A \in \mathbb{R}$ | Conjugate pair via $\odot$: bar maps branch $X=j$ to branch $X=-j$ | 22.8.4 |
| $K_j = -(A \odot j)^{-1},\quad \bar K_j = -(A \odot (-j))^{-1}$ for $A \in \mathbb{R}$ | Conjugate pair via $\odot$ in KMR form | 22.8.4 |
| $K_j = j + \dfrac{1}{A},\quad \bar K_j = \dfrac{1}{A} - j$ for $A \in \mathbb{R}$ | Conjugate pair via $\oslash$: bar maps branch $X=j$ to branch $X=-j$ | 22.8.4 |
| $K_j = (A \oslash (-j))^{-1},\quad \bar K_j = (A \oslash j)^{-1}$ for $A \in \mathbb{R}$ | Conjugate pair via $\oslash$ in KMR form | 22.8.4 |
---

## Domain Restrictions and Singularities

### Direct Operator ($⊙$)
- **Domain**: $A, K \in \mathbb{R}$ with $1 + K \cdot A \neq 0$
- **Singularity**: $K = -1/A$ (simple pole)
- **Limit at singularity**: $\lim_{K \to -1/A} A ⊙ K = \infty$
- **Special cases**: $A = 0 \Rightarrow A ⊙ K = 0$ for all $K$

### Inverse Operator ($⊘$)
- **Domain**: $A, K \in \mathbb{R}$ with $1 - K \cdot A \neq 0$
- **Singularity**: $K = 1/A$ (simple pole)
- **Limit at singularity**: $\lim_{K \to 1/A} A ⊘ K = \infty$
- **Special cases**: $A = 0 \Rightarrow A ⊘ K = 0$ for all $K$

---

## Important Theorems

### Theorem 1 (Canonical Extension)
The expressions $A ⊙ K = A/(1 + K·A)$ and $A ⊘ K = A/(1 - K·A)$ provide unique continuous extensions from integer $K$ to real $K$ satisfying consistency, duality, and group properties. (Section 9.2)

### Theorem 2 (Dual Generators)
The fractional compositions satisfy the differential equations:
- $\frac{\partial}{\partial K}(A ⊙ K) = -(A ⊙ K)^2$, $A ⊙ 0 = A$
- $\frac{\partial}{\partial K}(A ⊘ K) = (A ⊘ K)^2$, $A ⊘ 0 = A$
with locally unique solutions. (Section 9.3)

### Theorem 3 (Simple Poles)
At singularities:
- $A ⊙ (-A^{-1} + \varepsilon) = 1/\varepsilon$
- $A ⊘ (A^{-1} + \varepsilon) = -1/\varepsilon$
for $A \neq 0$ and small $\varepsilon$. (Section 9.4)

### Theorem 4 (Decomposition Theorem)
For any $A \neq 0$, $K \in \mathbb{R}$, and $D, F \in \mathbb{R}^+$:

$$
A ⊙ (K \cdot (D + F)) = \left( A ⊙ (K \cdot D) \right) ⊙ (K \cdot F)
$$

This theorem enables fractional iteration and efficient computation by decomposing operations into integer and fractional components. (Section 14.3)

### Theorem 5 (Arithmetic Realization and Zero Deformation)
All fundamental arithmetic operations can be expressed purely through KMR operators. Zero is not a neutral element in the classical sense, but is "remembered" as $1/A$. The identity $t - 0 = t$ is represented as $t = (A ⊙ t)^{-1} - (A ⊙ 0)^{-1}$. (Sections 14, 19.2.1)

### Theorem 6 (Iterator Paradigm)
The basis of the relational KMR algebra is not a set of points but an iterator. The continuous 1D KMR flow is a homogeneous chain $f^t(x) = x \odot t$. The self-referential chain $x_{n+1} = x \odot x_n$ converges to the attractor $x_\infty = (\sqrt{1+4x^2}-1)/(2x)$. (Sections 20.3, 20.6)

### Theorem 7 (Parabolic Abelian Constraints)
The atomic pair $\{f, f^{-1}\}$ consists of parabolic Möbius transformations (trace $\tau=2$) that share a fixed point. They generate an Abelian group isomorphic to $\mathbb{Z}$ or $\mathbb{R}$. Consequently, any sequential chain with constant parameters is strictly monotonic in the Abel coordinate $u=1/x$. (Section 21.4.1–21.4.2)

### Theorem 8 (Dimensional Modulation Invariants)
Real cross-modulation yields:
- Multiplicative invariant in 2D: $u_1 u_2 = C$ (hyperbolic).
- Linear invariant in 3D: $u_1 + u_3 = C$ (cascade cancellation).
- Spherical invariant $u_1^2+u_2^2+u_3^2=C$ is strictly impossible for real modulations. (Section 21.2, 21.3)

### Theorem 9 (Genesis of Trigonometry)
Complexification of the chain parameter ($K=jt$) moves the atom into the elliptic class. The complex flow $z(t) = 1/(u+jt)$ preserves a quadratic form of signature $(+,+)$, producing a circle of radius $R=1/(2u)$. Sine and cosine are rational projections of this complex chain. The imaginary unit $j$ is not postulated: it is forced by the flow equation $X'=-X^2$ — for real $X$ one has $X'\le 0$, and a positive derivative $X'=c>0$ requires $X^2=-c<0$, giving $X=\pm j\sqrt{c}$. At $c=1$ the equation $X^2=-1$ has exactly two roots $X=\pm j$, which yield exactly two distinct inverse parameters for each fixed equation: for $A\odot K=X$ they are $K^{\odot}(j)=-j-1/A$ and $K^{\odot}(-j)=j-1/A$; for $A\oslash K=X$ they are $K^{\oslash}(j)=j+1/A$ and $K^{\oslash}(-j)=1/A-j$. In both cases the two parameters differ by $2j$. (Sections 22.0, 22.8)

### Theorem 10 (Continuous Phase Atom)
The discrete choice between $\odot$ and $\oslash$ is absorbed by the continuous phase $\alpha$, the decomposition $U(\alpha)=1-\cos(2\alpha)$, and the signed modulation parameter $B$. With the adjustable unit $E$ the atom is

$$
F(A,B,E,\alpha)=\frac{A/E}{U(\alpha)+(A/E)B}=\frac{A}{E U(\alpha)+AB},
$$

with domain $E\neq0$, $E U(\alpha)+AB\neq0$. The sign of $B$ determines direct or inverse behavior; $\alpha$ controls the geometry through $U(\alpha)$. For real parameters, $M_A$ has $\tau_A=1+E U(\alpha)$, $\Delta_A=E U(\alpha)$ and discriminant $(1-E U(\alpha))^2$; $M_B$ has $\tau_B=U(\alpha)$, $\Delta_B=-(A/E)^2$. Classification: $U=0$ degenerate ($F=1/B$ for $A,B\neq0$); $E U=1$ parabolic (at $B=0$ identity); $E U>0$, $E U\neq1$ hyperbolic; $E U<0$ orientation-reversing; $E=0$ inadmissible in the form with $A/E$. The elliptic class requires complex continuation. The canonical atom appears at $U=1$ ($\alpha=\pi/4$), $E=1$. (Section 23)

### Theorem 11 (Curvature Generalization)
The continuous phase atom is generalized to constant curvature $k$ by deforming unity $1\to U_k(\alpha)=1-\cos_k(2\alpha)$, with generalized Pythagorean identity $\cos_k^2(\alpha)+k\sin_k^2(\alpha)=1$. The curvature atom is

$$
F_k(A,B,E,\alpha)=\frac{A/E}{U_k(\alpha)+(A/E)B}=\frac{A}{E U_k(\alpha)+AB},
$$

with $E\neq0$, $E U_k(\alpha)+AB\neq0$. The matrices are $M_B=\begin{pmatrix}0 & A/E \\ A/E & U_k\end{pmatrix}$ and $M_A=\begin{pmatrix}1 & 0 \\ B & E U_k\end{pmatrix}$; the classification is the same as in Theorem 10 with $U$ replaced by $U_k$. For real parameters, the elliptic class is not attained and requires complex continuation. For $k>0$, the classical waypoint occurs at $\alpha=\pi/(4\sqrt{k})+\pi n/(2\sqrt{k})$, where $U_k=1$ and $F_k=A/(E+AB)$; at $E=1$ this is $A/(1+AB)$. The ranges are: $k>0$: $U_k\in[0,2]$, zeros $\alpha=\pi n/\sqrt{k}$; $k=0$: $U_0=0$; $k<0$: $U_k\le0$, zero only $\alpha=0$. The recursive unfolding $1\to U_{k_1}(\alpha_1)\to U_{k_2}(\alpha_2;U_{k_1})\to\cdots$ is a heuristic scheme, not a verified formula. (Section 24)
