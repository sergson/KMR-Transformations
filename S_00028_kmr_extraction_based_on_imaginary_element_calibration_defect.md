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

# S_00028. Extraction based on an imaginary element and a calibration defect in KMR chains

**Author**: Sergei Terikhov  
**Date**: 15.12.2026  


## Abstract

We develop an additional extraction method for KMR chains based on the tunneling/extraction formalism of S_00011 and the complex continuation of S_00022. The method uses an auxiliary imaginary target \(z\in\{j,-j\}\) as a unit-modulus "tunneling probe". Because \(1/z=-z\) for \(z^2=-1\), the reciprocal operation coincides with a branch switch on \(\{\pm j\}\). This yields a family of extraction equations whose zero-defect member recovers the unknown element exactly. A nonzero complex residual \(C\) is introduced and called the **gauge defect** (unit defect). In the canonical case \(D=1\) one has \(C=0\); for the generalized atom of S_00023,
\[
F_D^{\pm}(A,b)=\frac{A}{D\pm Ab},
\]
the defect \(C\) estimates the gauge scalar \(D\). All eight formal cases of S_00022 collapse pairwise to four distinct extraction equations: two direct-type and two inverse-type. The method is compared with the standard extraction formula of S_00011, written in KMR form via \(\odot,\oslash\), and illustrated numerically.

---

## 1. Notation and Conventions

Chains are left-associative, as in S_00011:
\[
A\odot K\odot C := ((A\odot K)\odot C).
\]

We use:
- \(A\in\mathbb R\), \(A\neq0\), as the fixed anchor;
- \(b\) as the unknown element in the observed chain value
  \[
  F=A\odot b=\frac{A}{1+Ab};
  \]
- \(X\) as the extracted value (estimate of \(b\));
- \(z\in\{j,-j\}\) as the auxiliary imaginary target, with \(j^2=-1\);
- \(C\) as the complex **gauge defect** (unit defect), not a chain element;
- \(D\) as the gauge scalar of S_00023. In the canonical KMR algebra \(D=1\).

The generalized atom of S_00023 is written as
\[
F_D^{\pm}(A,b)=\frac{A}{D\pm Ab}
=\frac{D\cdot A}{1\pm A(b/D)}.
\]
For \(D=1\) and the plus sign,
\[
F_1^+(A,b)=\frac{A}{1+Ab}=A\odot b.
\]
When \(D\neq1\), the canonical operators \(\odot,\oslash\) lose their group, tunneling, and extraction properties; \(C\) is precisely the residual that detects this loss.

---

## 2. Relation to Standard Extraction and Tunneling

In S_00011, extraction from a chain \(X=A_1\odot\cdots\odot A_n\) uses the inverse (Abel) coordinate \(u=1/x\). For an intermediate element \(A_k\),
\[
A_k=\frac{1}{P}-\frac{1}{L},
\]
where
\[
P=X\oslash A_n\oslash\cdots\oslash A_{k+1},
\qquad
L=A_1\odot\cdots\odot A_{k-1}.
\]
Thus extraction is a difference of reciprocal coordinates.

Tunneling (S_00011, §11.2) is
\[
Y\odot X\oslash Y^{-1}=X^{-1}.
\]
In the Abel coordinate \(u=1/x\), this is again the reciprocal operation \(X\mapsto1/X\).

The imaginary continuation of S_00022 adds the special identification
\[
\frac1j=-j,\qquad \frac1{-j}=j.
\]
Therefore on the unit-modulus pair \(\{\pm j\}\) the reciprocal map coincides with complex conjugation:
\[
j^{-1}=-j=\bar j,\qquad (-j)^{-1}=j=\overline{-j}.
\]
This is the structural similarity between extraction and the imaginary element: both are manifestations of the same inversion \(X\mapsto1/X\) in the Abel coordinate. The imaginary target \(z=\pm j\) is a unit-modulus tunneling probe: it realizes the reciprocal without requiring \(A^{-1}\) explicitly. A nonzero defect \(C\) measures departure from the canonical gauge \(D=1\).

---

## 3. Imaginary-Anchor Identities

For any admissible \(Y\) and any \(z\) with \(z^2=-1\), one has
\[
Y\odot z=\frac{Y}{1+Yz},
\qquad
(Y\odot z)^{-1}=\frac1Y+z.
\]
Hence
\[
Y\odot\left(-(Y\odot z)^{-1}\right)
=
Y\odot\left(-\frac1Y-z\right)
=
\frac{Y}{1+Y(-1/Y-z)}
=
-\frac1z
=
z.
\]
Thus
\[
\boxed{Y\odot\left(-(Y\odot z)^{-1}\right)=z,\qquad z^2=-1.}
\tag{28.1}
\]

