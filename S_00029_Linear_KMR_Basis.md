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

# 29. Linear KMR Basis: Two-Tick Slot-Alternating Iterator for Increment and Decrement
**Author**: Sergei Terikhov  
**Date**: 18.12.2026

## 29.1. Abstract

In the preceding sections, arithmetic operations were expressed through compositions of KMR operators (S_00010), and the relational basis was formulated in terms of chains and iterators (S_00020). This section fixes the minimal structure that generates the **uniform linear basis** — the increment $x \mapsto x+1$ and its inverse decrement — as a **regular two-tick cycle with slot alternation**.

It is shown that:

- no single-slot KMR atom shifts zero, so the increment cannot be realized by one atom;
- alternating the role of the variable between the left (base) and right (modulator) slots removes the barrier $f(0)=0$;
- the full two-tick cycle $T(x)=1\oslash(x\odot1)$ is identically equal to $x+1$ on the domain $x\neq -1$;
- $n$-fold repetition of the cycle gives $x+n$, while the atomic chain has the sawtooth profile $n$ and $n/(n+1)$.

This structure requires no external inversion $(\cdot)^{-1}$ and has no singularity at zero when started from $x_0=0$.

In §29.6a, the sign–operator combinations are fully classified, including the sign-pull identities
$$-(x\odot K)=(-x)\oslash K,\qquad -(x\oslash K)=(-x)\odot K,$$
and the **KMR negative-unit atom** $M=1\oslash(1\oslash(1\odot1))$ is introduced with the formula label **(29.NU)**.

In §29.7, it is shown that the two-tick structure is consistent with the **primacy of division** (S_00025): the first tick forms the relation $\frac{x}{1+x}$, while the second tick performs the meta-level “decompression” into a new integer. The sawtooth series $0,0,1,\frac12,2,\frac23,3,\dots$ turns out to be a more adequate foundation for the linear basis than the classical Stern–Brocot tree, and the necessity of two ticks is interpreted as the cost of motion in a curved (fractional-linear) space.

---

## 29.2. Introduction: Why One Slot Is Not Enough

The KMR operators are defined as

$$A\odot K=\frac{A}{1+KA},\qquad A\oslash K=\frac{A}{1-KA}.$$

If the variable $x$ always occupies the **left slot** (the base slot), then for every $K$

$$0\odot K=0,\qquad 0\oslash K=0.$$

Consequently, any composition of such atoms leaves zero fixed:

$$f(0)=0 \quad\Longrightarrow\quad (f\circ g)(0)=0.$$

Therefore, a **single-slot KMR chain cannot realize $0\mapsto1$** and, more generally, cannot generate a uniform increment starting from zero.

This agrees with the fixed-point theorem (S_00010, §10.2.2): $A\odot X=X\Rightarrow X=0$. A linear shift requires leaving the single-slot algebra.

---

## 29.3. Two-Tick Cycle with Slot Alternation

The KMR operation is non-commutative and has two non-commutative slots: the **base** (left) and the **modulator** (right). Alternating the role of $x$ between these slots removes the restriction $f(0)=0$.

Define the **full cycle** $T$ as the composition of two atoms:

$$T(x)=1\oslash\bigl(x\odot1\bigr).$$

### 29.3.1. First Tick: Direct Atom

$$y=x\odot1=\frac{x}{1+x}.$$

Here $x$ is in the left base slot. At $x=0$ we obtain $y=0$, so the first tick still does not shift zero.

### 29.3.2. Second Tick: Inverse Atom with the Variable in the Right Slot

The result $y$ moves into the **right modulator slot** with unit base:

$$z=1\oslash y=\frac{1}{1-y}=\frac{1}{1-\frac{x}{1+x}}=\frac{1}{\frac{1}{1+x}}=x+1.$$

Thus,

$$\boxed{T(x)=1\oslash(x\odot1)=x+1,\qquad x\neq -1.}$$

The key point is that **the variable changes slots**. In the first tick it was the base; in the second tick it is the modulator. This is precisely what removes the barrier $f(0)=0$.

### 29.3.3. Domain of Definition

The first tick requires $1+x\neq0$, that is, $x\neq-1$. The second tick requires $1-y\neq0$. But

