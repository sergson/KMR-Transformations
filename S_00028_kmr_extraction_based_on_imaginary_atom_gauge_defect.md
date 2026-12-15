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

# S_00028. Extraction Based on an Imaginary Atom and a Gauge Defect in KMR Chains

**Author**: Sergei Terikhov  
**Date**: 15.12.2026

## Abstract

We develop an additional extraction method for KMR chains based on the tunneling/extraction formalism of S_00011 and the complex continuation of S_00022. The method uses an auxiliary imaginary atom $z\in\{j,-j\}$ as a unit-modulus “tunneling probe.” Since $1/z=-z$ for $z^2=-1$, the reciprocal operation coincides with a branch switch on $\{\pm j\}$. This yields a family of extraction equations whose zero-defect member recovers the unknown block exactly. A nonzero complex residual $C$ is introduced and called the **gauge defect** (defect of the adjustable unit). In the canonical case $E=1$ we have $C=0$; for the generalized atom of S_00023,

$$
F_E^{\pm}(A,b)=\frac{A}{E\pm Ab}, \qquad E\neq0,
$$

the defect $C$ estimates the adjustable unit $E$. All eight formal cases of S_00022 collapse pairwise to four distinct extraction equations: two direct-type and two inverse-type. The method is compared with the standard extraction formula of S_00011, written in KMR form via $\odot,\oslash$, and illustrated numerically.

---

## 1. Notation and Conventions

Chains are left-associative, as in S_00011:

$$
A\odot K\odot C := ((A\odot K)\odot C).
$$

We use:

- $A\in\mathbb R$, $A\neq0$, as the fixed initial atom;
- $b$ as a block (quantum, element) of decomposition of a KMR chain (in the sense of KMR chains, §§7, 12), which is also an atom in the sense of unarity of atomic algebra (§26);
- $X$ as the extracted value (estimate of the block $b$);
- $z\in\{j,-j\}$ as an auxiliary imaginary atom, $j^2=-1$, used as a unit-modulus tunneling probe;
- $C$ as the complex **gauge defect** (defect of the adjustable unit), not a chain element;
- $E$ as the adjustable unit of S_00023. In the canonical KMR algebra $E=1$.

The generalized atom of S_00023 is written as

$$
F_E^{\pm}(A,b)=\frac{A}{E\pm Ab}=\frac{A/E}{1\pm(A/E)b}, \qquad E\neq0.
$$

For $E=1$ and the plus sign,

$$
F_1^+(A,b)=\frac{A}{1+Ab}=A\odot b.
$$

When $E\neq1$, the canonical operators $\odot,\oslash$ lose their group, tunneling, and extraction properties; $C$ is precisely the residual that detects this loss.

**Domains.** For $F_E^\pm(A,b)$: $E\neq0$, $E\pm Ab\neq0$. The form $F_E^\pm=(A/E)/(1\pm(A/E)b)$ requires $E\neq0$; at $E=0$ the first form formally gives $1/b$ for $A,b\neq0$, but this is a degenerate limit, not an adjustable unit. For formulas (28.4), (28.7): $F\neq0$, $C+z\neq0$, $C-z\neq0$. For (28.13)–(28.16): $E-1-zA\neq0$, $E-1+zA\neq0$, $C\pm z\neq0$.

---

## 2. Relation to Standard Extraction and Tunneling

In S_00011, extraction from a chain $X=A_1\odot\cdots\odot A_n$ uses the reciprocal coordinate $u=1/x$. For an intermediate element $A_k$,

$$
A_k=\frac{1}{P}-\frac{1}{L},
$$

where

$$
P=X\oslash A_n\oslash\cdots\oslash A_{k+1}, \qquad L=A_1\odot\cdots\odot A_{k-1}.
$$

Thus extraction is a difference of reciprocal coordinates.

Tunneling (S_00011, §11.2) is

$$
Y\odot X\oslash Y^{-1}=X^{-1}.
$$

In the reciprocal coordinate $u=1/x$, this is again the reciprocal operation $X\mapsto1/X$.

The complex continuation of S_00022 adds the special identification

$$
\frac1j=-j, \qquad \frac1{-j}=j.
$$

