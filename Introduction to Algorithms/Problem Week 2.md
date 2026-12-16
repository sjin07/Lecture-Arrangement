# Polynomial Series

$$
\sum_{k=0}^{n}k^d\simeq \frac{n^{d+1}}{d+1}
$$

For drawing $\sum_{k=0}^{n}k^d$ and $y=x^d$, we can see the error between those bounded:

$$
\frac{n^d}{2}\le \sum_{k=0}^{n}k^d-\frac{n^{d+1}}{d+1}\lt n^d\ll n^{d+1}
$$

![The excess of the sum of squares over its integral for n equal to ten](figures/week-02-sum-integral-error.svg)

$$
\sum_{k=0}^{10} k^2-\int_0^{10}x^2\,dx=385-\frac{1000}{3}=\frac{155}{3}
$$

The relative error tends to zero. Equivalently, the ratio of the integral to the sum tends to one.

$$
\lim_{n\to\infty}\frac{\dfrac{n^{d+1}}{d+1}}{\displaystyle\sum_{k=0}^n k^d}=1
$$

Algorithm is scalable:
- Time complexity is linearly or slowly increased where the data size is increased

# Train Rearrangement

Trains arrive at (a), move onto the siding at (b), and leave through (c). Only the most recent train on the siding can leave next.

![A siding works as a stack and changes arrival order 3, 2, 1, 4 into exit order 1, 2, 3, 4](figures/week-02-train-rearrangement.svg)

## Solution

1. An arrival order is sortable exactly when it avoids the pattern **2, 3, 1**
2. The number of sortable arrival orders is the **Catalan number**

$$
C_n=\frac{1}{n+1}\binom{2n}{n}
$$

2, 4, 3, 5, 7, 6, 1 -> two stacks can not sort the array