$$1-y=\frac{1}{1+x},$$

so for $x\neq-1$ the second tick is also defined. The singularity $y=1$ is impossible for finite $x$: the equation $\frac{x}{1+x}=1$ has no solutions.

Hence $T(x)=x+1$ on $\mathbb{R}\setminus\{-1\}$. When started from $x_0=0$, the singularity is never encountered.

---

## 29.4. Regular Chain and Its Growth

### 29.4.1. Iteration of the Full Cycle

Since $T(x)=x+1$, $n$-fold repetition of the cycle gives

$$T^{\circ n}(x)=x+n,$$

as long as the trajectory does not hit $-1$. For the start $x_0=0$:

$$0\xrightarrow{T}1\xrightarrow{T}2\xrightarrow{T}3\to\cdots$$

In expanded notation:

$$T^{\circ n}(x)=\underbrace{1\oslash\bigl((1\oslash(\cdots(1\oslash}_{n\text{ times}}(x\odot1))\odot1\cdots))\odot1\bigr)=x+n.$$

### 29.4.2. Atomic Chain

If each atom is considered separately, the chain has the form

$$
a_0=x,\qquad a_{k+1}=\begin{cases}a_k\odot1, & k\\text{even},
\\\\1\oslash a_k, & k\\text{odd}.\end{cases}
$$

Then for $m=0,1,2,\dots$

$$a_{2m}=x+m,\qquad a_{2m+1}=\frac{x+m}{x+m+1}.$$

For $x=0$:

$$0,\ 0,\ 1,\ \frac12,\ 2,\ \frac23,\ 3,\ \frac34,\ 4,\dots$$

Every **even** node is an exact integer $n$; every **odd** node is the canonical fraction $n/(n+1)$, a “compressed spring” that transfers the system to the next integer level. Growth over full cycles is strictly linear: $+1$ per cycle.

### 29.4.3. Correspondence Table

| Level | Formula | Value at $x=0$ |
| :--- | :--- | :--- |
| Full cycle $T$ | $1\oslash(x\odot1)$ | $x+1$ |
| $n$ cycles | $T^{\circ n}(x)$ | $x+n$ |
| Even atomic node | $a_{2m}$ | $m$ |
| Odd atomic node | $a_{2m+1}$ | $m/(m+1)$ |

---

## 29.5. Relation to the Inverse Coordinate and the Relational Basis

In S_00020 it is shown that the single-slot direct flow $x\odot t$ is linearized by the inverse coordinate

$$\alpha(x)=\frac1x,\qquad \alpha(x\odot t)=\alpha(x)+t.$$

However, this flow leaves zero fixed and does not generate the shift $0\mapsto1$.

The two-tick cycle $T$ acts **outside the single-slot inverse picture**. Its linearity $T^{\circ n}(x)=x+n$ is achieved not through linearity in the coordinate $u=1/x$, but through the **exact cancellation** of two nonlinear atoms:

$$1\oslash(x\odot1)=x+1.$$

This is an algebraic identity, not an asymptotic relation.

Thus the linear basis in KMR algebra has a **two-level nature**:

1. **Single-slot flow** $x\odot t$ — a homogeneous chain, linear in $u=1/x$, but with zero fixed.
2. **Two-tick slot-alternating cycle** $T$ — a heterogeneous (mixed) chain, linear in $x$, which is represented by a chain of atoms (it may also be regarded as a composite atom).

This continues the iterator paradigm of S_00020: the basis is not a point and not a single atom, but a **regular chain** that generates the space of steps.

---

## 29.6. Decrement

The inverse cycle is obtained by replacing the signs of the parameters in the same two-tick structure:

$$T_-(x)=(-1)\oslash\bigl(x\odot(-1)\bigr).$$

Verification:

$$x\odot(-1)=\frac{x}{1-x},$$

$$(-1)\oslash\frac{x}{1-x}=\frac{-1}{1-(-1)\cdot\frac{x}{1-x}}=\frac{-1}{1+\frac{x}{1-x}}=\frac{-1}{\frac{1}{1-x}}=-(1-x)=x-1.$$

That is,

$$\boxed{T_-(x)=(-1)\oslash\bigl(x\odot(-1)\bigr)=x-1}$$

