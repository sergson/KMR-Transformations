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
a_0 = x, \qquad a_{k+1} = \begin{cases} 
a_k \odot 1, & k \text{ even}, \\ 
1 \oslash a_k, & k \text{ odd}. 
\end{cases}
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

## 29.5. Relation to the Abel Coordinate and the Relational Basis

In S_00020 it is shown that the single-slot direct flow $x\odot t$ is linearized by the Abel coordinate

$$\alpha(x)=\frac1x,\qquad \alpha(x\odot t)=\alpha(x)+t.$$

However, this flow leaves zero fixed and does not generate the shift $0\mapsto1$.

The two-tick cycle $T$ acts **outside** the single-slot Abel picture. Its linearity $T^{\circ n}(x)=x+n$ is achieved not through linearity in the coordinate $u=1/x$, but through the **exact cancellation** of two nonlinear atoms:

$$1\oslash(x\odot1)=x+1.$$

This is an algebraic identity, not an asymptotic relation.

Thus the linear basis in KMR algebra has a **two-level nature**:

1. **Single-slot flow** $x\odot t$ — a homogeneous chain, linear in $u=1/x$, but with zero fixed.
2. **Two-tick slot-alternating cycle** $T$ — a heterogeneous (mixed) chain, linear in $x$, but not reducible to one atom.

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

## 29.6a. Reflection as a By-Product of Naive Operator Swap

A naive swap of the two operations with unit base does **not** produce the decrement. Instead,

$$1\odot(x\oslash1)=1\odot\frac{x}{1-x}=\frac{1}{1+\frac{x}{1-x}}=1-x.$$

Thus

$$\boxed{1\odot(x\oslash1)=1-x\neq x-1.}$$

This is an **involution** (reflection about $1/2$), not a translation by $-1$:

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

### 29.6a.1. Summary of the Three Distinct Operations

| Expression | Result | Nature |
| :--- | :--- | :--- |
| $1\oslash(x\odot1)$ | $x+1$ | Increment (translation by $+1$) |
| $1\odot(x\oslash1)$ | $1-x$ | Reflection about $1/2$ (involution) |
| $(-1)\oslash\bigl(x\odot(-1)\bigr)$ | $x-1$ | Decrement (translation by $-1$) |

The three operations are algebraically distinct elements of the Möbius group. The reflection is not a translation: it has a fixed point $x=1/2$, whereas the increment and decrement have no fixed points in $\mathbb{R}$.

### 29.6a.2. KMR-Only Form Without Literal Negative Unit

Using $M=1\oslash\bigl(1\oslash(1\odot1)\bigr)$,

$$\boxed{T_-(x)=M\oslash\bigl(x\odot M\bigr)=x-1,}$$

with the reflection expressed in KMR-only form as

$$\boxed{R(x)=1\odot(x\oslash1)=1-x.}$$

---

## 29.7. Conclusion

1. **Single-slot KMR atoms cannot generate an increment from zero** because of the invariant $f(0)=0$.
2. **The two-tick cycle with slot alternation**
   $$T(x)=1\oslash(x\odot1)$$
   is identically equal to $x+1$ on $\mathbb{R}\setminus\{-1\}$.
3. **$n$-fold repetition of the cycle** gives $x+n$; the atomic chain has the sawtooth profile $a_{2m}=x+m$, $a_{2m+1}=(x+m)/(x+m+1)$.
4. **There is no singularity at zero** when started from $x_0=0$; no external inversion $(\cdot)^{-1}$ is required — inversion arises as an internal resonance between $\odot$ and $\oslash$ when the slot changes.
5. **The decrement** is realized by the symmetric cycle
   $$T_-(x)=(-1)\oslash\bigl(x\odot(-1)\bigr)=x-1.$$
6. This result fixes the **regular linear basis** of KMR algebra as a two-tick iterator, complementing the single-slot flow of S_00020 and the arithmetic compositions of S_00010.

---

## 29.8. Summary of Formulas

| Object | Formula |
| :--- | :--- |
| Direct atom | $A\odot K=\dfrac{A}{1+KA}$ |
| Inverse atom | $A\oslash K=\dfrac{A}{1-KA}$ |
| First tick of the cycle | $x\odot1=\dfrac{x}{1+x}$ |
| Second tick of the cycle | $1\oslash y=\dfrac{1}{1-y}$ |
| Full increment cycle | $T(x)=1\oslash(x\odot1)=x+1$ |
| $n$ cycles | $T^{\circ n}(x)=x+n$ |
| Even atomic node | $a_{2m}=x+m$ |
| Odd atomic node | $a_{2m+1}=\dfrac{x+m}{x+m+1}$ |
| Full decrement cycle | $T_-(x)=(-1)\oslash\bigl(x\odot(-1)\bigr)=x-1$ |
| Domain of $T$ | $x\neq -1$ |
| Singularity when starting from $0$ | absent |

---

## 29.9. References

- S_00010 — Arithmetic Operations via KMR Transformations (arithmetic compositions, parameter extraction).
- S_00020 — Relational KMR Basis: Chain Algebra and the Iterator Paradigm (chains, Abel coordinate, iterator paradigm).
