# Roots in Cyclic Groups: From Quadratic Residues to Galois Fields

## Quadratic Residues and Nonresidues

Let $p$ be an odd prime and let $g$ be a generator of $Z_{p}^{\star}$, so that every element of $Z_{p}^{\star}$ can be written as a power of $g$, with the exponent taken modulo $p - 1$. Squaring, $(g^{m})^{2} = g^{2m} \equiv a \mod p$, produces exactly the powers of $g$ with an even exponent, i.e. the multiples of $2$ in $\\{ 1, 2, \dots, p - 1 \\}$. There are $(p - 1) / 2$ of them, so exactly half of the elements of $Z_{p}^{\star}$ are obtained this way. These values $a$ are called **quadratic residues**; all the other elements of $Z_{p}^{\star}$ are called **quadratic nonresidues**.

> Why exactly half? Squaring sends two different elements to each quadratic residue: $g^{m}$ and $g^{m + (p - 1) / 2}$ have the same square, because their exponents, once doubled, differ by $p - 1$.

## Euler's Criterion

Euler's Criterion is easy to misunderstand. It does not tell us *what* a quadratic residue is: we already know that. If $g^{k} \equiv a \mod p$, then $a$ is a **quadratic residue** when $k$ is **even**, and a **quadratic nonresidue** when $k$ is **odd**. But suppose we are given $7 \mod 79$, with $79$ prime: how can we tell whether $7$ is a quadratic residue or not, without knowing $k$? We need a computation that settles the question, and this is exactly what Euler's Criterion provides.

Throughout this section, $a \not\equiv 0 \mod p$, i.e. $a$ is an element of $Z_{p}^{\star}$.

### Case 1: Odd Exponent