on the domain where the intermediate denominators are nonzero.

Important: simply replacing $\odot$ by $\oslash$ without changing the parameter signs gives the reflection $1-x$, not the decrement. The decrement requires the consistent replacement $1\mapsto -1$ in both slots.

## 29.6a. Reflection and the Complete Classification of Sign–Operator Combinations

### 29.6a.1. Reflection as a By-Product of a Naive Operator Swap

A naive swap of the two operations with unit base does **not** produce the decrement. Instead,

$$1\odot(x\oslash1)=1\odot\frac{x}{1-x}=\frac{1}{1+\frac{x}{1-x}}=1-x.$$

Thus

$$\boxed{1\odot(x\oslash1)=1-x\neq x-1.}$$

This is an **involution** (reflection about $1/2$), not a translation by $-1$. The involution property means that applying the same transformation twice returns the original point:

$$R(x)=1-x,\qquad R(R(x))=x.$$

The reflection changes the sign of the increment and reverses orientation, whereas the decrement $x-1$ preserves orientation. Therefore, swapping $\odot$ and $\oslash$ at unit base is insufficient for the decrement; it produces a different element of the Möbius group.

The correct decrement requires a consistent replacement $1\mapsto -1$ in both slots:

$$(-1)\oslash\bigl(x\odot(-1)\bigr)=x-1,$$

or, equivalently via duality $A\oslash K=A\odot(-K)$,

$$(-1)\odot\bigl((-x)\odot1\bigr)=x-1.$$

Without a literal negative unit, the decrement is written through the KMR representation of the negative unit

$$M=1\oslash\bigl(1\oslash(1\odot1)\bigr),$$

as

$$\boxed{M\oslash\bigl(x\odot M\bigr)=x-1.}$$

### 29.6a.2. Summary of the Three Distinct Operations

| Expression | Result | Nature |
| :--- | :--- | :--- |
| $1\oslash(x\odot1)$ | $x+1$ | Increment (translation by $+1$) |
| $1\odot(x\oslash1)$ | $1-x$ | Reflection about $1/2$ (involution: applying twice returns the input) |
| $(-1)\oslash\bigl(x\odot(-1)\bigr)$ | $x-1$ | Decrement (translation by $-1$) |

The three operations are algebraically distinct elements of the Möbius group. The reflection is not a translation: it has a fixed point $x=1/2$, whereas the increment and decrement have no fixed points in $\mathbb{R}$.

### 29.6a.3. Closing the Sign–Operator Combinations

For completeness, consider the remaining combinations with unit and negative-unit outer bases. The inner atom may be $x\odot1$ or $x\oslash1$; a unary minus before the inner atom is absorbed by duality:

$$-(x\oslash1)=(-x)\odot1.$$

The two combinations of immediate interest are

$$(-1)\oslash(x\oslash1)=\frac{-1}{1+\frac{x}{1-x}}=-(1-x)=x-1,$$

so this **is** a decrement, and

$$1\odot\bigl(-(x\oslash1)\bigr)=\frac{1}{1-\frac{x}{1-x}}=\frac{1-x}{1-2x},$$

so this is **not** a decrement. By duality $A\odot(-K)=A\oslash K$, the latter equals $1\oslash(x\oslash1)$.

The relevant combinations are collected in the table below.

| Expression | Value | Is decrement? | Domain |
| :--- | :--- | :--- | :--- |
| $1\oslash(x\odot1)$ | $x+1$ | no, increment | $x\neq -1$ |
| $1\odot(x\oslash1)$ | $1-x$ | no, reflection | $x\neq 1$ |
| $(-1)\oslash(x\oslash1)$ | $x-1$ | **yes** | $x\neq 1$ |
| $1\odot\bigl(-(x\oslash1)\bigr)$ | $\dfrac{1-x}{1-2x}$ | no | $x\neq 1,\ x\neq \tfrac12$ |
| $(-1)\odot(x\odot1)$ | $-x-1$ | no, negative increment | $x\neq -1$ |

Thus the decrement is obtained specifically by the negative-unit inverse outer atom with the inverse inner atom,

