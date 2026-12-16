# Partitioned Quick Sort

## 9-to-1 Proportional Split in Quicksort

Suppose that every pivot divides the array in a $9:1$ ratio, the recurrence relation gives:

$$
T(n)=T(\frac{9n}{10})+T(\frac{n}{10})+cn
$$

Here, $cn$ is the time required for partitioning

For the recursion tree,

After $k$ levels, the size becomes

$$
n(\frac{9}{10})^k
$$

The recursion terminates when the subarray size reaches 1,

$$
n(\frac{9}{10})^k = 1
$$

$$
k=\log_{10/9}n =\frac{\lg n}{\lg(10/9)} =O(\lg n).
$$

Cost of each level takes the total cost at most $cn$

Thus, multiplying the maximum number of levels by the maximum cost per level gives:

$$
\begin{aligned}
T(n)&\leq cn\left(\lceil\log_{10/9}n\rceil+1\right)\\
&=O(n\lg n).
\end{aligned}
$$

## Randomized Quick Sort

Let the element in sorted order be

$$
x_1<x_2<\cdots<x_n.
$$

For each pair $i\lt j$, define

$$
X_{ij}=
\begin{cases}
1 & \text{if }x_i\text{ and }x_j\text{ are compared},\\
0 & \text{otherwise}.
\end{cases}
$$

Since the elements are compared only to the pivot, each pair is compared at most once. The total number of comparisons is

$$
X=\sum_{i=1}^{n-1}\sum_{j=i+1}^{n}X_{ij}.
$$

By linearity of expectation,

$$
E[X]=\sum_{i=1}^{n-1}\sum_{j=i+1}^{n}P(X_{ij}=1).
$$

Consider the set

$$
S_{ij}=\{x_i,x_{i+1},\ldots,x_j\}.
$$

The element $x_i$ and $x_j$ are compared if and only if the first pivot selected from $S_{ij}$ is either $x_i$ or $x_j$, because if the middle one is selected, $x_i$ and $x_j$ are never compared.

Since there are $j-i+1$ equally likely choices,

$$
P(X_{ij}=1)=\frac{2}{j-i+1}.
$$

$$
\begin{aligned}
E[X]
&=\sum_{i=1}^{n-1}\sum_{j=i+1}^{n}
\frac{2}{j-i+1}\\[4pt]
&=\sum_{i=1}^{n-1}\sum_{k=1}^{n-i}
\frac{2}{k+1}\\[4pt]
&\leq \sum_{i=1}^{n-1}\sum_{k=1}^{n}
\frac{2}{k}\\[4pt]
&=2(n-1)\sum_{k=1}^{n}\frac{1}{k}\\[4pt]
&=2(n-1)H_n,
\end{aligned}
$$

Where $H_n$ is the n-th harmonic number,

$$
H_n\leq 1+\ln n=O(\lg n),
$$

$$
E[X]=O(n\lg n).
$$

The running time of quick sort is $O(n+X)$, where $X$ is the total number of comparisons.

Therefore,

$$
\boxed{E[T(n)]=O(n\lg n)}
$$
