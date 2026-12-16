# Disjoint Sets

Use tree to handle the parent-child relation

Both `find-set` and `union-set`, must minimize the height of tree

The height of tree gets taller iff the trees are equal in height

## Worst Case Scenario

Always same height of trees are attached

Nodes are binomial coefficient

$$
\sum_{k=0}^{h}{\binom{h}{k}}=2^h=n
$$

The number of percolation becomes

$$
\sum_{k=0}^{h}{k\binom{h}{k}}=h2^{h-1}
$$

The average depth is:

$$
\frac{h2^{h-1}}{2^h}=\frac{h}{2}=\frac{\lg{n}}{2}
$$

The worst case, $\Theta(\lg{n})$

## Best Case Scenario

All elements points same parent

Height is 1. $\Theta(1)$

Thus, time complexity is $O(\lg{n})$

Can be applied on creating maze