$$\boxed{(-1)\oslash(x\oslash1)=x-1,}$$

or equivalently, using duality and $-(x\oslash1)=(-x)\odot1$,

$$\boxed{(-1)\odot\bigl((-x)\odot1\bigr)=x-1.}$$

The expression $1\odot\bigl(-(x\oslash1)\bigr)$ must not be confused with the decrement: it is a Möbius transformation with a pole at $x=1/2$.

### 29.6a.4. The KMR Negative-Unit Atom

The negative unit used above has a KMR-only representation:

$$\boxed{M:=1\oslash\bigl(1\oslash(1\odot1)\bigr)=-1.} \qquad \text{(29.NU)}$$

We name this object the **KMR negative-unit atom**. For future references it is convenient to use the symbol $M$ and the formula label **(29.NU)**. With this atom, the decrement takes the KMR-only form

$$\boxed{T_-(x)=M\oslash(x\odot M)=x-1,}$$

and the combination $(-1)\oslash(x\oslash1)$ is written as

$$\boxed{M\oslash(x\oslash1)=x-1.}$$

The atom $M$ is not an external constant: it is assembled from three unit KMR atoms, so its use keeps the construction inside the KMR algebra without a literal negative unit.

### 29.6a.5. Sign-Pull Identities and Classification of Negated Cycles

For every $K$, the sign-pull identities hold:

$$\boxed{-(x\odot K)=(-x)\oslash K,}\qquad \boxed{-(x\oslash K)=(-x)\odot K.}$$

Verification:

$$(-x)\oslash K=\frac{-x}{1-K(-x)}=\frac{-x}{1+Kx}=-(x\odot K),$$

$$(-x)\odot K=\frac{-x}{1+K(-x)}=\frac{-x}{1-Kx}=-(x\oslash K).$$

At $K=1$ we obtain the particular identities

$$-(x\odot1)=(-x)\oslash1,\qquad -(x\oslash1)=(-x)\odot1.$$

By the scaling property we also have

$$-(A\odot K)=(-A)\odot(-K),\qquad -(A\oslash K)=(-A)\oslash(-K).$$

With these identities the classification of negated cycles becomes transparent.

**Negating the outer direct atom gives the decrement:**

$$-(1\odot(x\oslash1))=(-1)\odot\bigl(-(x\oslash1)\bigr)=(-1)\odot\bigl((-x)\odot1\bigr)=x-1.$$

Direct check: $1\odot(x\oslash1)=1-x$, hence $-(1\odot(x\oslash1))=x-1$. That is,

$$\boxed{-(1\odot(x\oslash1))=x-1}$$
is a decrement.

**Negating the outer inverse atom gives the reflection about $-1/2$:**

$$-(1\oslash(x\odot1))=(-1)\oslash\bigl(-(x\odot1)\bigr)=(-1)\oslash\bigl((-x)\oslash1\bigr)=-x-1.$$

Direct check: $1\oslash(x\odot1)=x+1$, hence $-(1\oslash(x\odot1))=-x-1$. This is an involution

$$R_{-1/2}(x)=-x-1,\qquad R_{-1/2}(R_{-1/2}(x))=x,$$

that is, a reflection about $-1/2$ (applying it twice returns the input), not a decrement.

Summary of negations:

| Expression | Result | Type |
| :--- | :--- | :--- |
| $1\oslash(x\odot1)$ | $x+1$ | increment |
| $1\odot(x\oslash1)$ | $1-x$ | reflection about $1/2$ |
| $-(1\odot(x\oslash1))$ | $x-1$ | decrement |
| $-(1\oslash(x\odot1))$ | $-x-1$ | reflection about $-1/2$ |
| $(-1)\oslash(x\oslash1)$ | $x-1$ | decrement |
| $1\odot\bigl(-(x\oslash1)\bigr)$ | $\dfrac{1-x}{1-2x}$ | not a decrement |

Thus the sign-pull identities allow one to show uniformly that $-(1\odot(x\oslash1))=x-1$ is a decrement, while $-(1\oslash(x\odot1))=-x-1$ is a reflection about $-1/2$.

---

## 29.7. Primacy of Division, the Sawtooth Series, and Curved Space

