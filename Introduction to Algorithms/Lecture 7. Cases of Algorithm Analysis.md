# Cases of Algorithm Analysis

For analyzing the algorithm,
- Best-case run time: Find the lower bound of the algorithm
- Average-case run time: if we interested in  expected runtime for typical inputs
- Worst-case run time: Find the upper bound of the algorithm

In many cases they are different

## Searching a list linearly

**Best case**: the first element is target
- $O(1)$

**Worst Case**: The last element is the target or target isn't in the list
- $O(n)$

**Average Case**: for assuming there is $1/n$ chance of being in the $i^{th}$ location,

$$
\frac{1}{n}\sum_{i=1}^{n}i=\frac{1}{n}\frac{n(n+1)}{2}=\frac{n+1}{2}=O(n)
$$

For assuming each subsequent element the probability is reduced by $1/2$ of being the element is the target,

$$
\sum_{i=1}^{n}\frac{i}{2^i}\lt \sum_{i=1}^{\infty}\frac{i}{2^i}=2=\Theta(1)
$$

So, the time complexity is $O(1)$

## Number of Comparison of Searching the Maximum Value

The time complexity of the algorithm is $O(n)$, we must to search until the end

For number of comparison,
The best case is once (first element is the largest)
The worst case is $n$ times (the array is in increasing order)

For each index, the probability of a comparison be made is $1/k$, given a sub-list of size $k$ the element is the largest
So,

$$
\ln(n+1)\le\sum_{i=1}^{n}\frac{1}{i}\le \ln n + 1
$$

-> $\Theta(\log(n))$