The dual identity for \(\oslash\) is
\[
Y\oslash z=\frac{Y}{1-Yz},
\qquad
(Y\oslash z)^{-1}=\frac1Y-z,
\]
and therefore
\[
Y\oslash\left((Y\oslash z)^{-1}\right)
=
Y\oslash\left(\frac1Y-z\right)
=
\frac{Y}{1-Y(1/Y-z)}
=
\frac1z
=
-z.
\]
Thus
\[
\boxed{Y\oslash\left((Y\oslash z)^{-1}\right)=-z,\qquad z^2=-1.}
\tag{28.2}
\]

Identities (28.1)–(28.2) are the imaginary-anchor analogues of the tunneling identity. They show that \(z=\pm j\) acts as a reciprocal probe: the outer operation returns the branch label \(z\) or \(-z\).

---

## 4. Extraction Equations with Gauge Defect

### 4.1 Direct family

Let \(F\) be the observed value and \(X\) the value to be extracted. Introduce the complex defect \(C\) by
\[
\boxed{
F\odot\left(-\bigl((A\odot X)\odot z\bigr)^{-1}\right)-z=C,
\qquad z\in\{j,-j\}.
}
\tag{28.3}
\]
For \(C=0\), identity (28.1) gives \(X=b\) when \(F=A\odot b\).

Put
\[
P=(A\odot X)\odot z=A\odot(X+z),
\qquad
R=C+z.
\]
Then (28.3) becomes
\[
F\odot(-P^{-1})=R.
\]
By definition of \(\odot\),
\[
\frac{F}{1-F/P}=R
\quad\Longrightarrow\quad
P=\frac{FR}{R-F}.
\]
Since
\[
\frac1P=\frac1A+X+z,
\]
we obtain
\[
\boxed{
X=\frac1F-\frac1{C+z}-\frac1A-z.
}
\tag{28.4}
\]
If \(F=A\odot b\), then \(1/F=1/A+b\), and (28.4) simplifies to
\[
\boxed{
X=b-\frac1{C+z}-z.
}
\tag{28.5}
\]
At \(C=0\), because \(1/z=-z\),
\[
X=b-(-z)-z=b.
\]

### 4.2 Inverse family

The dual equation is
\[
\boxed{
F\oslash\left(\bigl((A\oslash X)\oslash z\bigr)^{-1}\right)+z=C,
\qquad z\in\{j,-j\}.
}
\tag{28.6}
\]
Put
\[
Q=(A\oslash X)\oslash z=A\oslash(X+z),
\qquad
R=C-z.
\]
Then
\[
F\oslash(Q^{-1})=R,
\]
so
\[
Q=\frac{FR}{R-F},
\qquad
\frac1Q=\frac1A-X-z.
\]
Hence
\[
\boxed{
X=\frac1A-\frac1F+\frac1{C-z}-z.
}
\tag{28.7}
\]
If \(F=A\oslash b\), then \(1/F=1/A-b\), and
\[
\boxed{
X=b+\frac1{C-z}-z.
}
\tag{28.8}
\]
At \(C=0\), since \(1/(-z)=z\),
\[
X=b+z-z=b.
\]

---

## 5. Complete Case Table According to S_00022, §22.8.3

In S_00022 the four formal targets \(\{j,-j,1/j,-1/j\}\) collapse to \(\{j,-j\}\), and for each fixed operator equation there are exactly two distinct inverse parameters. We now list all eight formal cases and the corresponding extraction equations. Rows 5–8 coincide pairwise with rows 3–4, 3–4, 1–2, 1–2 respectively.