### 29.7.1. Primacy of Division (Relation to S_00025)

In S_00025 it is shown that in the order of signature availability the division/relation $\frac{x}{1-x}$ comes first, while the linear shift $\sigma$ (increment $+1$) appears only at the next meta-level through the external negation $\nu(S)\notin S$. In the signature $\Sigma_3^+=\{0^*, e, 1, \partial, /\}$ the division operation is already available, while $\sigma$ is absent.

The two-tick cycle $T=1\oslash(x\odot1)$ is consistent with this hierarchy:

- **First tick** $x\odot1=\frac{x}{1+x}$ is the relation (division) that fixes the boundary of the current level.
- **Second tick** $1\oslash y$ is the act of “decompressing” the relation into a new integer, corresponding to the meta-level transition $\nu(S)\notin S$.

Thus S_00025 gives the **hierarchy of availability** (why division comes before the step), while S_00029 gives the **dynamic realization** of this hierarchy: each tick first forms the relation and then decompresses it into a new integer.

### 29.7.2. The Sawtooth Series as a Foundation Instead of the Stern–Brocot Tree

The series

$$0,\ 0,\ 1,\ \frac12,\ 2,\ \frac23,\ 3,\ \frac34,\ 4,\dots$$

shows the growth of the linear basis directly: each full cycle adds exactly $+1$, while the intermediate fractions $n/(n+1)$ are “compressed springs” between the levels.

The classical Stern–Brocot tree (built by the mediant $\frac{a+c}{b+d}$) enumerates the same rational numbers, but:

- it requires an external computer applying the mediant;
- it grows from $\frac{0}{1}$ and $\frac{1}{0}$, requiring the symbolic infinity $\frac{1}{0}$;
- it shows the uniform growth of integer levels less well: the path to $n$ in the tree has a length depending on the binary expansion of $n$, not a linear one.

In the two-tick KMR interpretation:

- no external computer is needed: each node is a trajectory of two elementary ticks;
- the infinity $\frac{1}{0}$ is not needed: the transition to a new level is local and without singularities;
- growth over full cycles is strictly linear: $+1$ per cycle, independent of $n$.

Therefore the sawtooth series is a more adequate foundation for the linear basis than the Stern–Brocot tree: it shows not a combinatorial table but a dynamic process of self-generation of integer levels from relations and boundaries.

### 29.7.3. The Necessity of Two Ticks in Curved Space

In flat Euclidean space, the step $+1$ does not require rescaling: the unit is a global constant, and $x+1$ is a simple addition. Flat space “forgave” the single-slot approach, because it has no local curvature.

In KMR space (fractional-linear operators, Möbius), the unit is a **local horizon**, not a global constant. The number axis is compressed into the interval $[0,1)$; simple repetition of $x\odot1$ gives $\frac12,\frac23,\frac34,\dots$ and never reaches the next integer.

The two-tick cycle is an algorithm of **renormalization** (rescaling) of the unit:

1. The first tick $x\odot1=\frac{n}{n+1}$ measures the position relative to the old horizon $1$, computing the curvilinear remainder $\frac{1}{n+1}$.
2. The second tick $1\oslash y$ redefines this local remainder as a new reference unit, straightening the space at this point and allowing a full step $n\to n+1$.

Thus the necessity of two ticks is the cost of motion in curved space; flat Euclidean space concealed this necessity by allowing a single slot.

### 29.7.4. Reinterpreting the Stern–Brocot Tree

In the light of S_00025 and S_00029, the Stern–Brocot tree ceases to be a static table and becomes the state space of an iterator:

- each node is a trajectory of two non-commutative ticks (compression $\odot$ and decompression $\oslash$);
- a number is determined not by a sum of powers of a base but by the balance of two nonlinear operators;
- infinity on the right boundary is not needed: the tree grows from within through the meta-level transition.

This opens the way to a relational number system and to arithmetic in systems where direct addition is absent or expensive.

---

## 29.8. Conclusion

1. **Single-slot KMR atoms cannot generate an increment from zero** because of the invariant $f(0)=0$.
2. **The two-tick cycle with slot alternation**
   $$T(x)=1\oslash(x\odot1)$$
   is identically equal to $x+1$ on $\mathbb{R}\setminus\{-1\}$.