Therefore, on the unit-modulus pair $\{\pm j\}$, the reciprocal map coincides with complex conjugation:

$$
j^{-1}=-j=\bar j, \qquad (-j)^{-1}=j=\overline{-j}.
$$

This is the structural similarity between extraction and the imaginary atom: both are manifestations of the same inversion $X\mapsto1/X$ in the reciprocal coordinate. The imaginary atom $z=\pm j$ is a unit-modulus tunneling probe: it realizes the reciprocal without requiring $A^{-1}$ explicitly. A nonzero defect $C$ measures departure from the canonical adjustable unit $E=1$.

---

## 3. Identities with an Imaginary Atom

In this article, an imaginary atom is an auxiliary atom $z\in\{j,-j\}$ with $z^2=-1$, used as a unit-modulus probe; it is not an element of the KMR chain being decomposed.

For any admissible $Y$ and any imaginary atom $z$ with $z^2=-1$, we have

$$
Y\odot z=\frac{Y}{1+Yz}, \qquad (Y\odot z)^{-1}=\frac1Y+z.
$$

Therefore,

$$
Y\odot\left(-(Y\odot z)^{-1}\right)=Y\odot\left(-\frac1Y-z\right)=\frac{Y}{1+Y(-1/Y-z)}=-\frac1z=z.
$$

Thus,

$$
Y\odot\left(-(Y\odot z)^{-1}\right)=z, \qquad z^2=-1. \qquad (28.1)
$$

The dual identity for $\oslash$ is

$$
Y\oslash z=\frac{Y}{1-Yz}, \qquad (Y\oslash z)^{-1}=\frac1Y-z,
$$

and therefore

$$
Y\oslash\left((Y\oslash z)^{-1}\right)=Y\oslash\left(\frac1Y-z\right)=\frac{Y}{1-Y(1/Y-z)}=\frac1z=-z.
$$

Thus,

$$
Y\oslash\left((Y\oslash z)^{-1}\right)=-z, \qquad z^2=-1. \qquad (28.2)
$$

Identities (28.1)–(28.2) are the imaginary-atom analogues of the tunneling identity. They show that $z=\pm j$ acts as a reciprocal probe: the outer operation returns the branch label $z$ or $-z$.

---

## 4. Extraction Equations with Gauge Defect

### 4.1 Direct family

Let $F$ be the observed value and $X$ the value to be extracted. Introduce the complex defect $C$ by

$$
F\odot\left(-\bigl((A\odot X)\odot z\bigr)^{-1}\right)=C+z, \qquad z\in\{j,-j\}. \qquad (28.3)
$$

For $C=0$, identity (28.1) gives $X=b$ when $F=A\odot b$.

Put

$$
P=(A\odot X)\odot z=A\odot(X+z), \qquad R=C+z.
$$

Then (28.3) becomes

$$
F\odot(-P^{-1})=R.
$$

By definition of $\odot$,

$$
\frac{F}{1-F/P}=R \quad\Longrightarrow\quad P=\frac{FR}{R-F}.
$$

Since

$$
\frac1P=\frac1A+X+z,
$$

we obtain

$$
X=\frac1F-\frac1{C+z}-\frac1A-z. \qquad (28.4)
$$

If $F=A\odot b$, then $1/F=1/A+b$, and (28.4) simplifies to

$$
X=b-\frac1{C+z}-z. \qquad (28.5)
$$

At $C=0$, because $1/z=-z$,

$$
X=b-(-z)-z=b.
$$

### 4.2 Inverse family

The dual equation is

$$
F\oslash\left(\bigl((A\oslash X)\oslash z\bigr)^{-1}\right)=C-z, \qquad z\in\{j,-j\}. \qquad (28.6)
$$

Put

$$
Q=(A\oslash X)\oslash z=A\oslash(X+z), \qquad R=C-z.
$$

Then

$$
F\oslash(Q^{-1})=R,
$$

so

$$
Q=\frac{FR}{R-F}, \qquad \frac1Q=\frac1A-X-z.
$$

Hence

$$
X=\frac1A-\frac1F+\frac1{C-z}-z. \qquad (28.7)
$$

If $F=A\oslash b$, then $1/F=1/A-b$, and

$$
X=b+\frac1{C-z}-z. \qquad (28.8)
$$