Consider $g^{k} \equiv a \mod p$. If $k$ is **odd** (so $a$ is a quadratic nonresidue, **even though we don't know it yet**), then $k = 2m + 1$ and

```math
a^{(p - 1) / 2} \equiv (g^{(2m + 1)})^{(p - 1) / 2} = g^{[2m(p - 1) / 2] + [(p - 1) / 2]} = g^{m(p - 1)}g^{(p - 1) / 2} \equiv 1 \cdot g^{(p - 1) / 2} = g^{(p - 1) / 2} \mod p
```

Now, $g^{p - 1} \equiv 1$ is the square of $x = g^{(p - 1) / 2}$, so $x^{2} \equiv 1$, which means

```math
x^{2} - 1 = (x - 1)(x + 1) \equiv 0 \mod p
```

In other words, $p$ divides the product $(x - 1)(x + 1)$. Since $p$ is prime, it must divide at least one of the two factors, so either $x \equiv 1$ or $x \equiv -1 \mod p$. Since the order of $g$ modulo $p$ is $p - 1$, no smaller positive power of $g$ equals $1$, so $x \not\equiv 1$. Hence $g^{(p - 1) / 2} \equiv -1 \mod p$, **and therefore** $a^{(p - 1) / 2} \equiv -1 \mod p$:

```math
a \text{ is a quadratic nonresidue} \implies a^{(p - 1) / 2} \equiv -1 \equiv p - 1 \mod p
```

> The same argument shows that, modulo an odd prime, the only element of order $2$ is $-1$, i.e. $p - 1$: an element of order $2$ satisfies $x^{2} \equiv 1$ and $x \not\equiv 1$. Seen from group theory, a cyclic group has exactly one subgroup for each divisor $d$ of its order, and that subgroup contains exactly $\phi(d)$ elements of order $d$. For $d = 2$ there is $\phi(2) = 1$ such element, namely $-1$.

### Case 2: Even Exponent

If instead $k = 2m$ is **even**, then $a$ is a **quadratic residue**, and

```math
a^{(p - 1) / 2} \equiv (g^{2m})^{(p - 1) / 2} = g^{2m(p - 1) / 2} = g^{m(p - 1)} \equiv 1 \mod p
```

that is,

```math
a \text{ is a quadratic residue} \implies a^{(p - 1) / 2} \equiv 1 \mod p
```

### Putting the Two Cases Together

Every $a$ falls into exactly one of the two cases, and the two results are different, because $1 \not\equiv -1 \mod p$ when $p$ is odd. So each implication can be reversed, and we obtain **Euler's Criterion**:

```math
a^{(p - 1) / 2} \equiv
\begin{cases}
1 \mod p & \iff a \text{ is a quadratic residue} \\
-1 \mod p & \iff a \text{ is a quadratic nonresidue}
\end{cases}
```

<p align="right">□</p>

### Example

Going back to $7 \mod 79$: if $7^{(79 - 1) / 2} \equiv 1 \mod 79$, then $7$ is a **quadratic residue**; if instead $7^{(79 - 1) / 2} \equiv -1 \equiv 78 \mod 79$, then $7$ is a **quadratic nonresidue**. Computing,

```math
7^{(79 - 1) / 2} = 7^{39} \equiv 78 \mod 79
```

so $7$ is a **quadratic nonresidue** modulo $79$.

## Existence and Computation of n-th Roots Modulo a Prime

Euler's Criterion is a common source of confusion: applying it does not give us any root. It only tells us whether the number itself (e.g. the $7$ above) is the square of **something** or not. It tells us neither what that **"something"** is nor whether the number is also a higher power ($`n > 2`$) of some other element. Both questions can be answered by looking, once again, at the exponents.

### Reducing the Problem to the Exponents

As always, we work with a generator $g$, so the number whose $n$-th root we are looking for can be written as $a \equiv g^{y} \mod p$. Its $n$-th root, if it exists, is a power of $g$ too: let's call it $x \equiv g^{t}$. From now on, $x$ always denotes **the root we are looking for** and $t$ **its exponent**. Raising $x$ to the $n$-th power gives $g^{nt}$, so we need

```math
g^{n \cdot t} \equiv g^{y} \mod p
```

In plain words, we need an exponent $t$ that, **multiplied by $n$, gives $`y`$**. With ordinary numbers, we would simply take $t = y / n$. Here, however, the powers of $g$ repeat every $p - 1$ steps (because $`g^{p - 1} \equiv 1`$), so exponents only matter modulo $p - 1 = \phi(p)$. "Dividing $y$ by $`n`$" therefore means finding $t$ such that

```math
n \cdot t \equiv y \mod (p - 1)
```

**When can we divide by $n$ modulo $p - 1$?** Dividing by $n$ means multiplying by $n^{-1}$, the number that, multiplied by $n$, gives $1 \bmod (p - 1)$. This inverse exists if and only if $n$ and $p - 1$ have no common factor, i.e. $\gcd(n, p - 1) = 1$. There is a simple proof of this fact:

> **($`\Rightarrow`$)** Suppose $n \cdot n^{-1} \equiv 1 \mod (p - 1)$. This means $n \cdot n^{-1} = 1 + q \cdot (p - 1)$ for some integer $q$, i.e. $n \cdot n^{-1} - q \cdot (p - 1) = 1$. Any common divisor of $n$ and $p - 1$ divides the left-hand side, hence it divides $1$. So $n$ and $p - 1$ have no common factor: $\gcd(n, p - 1) = 1$.
>
> **($`\Leftarrow`$)** Suppose $\gcd(n, p - 1) = 1$. The Extended Euclidean Algorithm finds two integers $u$ and $v$ such that $n \cdot u + (p - 1) \cdot v = 1$. Reducing modulo $p - 1$, the term $(p - 1) \cdot v$ disappears and we are left with $n \cdot u \equiv 1 \mod (p - 1)$. So $u$ is the inverse of $n$.
>
> <p align="right">□</p>

This is why everything depends on the greatest common divisor of $n$ and $p - 1$, which we call

```math
d = \gcd(n, p - 1)
```

Be careful not to confuse two different things: the **inverse** $n^{-1}$, and the **solutions** of the equation $n \cdot t \equiv y \mod (p - 1)$.

- If $d = 1$, the inverse exists, and for **every** $y$ the equation has exactly one solution: $t \equiv y \cdot n^{-1} \mod (p - 1)$.
- If $d > 1$, the inverse does **not** exist, so we cannot solve the equation by multiplying by $n^{-1}$. Nevertheless, for **some** values of $y$ the equation still has solutions (more than one, in fact), which must be found in a different way (see Case 2 below). For the other values of $y$ it has none.

For example, modulo $6$ the number $2$ has no inverse, since $2 \cdot t \bmod 6$ can only be $0$, $2$ or $4$, never $1$. Still, the equation $2 \cdot t \equiv 4 \mod 6$ has two solutions, $t = 2$ and $t = 5$ (indeed $`2 \cdot 5 = 10 \equiv 4`$), whereas $2 \cdot t \equiv 3 \mod 6$ has none.

**Intuition is misleading here.** It is very natural to reason like this: if $n^{-1}$ does not exist, we cannot divide by $n$, so the equation has no solution and $a$ has no $n$-th root. The example above shows that this is **wrong**: the existence of $n^{-1}$ does not decide, by itself, whether a *specific* equation $n \cdot t \equiv y$ has solutions.

There is a connection, though, and it becomes clear once we notice that **$`n^{-1}`$ is itself the solution of one particular equation of this kind**: the one with $y = 1$, i.e. $n \cdot t \equiv 1 \mod (p - 1)$. So, saying that $n^{-1}$ does not exist only means that the equation with $y = 1$ has no solution; by itself, it says nothing about the other values of $y$.

A table makes the whole picture visible. Multiplying every possible exponent $t = 0, 1, \dots, 5$ by $2$ modulo $6$ gives:

<div align="center">

| $t$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $2 \cdot t \bmod 6$ | $0$ | $2$ | $4$ | $0$ | $2$ | $4$ |

</div>

Only the multiples of $d = 2$ appear ($`0`$, $2$, $`4`$), each exactly $d = 2$ times, while $1$, $3$ and $5$ never appear. Since $1$ is among the missing values, $2^{-1}$ does not exist; since $4$ appears twice, $2 \cdot t \equiv 4$ has two solutions. Compare this with $n = 5$, which is coprime with $6$:

<div align="center">

| $t$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $5 \cdot t \bmod 6$ | $0$ | $5$ | $4$ | $3$ | $2$ | $1$ |

</div>

Here every value appears exactly once: in particular $1$ appears (so $5^{-1} \equiv 5$, since $`5 \cdot 5 = 25 \equiv 1`$), and every equation $5 \cdot t \equiv y$ has exactly one solution.

In short: the existence of $n^{-1}$ (i.e. $`d = 1`$) **guarantees** that the equation has exactly one solution for **every** $y$, but its absence does **not** rule out solutions for a specific $y$. When $d > 1$, the equations whose $y$ is a multiple of $d$ have $d$ solutions each, and all the others have none. Case 2 below proves this in general.

Both $d$ and, when $d = 1$, the inverse $n^{-1}$ are computed by a single run of the **Extended Euclidean Algorithm**. The two cases are examined below.

### Case 1: $\gcd(n, p - 1) = 1$

In this case $n$ has an inverse $n^{-1} \bmod (p - 1)$ (this is exactly what the Extended Euclidean Algorithm returns), and the congruence has the unique solution $t \equiv y \cdot n^{-1} \bmod (p - 1)$. So **the $n$-th root always exists and is unique**:

```math
x \equiv g^{y \cdot n^{-1} \bmod (p - 1)} \mod p
```

But there is more: **we don't even need to know $g$ or $`y`$**. Since $g^{y \cdot n^{-1}} = (g^{y})^{n^{-1}} = a^{n^{-1}}$, the root is simply

```math
x \equiv a^{n^{-1} \bmod (p - 1)} \mod p
```

and indeed, using $a^{p - 1} \equiv 1$ (Fermat's Little Theorem),

```math
x^{n} \equiv a^{n^{-1} \cdot n \bmod (p - 1)} \equiv a^{1} = a \mod p
```

<p align="right">□</p>

This matters in practice: recovering $y$ from $a$ is the **discrete logarithm problem**, which is believed to be hard for large $p$. Here we bypass it entirely.

**Example.** The fifth root of $7$ modulo $79$: $\gcd(5, 78) = 1$ and $5^{-1} \equiv 47 \mod 78$ (since $`5 \cdot 47 = 235 = 3 \cdot 78 + 1`$). Hence $x \equiv 7^{47} \equiv 66 \mod 79$, and one can check that $66^{5} \equiv 7 \mod 79$.

### Case 2: $\gcd(n, p - 1) = d > 1$

Recall what we are looking for: an exponent $t$ such that $n \cdot t \equiv y \mod (p - 1)$, so that $x \equiv g^{t}$ is an $n$-th root of $a \equiv g^{y}$. Now $n$ has no inverse, so we proceed in three steps.

**Step 1: When There Is No Root.** If $n \cdot t \equiv y \mod (p - 1)$, then $n \cdot t = y + q \cdot (p - 1)$ for some integer $q$, i.e.

```math
y = n \cdot t - q \cdot (p - 1)
```

Both $n$ and $p - 1$ are multiples of $d$, so the right-hand side is a multiple of $d$, and $y$ must be one too. Therefore, **if $d \nmid y$, no exponent $t$ works, and $a$ has no $n$-th root** (in the first table above, this is why $1$, $3$ and $5$ never appear).

**Step 2: Finding One Root When $d \mid y$.** If $d \mid y$, then $n$, $y$ and $p - 1$ are all multiples of $d$, so we can divide the equality $n \cdot t = y + q \cdot (p - 1)$ by $d$. This is an ordinary division between integers, with no inverse involved:

```math
\frac{n}{d} \cdot t = \frac{y}{d} + q \cdot \frac{p - 1}{d}
\quad \text{i.e.} \quad
\frac{n}{d} \cdot t \equiv \frac{y}{d} \mod \frac{p - 1}{d}
```

Since $d$ was the **greatest** common divisor, $\frac{n}{d}$ and $\frac{p - 1}{d}$ no longer have any common factor. So we are back in Case 1: $\frac{n}{d}$ has an inverse modulo $\frac{p - 1}{d}$, and the new equation has exactly one solution

```math
t_{0} \equiv \frac{y}{d} \cdot \left(\frac{n}{d}\right)^{-1} \mod \frac{p - 1}{d}
```

Here $t_{0}$ is taken in $\\{ 0, 1, \dots, \frac{p - 1}{d} - 1 \\}$, so it is already one of the exponents $0, 1, \dots, p - 2$ we are working with. But we solved the equation modulo $\frac{p - 1}{d}$, while we need it modulo $p - 1$. To get back there, we turn the congruence back into an equality between integers, for some integer $q'$:

```math
\frac{n}{d} \cdot t_{0} = \frac{y}{d} + q' \cdot \frac{p - 1}{d}
```

> **Why $q'$ and not $q$?** The integer $q$ is not a fixed constant: it is simply the number that makes the equality true for a given $t$, so each $t$ comes with its own $q$. Above, $q$ belonged to a generic solution $t$; now we are writing the equality for the specific value $t_{0}$, so the integer may be different, and we give it a new name to avoid suggesting they are equal. For example, with $n = 2$, $y = 4$, $p - 1 = 6$ (so $`d = 2`$), both $t = 5$ and $t_{0} = 2$ are solutions, but $2 \cdot 5 = 4 + 1 \cdot 6$ (so $`q = 1`$), while $2 \cdot 2 = 4 + 0 \cdot 6$ (so $`q' = 0`$). Its actual value never matters: we only need to know that *some* integer makes the equality true.

and multiply both sides by $d$, which removes all the divisions:

```math
n \cdot t_{0} = y + q' \cdot (p - 1)
\quad \text{i.e.} \quad
n \cdot t_{0} \equiv y \mod (p - 1)
```

So $t_{0}$ solves the original congruence modulo $p - 1$, and therefore

```math
(g^{t_{0}})^{n} = g^{n \cdot t_{0}} \equiv g^{y} = a \mod p
```

Hence $x_{0} \equiv g^{t_{0}}$ is an $n$-th root of $a$.

**Step 3: Why There Are Exactly $d$ Roots.** The exponent $t_{0}$ is unique only modulo $\frac{p - 1}{d}$, whereas the exponents of $g$ matter modulo $p - 1$, a range $d$ times larger. Among the exponents $0, 1, \dots, p - 2$, those congruent to $t_{0}$ modulo $\frac{p - 1}{d}$ are the $d$ numbers

```math
t_{j} = t_{0} + j \cdot \frac{p - 1}{d}, \qquad j = 0, 1, \dots, d - 1
```

Each of them gives a root, because the extra term in the exponent becomes a multiple of $p - 1$:

```math
(g^{t_{j}})^{n} = g^{n \cdot t_{0}} \cdot g^{j \cdot \frac{n}{d} \cdot (p - 1)} \equiv a \cdot 1 = a \mod p
```

These roots are all different, because distinct exponents between $0$ and $p - 2$ give distinct powers of $g$ (its order is $`p - 1`$). Conversely, every exponent that works must satisfy the reduced equation of Step 2, so it is one of the $t_{j}$. Hence **$`a`$ has exactly $d$ distinct $n$-th roots**:

```math
x_{j} \equiv g^{t_{j}} \mod p, \qquad j = 0, 1, \dots, d - 1
```

<p align="right">□</p>

Square roots are the most familiar instance of this case: $p - 1$ is even, so $d = \gcd(2, p - 1) = 2$, and every quadratic residue has exactly two square roots, $x_{0} \equiv g^{t_{0}}$ and $x_{1} \equiv g^{t_{0} + (p - 1)/2} = g^{t_{0}} \cdot g^{(p - 1)/2} \equiv -x_{0}$ (recall from Euler's Criterion that $`g^{(p - 1)/2} \equiv -1`$).

**Example.** The square roots of $a = 4$ modulo $p = 7$. A generator is $g = 3$ (its powers are $`3, 2, 6, 4, 5, 1`$), and $4 \equiv 3^{4}$, so $y = 4$. With $n = 2$ we get $d = \gcd(2, 6) = 2$.

- **Step 1:** $2 \mid 4$, so roots exist.
- **Step 2:** dividing $2 \cdot t \equiv 4 \mod 6$ by $d = 2$ gives $t \equiv 2 \mod 3$, so $t_{0} = 2$.
- **Step 3:** $t_{j} = 2 + 3j$, i.e. $t \in \\{2, 5\\}$. The roots are $x_{0} \equiv 3^{2} \equiv 2$ and $x_{1} \equiv 3^{5} \equiv 5 \equiv -2 \mod 7$.

Indeed, $2^{2} = 4$ and $5^{2} = 25 \equiv 4 \mod 7$.

### Deciding Existence Without Knowing $y$: Generalized Euler's Criterion

Steps 1–3 tell us that

```math
a \text{ has an } n\text{-th root modulo } p \iff d \mid y
```

This is a complete answer, but not a practical one: to check it we need $y$, the exponent such that $a \equiv g^{y}$, and finding $y$ is the discrete logarithm problem. We would like a test that uses **only $`a`$**, exactly as Euler's Criterion does for square roots.

**The idea, borrowed from Euler's Criterion.** For square roots ($`n = 2`$, hence $`d = 2`$) the condition is $2 \mid y$, i.e. $y$ even, and Euler's Criterion checks it by computing $a^{(p - 1) / 2}$. The trick is that raising $a$ to the power $\frac{p - 1}{2}$ multiplies its exponent by $\frac{p - 1}{2}$, and the result is a multiple of $p - 1$ (giving $`1`$) exactly when $y$ is even. For a general $n$, we just replace $2$ with $d$ and compute

```math
a^{(p - 1) / d} \equiv (g^{y})^{(p - 1) / d} = g^{y \cdot \frac{p - 1}{d}} \mod p
```

Recall that, since the order of $g$ is $p - 1$, a power $g^{e}$ equals $1$ **if and only if** $e$ is a multiple of $p - 1$. So we only have to check when $y \cdot \frac{p - 1}{d}$ is a multiple of $p - 1$:

- **If $`d \mid y`$**, write $y = d \cdot m$. Then $y \cdot \frac{p - 1}{d} = m \cdot (p - 1)$, which is a multiple of $p - 1$, so $a^{(p - 1) / d} \equiv (g^{p - 1})^{m} \equiv 1$.
- **If $`d \nmid y`$**, then $\frac{y}{d}$ is not an integer, so $y \cdot \frac{p - 1}{d} = \frac{y}{d} \cdot (p - 1)$ is **not** an integer multiple of $p - 1$, and $a^{(p - 1) / d} \not\equiv 1$.

Putting the two cases together, we get the **Generalized Euler's Criterion**, which only requires computing a power of $a$:

```math
a \text{ has an } n\text{-th root modulo } p \iff a^{(p - 1) / d} \equiv 1 \mod p, \qquad d = \gcd(n, p - 1)
```

<p align="right">□</p>

For $n = 2$ we have $d = 2$, and this is exactly Euler's Criterion. There is one difference, though: when the test fails, Euler's Criterion always gives $-1$, because $-1$ is the only value other than $1$ whose square is $1$. For $d > 2$, a failed test can give several different values, all different from $1$, so the only thing to check is whether the result **equals $`1`$**.

**Example.** Which numbers have a cube root modulo $7$? Here $n = 3$, $p - 1 = 6$, $d = \gcd(3, 6) = 3$ and $\frac{p - 1}{d} = 2$, so $a$ has a cube root if and only if $a^{2} \equiv 1 \mod 7$, i.e. for $a = 1$ and $a = 6$ only. For instance, $2^{2} = 4 \not\equiv 1$, so $2$ has no cube root; note that the failed test gives $4$, not $-1$. Indeed, cubing $1, 2, \dots, 6$ modulo $7$ gives $1, 1, 6, 1, 6, 6$: only $1$ and $6$ appear.

> Unlike Case 1, actually **computing** the roots when $d > 1$ without knowing $y$ requires dedicated algorithms, such as Tonelli–Shanks for square roots or Adleman–Manders–Miller for general $n$.

## n-th Roots in Galois Fields Whose Multiplicative Group Has Prime Order

Case 1 above is the convenient one: every element has exactly one $n$-th root, computable with a single exponentiation. It would be even better if it applied to **every** $n$, which happens when the order of the multiplicative group is itself a prime number. With integers modulo a prime this never happens (except for $`p = 3`$), because $\phi(p) = p - 1$ is even for every odd prime $p$.

Galois fields behave differently. The multiplicative group of the Galois field defined by a prime $p$ and an irreducible polynomial $I(x)$ of degree $k$ has order $p^{k} - 1$. For odd $p$ this number is again even, so the only option is $p = 2$, where the order becomes $2^{k} - 1$. When this number is prime, it is called a **Mersenne prime** $M$.

> Careful: $2^{k} - 1$ can be prime only if $k$ is prime, but a prime $k$ is **not enough**. For example, $2^{11} - 1 = 2047 = 23 \cdot 89$. Mersenne primes are obtained for $k = 2, 3, 5, 7, 13, 17, 19, 31, \dots$

If $M = 2^{k} - 1$ is prime, then $\gcd(n, M) = 1$ for every $n$ that is not a multiple of $M$. Therefore, exactly as in Case 1, **every element $a(x)$ has exactly one $n$-th root, and once again no generator or discrete logarithm is needed**:

```math
r(x) \equiv a(x)^{n^{-1} \bmod M} \mod I(x), \qquad r(x)^{n} \equiv a(x)^{n^{-1} \cdot n \bmod M} \equiv a(x) \mod I(x)
```

where all polynomial coefficients are taken modulo $2$.

<p align="right">□</p>

A few remarks:

- The method actually works whenever $\gcd(n, 2^{k} - 1) = 1$, even if $2^{k} - 1$ is not prime; a Mersenne prime simply guarantees it for **all** $n$ that are not multiples of $M$.
- Since $2^{k} - 1$ is always odd, $\gcd(2, 2^{k} - 1) = 1$: in a Galois field with $2^{k}$ elements, **every element has exactly one square root**, for any $k$.
- When $M$ is prime, every element other than $1$ is a generator of the multiplicative group, because the order of an element must divide $M$, so it can only be $1$ or $M$.