| № | Formal target \(Z\) | Operator in S_00022 | Simplified \(z\) and inverse parameter \(K\) | Extraction equation for \(X\) | Solution |
|---:|:---:|:---:|:---|:---|:---|
| 1 | \(Z=j\) | \(A\odot K=Z\) | \(z=j,\; K=-j-\dfrac1A\) | \(F\odot\left(-((A\odot X)\odot j)^{-1}\right)-j=C\) | \(X=\dfrac1F-\dfrac1{C+j}-\dfrac1A-j\) |
| 2 | \(Z=j\) | \(A\oslash K=Z\) | \(z=j,\; K=j+\dfrac1A\) | \(F\oslash\left(((A\oslash X)\oslash j)^{-1}\right)+j=C\) | \(X=\dfrac1A-\dfrac1F+\dfrac1{C-j}-j\) |
| 3 | \(Z=-j\) | \(A\odot K=Z\) | \(z=-j,\; K=j-\dfrac1A\) | \(F\odot\left(-((A\odot X)\odot(-j))^{-1}\right)+j=C\) | \(X=\dfrac1F-\dfrac1{C-j}-\dfrac1A+j\) |
| 4 | \(Z=-j\) | \(A\oslash K=Z\) | \(z=-j,\; K=\dfrac1A-j\) | \(F\oslash\left(((A\oslash X)\oslash(-j))^{-1}\right)-j=C\) | \(X=\dfrac1A-\dfrac1F+\dfrac1{C+j}+j\) |
| 5 | \(Z=1/j=-j\) | \(A\oslash K=Z\) | same as 4 | same as 4 | same as 4 |
| 6 | \(Z=1/j=-j\) | \(A\odot K=Z\) | same as 3 | same as 3 | same as 3 |
| 7 | \(Z=-1/j=j\) | \(A\oslash K=Z\) | same as 2 | same as 2 | same as 2 |
| 8 | \(Z=-1/j=j\) | \(A\odot K=Z\) | same as 1 | same as 1 | same as 1 |

**Conclusion on the number of equations.** Eight formal target labels produce only **four distinct extraction equations**:
\[
\begin{aligned}
&\text{direct, }z=j, &&\text{direct, }z=-j,\\
&\text{inverse, }z=j, &&\text{inverse, }z=-j.
\end{aligned}
\]
This is the extraction counterpart of the S_00022 result: for each fixed operator equation, four formal targets collapse to two distinct inverse parameters, hence to two distinct extraction equations. The multiplicity comes from \(1/j=-j\), not from two preimages of the same target.

---

## 6. KMR Forms of the Extracted Value

The reciprocal terms in (28.4) and (28.7) can be written in KMR form via tunneling. For any admissible \(U\),
\[
\frac1U=1\odot U\oslash1.
\]
Also the extraction operator of S_00011 is
\[
\mathcal E_A(F)=\left(F\oslash A^{-1}\right)^{-1}
=\frac1F-\frac1A.
\]

### Direct family

From (28.4),
\[
X=\mathcal E_A(F)-z-\frac1{C+z}.
\]
In KMR form,
\[
\boxed{
X=
\left(F\oslash A^{-1}\right)^{-1}
-z
-\left(1\odot(C+z)\oslash1\right).
}
\tag{28.9}
\]
Equivalently, expanding all reciprocal terms,
\[
\boxed{
X=
\left(1\odot F\oslash1\right)
-\left(1\odot(C+z)\oslash1\right)
-\left(1\odot A\oslash1\right)
-z.
}
\tag{28.10}
\]
If \(F=A\odot b\), then \(\mathcal E_A(F)=b\), so
\[
X=b-z-\left(1\odot(C+z)\oslash1\right).
\]

### Inverse family

From (28.7),
\[
X=-\mathcal E_A(F)+\frac1{C-z}-z.
\]
In KMR form,
\[
\boxed{
X=
-\left(F\oslash A^{-1}\right)^{-1}
+\left(1\odot(C-z)\oslash1\right)
-z.
}
\tag{28.11}
\]
If \(F=A\oslash b\), then \(\mathcal E_A(F)=-b\), and
\[
X=b+\left(1\odot(C-z)\oslash1\right)-z.
\]

---

## 7. Gauge Defect \(C\) and Estimation of \(D\)

We call \(C\) the **gauge defect** (unit defect, calibration defect). It is a complex residual, not a chain element. In the canonical algebra \(D=1\), one has \(C=0\). For the generalized atom of S_00023,
\[
F_D^+(A,b)=\frac{A}{D+Ab},
\qquad
F_D^-(A,b)=\frac{A}{D-Ab},
\]
a nonzero \(C\) measures the departure from \(D=1\).

### 7.1 Direct-like plus atom

Let \(F=F_D^+(A,b)=A/(D+Ab)\). Substitute \(X=b\) into the direct extraction equation (28.3). With \(Y=A\odot b=A/(1+Ab)\), one has
\[
C_z^+(D)
=
F\odot\left(-(Y\odot z)^{-1}\right)-z.
\]
A direct calculation gives
\[
\boxed{
C_z^+(D)=\frac{A}{D-1-zA}-z.
}
\tag{28.12}
\]
Solving for \(D\),
\[
\boxed{
\widehat D_+(z)=1+zA+\frac{A}{C+z}.
}
\tag{28.13}
\]
At \(C=0\), using \(1/z=-z\),
\[
\widehat D_+(z)=1+zA-Az=1.
\]