At $C=0$, since $1/(-z)=z$,

$$
X=b+z-z=b.
$$

---

## 5. Complete Case Table According to S_00022, §22.8.3

In S_00022, the four formal targets $\{j,-j,1/j,-1/j\}$ collapse to $\{j,-j\}$, and for each fixed operator equation there are exactly two distinct inverse parameters. We list all eight formal cases and the corresponding extraction equations.

Rows 5, 6, 7, 8 coincide respectively with rows 4, 3, 2, 1.

| No. | Formal target $Z$ | Operator in S_00022 | Simplified $z$ and inverse parameter $K$ | Extraction equation for $X$ | Solution |
|---:|:---:|:---:|:---|:---|:---|
| 1 | $Z=j$ | $A\odot K=Z$ | $z=j,\; K=-j-\dfrac1A$ | $F\odot\left(-((A\odot X)\odot j)^{-1}\right)=C+j$ | $X=\dfrac1F-\dfrac1{C+j}-\dfrac1A-j$ |
| 2 | $Z=j$ | $A\oslash K=Z$ | $z=j,\; K=j+\dfrac1A$ | $F\oslash\left(((A\oslash X)\oslash j)^{-1}\right)=C-j$ | $X=\dfrac1A-\dfrac1F+\dfrac1{C-j}-j$ |
| 3 | $Z=-j$ | $A\odot K=Z$ | $z=-j,\; K=j-\dfrac1A$ | $F\odot\left(-((A\odot X)\odot(-j))^{-1}\right)=C-j$ | $X=\dfrac1F-\dfrac1{C-j}-\dfrac1A+j$ |
| 4 | $Z=-j$ | $A\oslash K=Z$ | $z=-j,\; K=\dfrac1A-j$ | $F\oslash\left(((A\oslash X)\oslash(-j))^{-1}\right)=C+j$ | $X=\dfrac1A-\dfrac1F+\dfrac1{C+j}+j$ |
| 5 | $Z=1/j=-j$ | $A\oslash K=Z$ | as in 4 | as in 4 | as in 4 |
| 6 | $Z=1/j=-j$ | $A\odot K=Z$ | as in 3 | as in 3 | as in 3 |
| 7 | $Z=-1/j=j$ | $A\oslash K=Z$ | as in 2 | as in 2 | as in 2 |
| 8 | $Z=-1/j=j$ | $A\odot K=Z$ | as in 1 | as in 1 | as in 1 |

**Conclusion on the number of equations.** Eight formal target labels produce only **four distinct extraction equations**:

$$
\begin{aligned}
&\text{direct, }z=j, &&\text{direct, }z=-j,\\
&\text{inverse, }z=j, &&\text{inverse, }z=-j.
\end{aligned}
$$

This is the extraction counterpart of the S_00022 result: for each fixed operator equation, four formal targets collapse to two distinct inverse parameters, hence to two distinct extraction equations. The multiplicity comes from $1/j=-j$, not from two preimages of the same target.

---

## 6. KMR Forms of the Extracted Value

The reciprocal terms in (28.4) and (28.7) can be collapsed into atomic expressions. For $z^2=-1$,

$$
\frac{1}{C+z}=(-z)\odot C, \qquad \frac{1}{C-z}=z\odot C.
$$

Indeed,

$$
(-z)\odot C=\frac{-z}{1-zC}=\frac{1}{C+z}, \qquad z\odot C=\frac{z}{1+zC}=\frac{1}{C-z}.
$$

Two useful identities follow:

$$
z+\frac{1}{C+z}=C\odot(-z), \qquad \frac{1}{C-z}-z=C\odot z.
$$

Thus sums of reciprocal terms are replaced by one direct atom. Here $C$ in the expressions $C\odot(\mp z)$ is a numerical defect parameter used as an argument of an auxiliary atom; it is not an element of the chain being decomposed.

For subtraction we use the reference identity: for an admissible $G$ and admissible $K,D$,

$$
K-D=-\left(\left((G\oslash K)\odot D\right)\oslash G^{-1}\right)^{-1}.
$$

Here $G$ is an auxiliary admissible atom (for example, $G=1$), chosen so that all operations in the chain are defined.

### Direct family

From (28.4),