3. **$n$-fold repetition of the cycle** gives $x+n$; the atomic chain has the sawtooth profile $a_{2m}=x+m$, $a_{2m+1}=(x+m)/(x+m+1)$.
4. **There is no singularity at zero** when started from $x_0=0$; no external inversion $(\cdot)^{-1}$ is required — inversion arises as an internal resonance between $\odot$ and $\oslash$ when the slot changes.
5. **The decrement** is realized by the symmetric cycle
   $$T_-(x)=(-1)\oslash\bigl(x\odot(-1)\bigr)=x-1.$$
6. **The complete sign–operator classification** (§29.6a) shows that a naive operator swap gives the reflection $1-x$, not the decrement; the sign-pull identities $-(x\odot K)=(-x)\oslash K$, $-(x\oslash K)=(-x)\odot K$ uniformly explain that $-(1\odot(x\oslash1))=x-1$ is a decrement, while $-(1\oslash(x\odot1))=-x-1$ is a reflection about $-1/2$.
7. **The KMR negative-unit atom** $M=1\oslash(1\oslash(1\odot1))$ (formula **(29.NU)**) allows the decrement to be written without a literal negative unit: $T_-(x)=M\oslash(x\odot M)=x-1$.
8. This result fixes the **regular linear basis** of KMR algebra as a two-tick iterator, complementing the single-slot flow of S_00020 and the arithmetic compositions of S_00010.
9. **The primacy of division** (S_00025) is consistent with the two-tick structure: the first tick forms the relation, the second tick performs the meta-level decompression into an integer. The sawtooth series $0,0,1,\frac12,2,\frac23,3,\dots$ is a more adequate foundation for the linear basis than the Stern–Brocot tree, because it shows uniform growth $+1$ per cycle, does not require an external computer, and does not require symbolic infinity.
10. **The necessity of two ticks** is the cost of motion in curved (fractional-linear) space; flat Euclidean space concealed this necessity by allowing a single slot. The two-tick cycle is an algorithm of renormalization of the unit, straightening the space at the current point.

---

## 29.9. Summary of Formulas

| Object | Formula |
| :--- | :--- |
| Direct atom | $A\odot K=\dfrac{A}{1+KA}$ |
| Inverse atom | $A\oslash K=\dfrac{A}{1-KA}$ |
| Sign-pull ($\odot$) | $-(x\odot K)=(-x)\oslash K$ |
| Sign-pull ($\oslash$) | $-(x\oslash K)=(-x)\odot K$ |
| First tick of the cycle | $x\odot1=\dfrac{x}{1+x}$ |
| Second tick of the cycle | $1\oslash y=\dfrac{1}{1-y}$ |
| Full increment cycle | $T(x)=1\oslash(x\odot1)=x+1$ |
| $n$ cycles | $T^{\circ n}(x)=x+n$ |
| Even atomic node | $a_{2m}=x+m$ |
| Odd atomic node | $a_{2m+1}=\dfrac{x+m}{x+m+1}$ |
| Full decrement cycle | $T_-(x)=(-1)\oslash\bigl(x\odot(-1)\bigr)=x-1$ |
| Alternative decrement | $-(1\odot(x\oslash1))=x-1$ |
| Negated inverse cycle | $-(1\oslash(x\odot1))=-x-1$ (reflection about $-1/2$) |
| KMR negative-unit atom | $M=1\oslash\bigl(1\oslash(1\odot1)\bigr)=-1$ **(29.NU)** |
| Decrement via $M$ | $T_-(x)=M\oslash\bigl(x\odot M\bigr)=x-1$ |
| Reflection | $R(x)=1\odot(x\oslash1)=1-x$ |
| Domain of $T$ | $x\neq -1$ |
| Singularity when starting from $0$ | absent |

---

## 29.10. References

- S_00010 — Arithmetic Operations via KMR Transformations (arithmetic compositions, parameter extraction).
- S_00020 — Relational KMR Basis: Chain Algebra and the Iterator Paradigm (chains, inverse coordinate, iterator paradigm).
- S_00025 — Primacy of Division (hierarchy of signature availability, external negation $\nu(S)\notin S$).