### 7.2 Inverse-like minus atom

Let \(F=F_D^-(A,b)=A/(D-Ab)\). Using the dual extraction equation (28.6) with \(X=b\),
\[
\boxed{
C_z^-(D)=\frac{A}{D-1+zA}+z.
}
\tag{28.14}
\]
Hence
\[
\boxed{
\widehat D_-(z)=1-zA+\frac{A}{C-z}.
}
\tag{28.15}
\]
At \(C=0\), again \(\widehat D_-(z)=1\).

Thus \(C\) is an estimator of the gauge scalar \(D\): the canonical value \(D=1\) corresponds exactly to \(C=0\), while \(D\neq1\) produces a nonzero complex defect. For real \(D\), the imaginary parts of the two branch estimates must be mutually consistent; using both \(z=j\) and \(z=-j\) gives a symmetrized estimate.

---

## 8. Numerical Example

Let
\[
A=3,\qquad b=1,\qquad z=j.
\]

### 8.1 Canonical case \(D=1\)

Then
\[
F=A\odot b=3\odot1=\frac{3}{1+3}=\frac34.
\]
With \(C=0\), formula (28.5) gives
\[
X=b-\frac1{0+j}-j
=1-\frac1j-j
=1-(-j)-j=1.
\]
Thus
\[
\boxed{X=1=b.}
\]
Verification:
\[
(A\odot X)\odot j
=(3\odot1)\odot j
=\frac34\odot j
=\frac{3}{4+3j}
=\frac{12-9j}{25}.
\]
Its reciprocal is
\[
\left(\frac{12-9j}{25}\right)^{-1}
=\frac{25}{12-9j}
=\frac43+j.
\]
Therefore
\[
F\odot\left(-\left(\frac43+j\right)\right)
=
\frac34\odot\left(-\frac43-j\right)
=
\frac{3/4}{1+(3/4)(-4/3-j)}
=
\frac{3/4}{-3j/4}
=
-\frac1j
=j.
\]
Hence
\[
j-j=0=C.
\]
The canonical defect vanishes.

### 8.2 Noncanonical gauge \(D=2\)

Take the plus generalized atom
\[
F=F_2^+(3,1)=\frac{3}{2+3}=\frac35.
\]
Using (28.12) with \(z=j\),
\[
C=\frac{3}{2-1-3j}-j
=\frac{3}{1-3j}-j
=\frac{3(1+3j)}{10}-j
=\frac{3+9j}{10}-j
=0.3-0.1j.
\]
Thus
\[
\boxed{C=0.3-0.1j\neq0.}
\]
The estimate (28.13) gives
\[
\widehat D
=1+3j+\frac{3}{0.3-0.1j+j}
=1+3j+\frac{3}{0.3+0.9j}.
\]
Since
\[
\frac{3}{0.3+0.9j}
=
\frac{3}{0.3(1+3j)}
=
\frac{10}{1+3j}
=
1-3j,
\]
we obtain
\[
\widehat D=1+3j+1-3j=2.
\]
So the defect \(C=0.3-0.1j\) correctly estimates \(D=2\).

Finally, formula (28.4) recovers
\[
X=\frac1F-\frac1{C+j}-\frac1A-j
=\frac53-\frac1{0.3+0.9j}-\frac13-j.
\]
Because
\[
\frac1{0.3+0.9j}=\frac13-j,
\]
we get
\[
X=\frac53-\left(\frac13-j\right)-\frac13-j=1=b.
\]
Thus even for \(D\neq1\), the defect \(C\) allows both the extraction of \(b\) and the estimation of \(D\).

---

## 9. Conclusion

1. The imaginary target \(z=\pm j\) is a unit-modulus tunneling probe: because \(1/z=-z\), the reciprocal operation coincides with a branch switch on \(\{\pm j\}\).
2. The imaginary-anchor extraction identities (28.1)–(28.2) are the direct analogues of the tunneling identity of S_00011.
3. The general extraction equations (28.3) and (28.6) recover the unknown element exactly at \(C=0\).
4. All eight formal cases of S_00022 collapse pairwise to **four distinct extraction equations**: two direct-type and two inverse-type.
5. The complex residual \(C\) is the **gauge defect** (unit defect). It is zero precisely in the canonical case \(D=1\) and estimates the gauge scalar \(D\) of the generalized atom \(A/(D\pm Ab)\) via (28.13) and (28.15).
6. When \(D\neq1\), the canonical operators \(\odot,\oslash\) lose their group and tunneling properties; the defect \(C\) is the correct object for detecting and estimating this departure.

---