$$
X=\mathcal E_A(F)-\left[C\odot(-z)\right], \qquad \mathcal E_A(F)=\left(F\oslash A^{-1}\right)^{-1}.
$$

In KMR form:

$$
X=-\left(\left(\left(G\oslash \mathcal E_A(F)\right)\odot\left(C\odot(-z)\right)\right)\oslash G^{-1}\right)^{-1}. \qquad (28.9)
$$

Or, after substituting $\mathcal E_A(F)$:

$$
X=-\left(\left(\left(G\oslash (F\oslash A^{-1})^{-1}\right)\odot\left(C\odot(-z)\right)\right)\oslash G^{-1}\right)^{-1}. \qquad (28.10)
$$

If $F=A\odot b$, then $\mathcal E_A(F)=b$, and

$$
X=-\left(\left(\left(G\oslash b\right)\odot\left(C\odot(-z)\right)\right)\oslash G^{-1}\right)^{-1}.
$$

### Inverse family

From (28.7),

$$
X=\left[C\odot z\right]-\mathcal E_A(F).
$$

In KMR form:

$$
X=-\left(\left(\left(G\oslash (C\odot z)\right)\odot \mathcal E_A(F)\right)\oslash G^{-1}\right)^{-1}. \qquad (28.11)
$$

Or, after substituting $\mathcal E_A(F)$:

$$
X=-\left(\left(\left(G\oslash (C\odot z)\right)\odot (F\oslash A^{-1})^{-1}\right)\oslash G^{-1}\right)^{-1}. \qquad (28.12)
$$

If $F=A\oslash b$, then $\mathcal E_A(F)=-b$, and

$$
X=-\left(\left(\left(G\oslash (C\odot z)\right)\odot(-b)\right)\oslash G^{-1}\right)^{-1}.
$$

In all formulas, $G$ is an auxiliary admissible atom (for example, $G=1$), chosen so that all operations in the chain are defined. The outer minus in the subtraction formulas is an arithmetic sign, not an element of the KMR chain. The simplest expressions via $1/U=1\odot U\oslash1$ remain valid as intermediate identities, but for KMR chains the collapsed forms (28.9)–(28.12) are used: in them $z+1/(C+z)$ and $1/(C-z)-z$ are already represented by one direct atom $C\odot(-z)$ and $C\odot z$.

---

## 7. Gauge Defect $C$ and Estimation of $E$

We call $C$ the **gauge defect** (defect of the adjustable unit). It is a complex residual, not a chain element. In the canonical algebra $E=1$, one has $C=0$. For the generalized atom of S_00023,

$$
F_E^+(A,b)=\frac{A}{E+Ab}, \qquad F_E^-(A,b)=\frac{A}{E-Ab},
$$

a nonzero $C$ measures departure from $E=1$.

### 7.1 Direct-like plus atom

Let $F=F_E^+(A,b)=A/(E+Ab)$. Substitute $X=b$ into the direct extraction equation (28.3). With $Y=A\odot b=A/(1+Ab)$, one has

$$
C_z^+(E)=F\odot\left(-(Y\odot z)^{-1}\right)-z.
$$

A direct calculation gives

$$
C_z^+(E)=\frac{A}{E-1-zA}-z. \qquad (28.13)
$$

Solving for $E$,

$$
\widehat E_+(z)=1+zA+\frac{A}{C+z}. \qquad (28.14)
$$

At $C=0$, using $1/z=-z$,

$$
\widehat E_+(z)=1+zA-Az=1.
$$

### 7.2 Inverse-like minus atom

Let $F=F_E^-(A,b)=A/(E-Ab)$. Using the dual extraction equation (28.6) with $X=b$,

$$
C_z^-(E)=\frac{A}{E-1+zA}+z. \qquad (28.15)
$$

Hence

$$
\widehat E_-(z)=1-zA+\frac{A}{C-z}. \qquad (28.16)
$$

At $C=0$, again $\widehat E_-(z)=1$.

Thus $C$ is an estimator of the adjustable unit $E$: the canonical value $E=1$ corresponds exactly to $C=0$, while $E\neq1$ produces a nonzero complex defect. For real $E$, the imaginary parts of the two branch estimates must be mutually consistent; using both $z=j$ and $z=-j$ gives a symmetrized estimate.

