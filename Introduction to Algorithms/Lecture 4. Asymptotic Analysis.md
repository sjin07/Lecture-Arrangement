Suppose there are two algorithms, we have to determine which one is better and which one is worse

We could implement both algorithms and run them both on fixed dataset
- Expensive and error prone

We analyze those with mathematical methods

# Asymptotic Analysis

We will always analyze algorithms with respect to one or more variables

We analyze the algorithms in a machine independent way

Examples with multiple variables:
- Multiplying a $k\times m$ and an $m\times n$  matrix
- Dealing with sparse matrices of size $n\times n$ with $m$ non-zero entries

## Counting Instructions

If a time complexity of an algorithm $f(n)$ is proportionally bigger than $g(n)$, we can use $M$ times faster computer to make those algorithms executed in same time regardless how large of $n$ is

## Weak Ordering

Two functions $f\sim g$ are equivalent if

$$
\lim_{n\to\infty}\frac{f(n)}{g(n)}=c,\qquad \text{where, }0\lt c\lt \infty
$$

Two functions $f\lt g$ if

$$
\lim_{n\to\infty}\frac{f(n)}{g(n)}=0
$$

For $f(n)\sim g(n)$, it is always possible to improve the performance of one function over the other by purchasing a faster computer

For $f(n)\lt g(n)$, you can never purchase a computer fast enough so that the second function always runs in less time than the first

## $\Theta$-notation (theta)

A function $f(n)=\Theta(g(n))$ if there exists positive constants $n_0, c_1, c_2$ such that

$$
0\le c_1g(n)\le f(n)\le c_2g(n),\qquad \forall n\ge n_0
$$

Here, $f(n)$ has a rate of growth equal to $g(n)$

$f(n)$ belongs to $\Theta(g(n))$

$g(n)$ is an **asymptotically tight bound** for $f(n)$

$f(n) = \Theta(n^{k})$ if $f(n)$ is a polynomial function of degree $k$

## $O$-Notation (big-oh)

A function $f(n)=O(g(n))$ if there exists positive constant $c$ and $n_0$ such that

$$
\forall n\ge n_0,\quad 0\le f(n)\le cg(n)
$$

$g(n)$ is an **asymptotically upper bound** for $f(n)$

$f(n) = \Theta(g(n))\Longrightarrow f(n)=O(g(n))$

$O$ is suitable to bound the worse-case running time

## $\Omega$- Notation (omega)

A function $f(n)=\Omega(g(n))$ if there exist positive constants $c,n_0$ such that

$$
\forall n\ge n_0,\quad 0\le cg(n)\le f(n)
$$

$g(n)$ is an **asymptotically lower bound** for $f(n)$

$f(n)=\Theta(g(n))\Longrightarrow f(n)=\Omega(g(n))$

$\Omega$ is suitable to bound the best-case running time

$f(n)=\Theta(g(n))\Longleftrightarrow f(n)=O(g(n))\wedge f(n)=\Omega(g(n))$

## Asymptotic Notation in Equations or Inequalities

In general, asymptotic notations appeared in equations are interpreted as some anonymous function is an element of corresponding set of functions

*e.g.* $2n^2 + 3n + 1 = 2n^2 + \Theta(n)$

## $o$-Notation (little-oh)

A function $f(n)=o(g(n))$, if there exists a positive constant $n_0$ such that

$$
\forall c>0,\forall n\gt n_0\;,\quad 0\le f(n)\lt cg(n)
$$

Here, $g(n)$ is an upper bound of $f(n)$ that is not asymptotically tight

## $\omega$-Notation (little-omega)

A function $f(n)=\omega(g(n))$, if there exists a positive constant $n_0$ such that 

$$
\forall c>0,\exists n_0>0, \forall n > n_0,\qquad0\le cg(n)\lt f(n)
$$

Here, $g(n)$ is a lower bound of $f(n)$ that is not asymptotically tight

## Properties

**Transitivity**
- $f(n)=\Theta(g(n)), g(n)=\Theta(h(n))\Longrightarrow f(n)=\Theta(h(n))$
- This is true for all asymptotic notations

**Reflexivity**
- $f(n)=\Theta(f(n))$
- This is true for only $O, \Omega, \Theta$

**Symmetry**
- $f(n)=\Theta(g(n))\Longleftrightarrow g(n)=\Theta(f(n))$

**Transpose Symmetry**
- $f(n)=O(g(n))\Longleftrightarrow g(n)=\Omega(f(n))$
- $f(n)=o(g(n))\Longleftrightarrow g(n)=\omega(f(n))$

## Notations Defined with Limit

For eventually nonnegative $f$ and eventually positive $g$, assume the limit $L=\lim_{n\to\infty} f(n)/g(n)$ exists, allowing $+\infty$.

$$
\begin{aligned}
f(n)=o(g(n))&\iff L=0, \\
f(n)=O(g(n))&\iff L<\infty, \\
f(n)=\Theta(g(n))&\iff 0<L<\infty, \\
f(n)=\Omega(g(n))&\iff L>0, \\
f(n)=\omega(g(n))&\iff L=\infty.
\end{aligned}
$$

## Common Classes

$$
\begin{array}{ll}
\Theta(1) & \text{constant}\\
\Theta(\lg n) & \text{logarithmic}\\
\Theta(n) & \text{linear}\\
\Theta(n\lg n) & \text{linearithmic}\\
\Theta(n^2) & \text{quadratic}\\
\Theta(n^3) & \text{cubic}\\
2^n,\ e^n,\ 4^n,\ \ldots & \text{exponential}
\end{array}
$$