---

## 8. Numerical Example

Let

$$
A=3, \qquad b=1, \qquad z=j.
$$

### 8.1 Canonical case $E=1$

Then

$$
F=A\odot b=3\odot1=\frac{3}{1+3}=\frac34.
$$

With $C=0$, formula (28.5) gives

$$
X=b-\frac1{0+j}-j=1-\frac1j-j=1-(-j)-j=1.
$$

Thus,

$$
X=1=b.
$$

Verification:

$$
(A\odot X)\odot j=(3\odot1)\odot j=\frac34\odot j=\frac{3}{4+3j}=\frac{12-9j}{25}.
$$

Its reciprocal is

$$
\left(\frac{12-9j}{25}\right)^{-1}=\frac{25}{12-9j}=\frac43+j.
$$

Therefore,

$$
F\odot\left(-\left(\frac43+j\right)\right)=\frac34\odot\left(-\frac43-j\right)=\frac{3/4}{1+(3/4)(-4/3-j)}=\frac{3/4}{-3j/4}=-\frac1j=j.
$$

Hence

$$
j-j=0=C.
$$

The canonical defect vanishes.

### 8.2 Noncanonical adjustable unit $E=2$

Take the plus generalized atom

$$
F=F_2^+(3,1)=\frac{3}{2+3}=\frac35.
$$

Using (28.13) with $z=j$,

$$
C=\frac{3}{2-1-3j}-j=\frac{3}{1-3j}-j=\frac{3(1+3j)}{10}-j=\frac{3+9j}{10}-j=0.3-0.1j.
$$

Thus,

$$
C=0.3-0.1j\neq0.
$$

The estimate (28.14) gives

$$
\widehat E=1+3j+\frac{3}{0.3-0.1j+j}=1+3j+\frac{3}{0.3+0.9j}.
$$

Since

$$
\frac{3}{0.3+0.9j}=\frac{3}{0.3(1+3j)}=\frac{10}{1+3j}=1-3j,
$$

we obtain

$$
\widehat E=1+3j+1-3j=2.
$$

So the defect $C=0.3-0.1j$ correctly estimates $E=2$.

Finally, formula (28.4) recovers

$$
X=\frac1F-\frac1{C+j}-\frac1A-j=\frac53-\frac1{0.3+0.9j}-\frac13-j.
$$

Because

$$
\frac1{0.3+0.9j}=\frac13-j,
$$

we get

$$
X=\frac53-\left(\frac13-j\right)-\frac13-j=1=b.
$$

Thus, even for $E\neq1$, the defect $C$ allows both extraction of $b$ and estimation of $E$; this aspect requires separate study and is only noted here for the future.

---

## 9. Conclusion

1. The imaginary atom $z=\pm j$ is a unit-modulus tunneling probe: because $1/z=-z$, the reciprocal operation coincides with a branch switch on $\{\pm j\}$.
2. The imaginary-atom extraction identities (28.1)–(28.2) are direct analogues of the tunneling identity of S_00011.
3. The general extraction equations (28.3) and (28.6) recover the unknown block exactly at $C=0$.
4. All eight formal cases of S_00022 collapse pairwise to **four distinct extraction equations**: two direct-type and two inverse-type.
5. The complex residual $C$ is the **gauge defect** (defect of the adjustable unit). It is zero precisely in the canonical case $E=1$ and estimates the adjustable unit $E$ of the generalized atom $A/(E\pm Ab)$ via (28.14) and (28.16). Thus the defect $C$ allows both extraction of the block $b$ and estimation of $E$ for the adjustable (noncanonical) unit; the latter requires separate study and is not part of this article, but is noted for the future.
6. When $E\neq1$, the canonical operators $\odot,\oslash$ lose their group and tunneling properties; the defect $C$ is the correct object for detecting and estimating this departure.
7. In the form of the requirement $C=0$, at the current stage of atomic algebra, the method is already suitable for studying data such as the form of atoms in a chain with respect to their compliance with the canonical form, and in perspective also for searching for a universal atom as a block for decompositions of the total value of a given initial chain into elements obeying the canonical operations $\odot,\oslash$, which has separate applied and analytical value.
---
