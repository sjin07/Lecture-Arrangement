# Naive Binary Heap

A non-empty binary tree is a min-heap if:
- The key associated with the root is less than or equal to the keys of either of its subtrees
- Both of the sub-trees are also binary min-heaps

There is no other relation between the elements in the two subtrees

## Operations

There are three operations:
- **Top**: Seek the top object
- **Pop**: Delete the top object
- **Push**: Insert a new object

**Top**: $\Theta(1)$

**Pop**: 
1. Delete the top element
2. To fill up deleted element, promote from the minimum value of sub-tree
3. Recursively fill up deleted element if deleted element was not leaf node
- $O(\log n)$

**Push**:
1. Push the element at the leaf
2. Recursively compare the element with its parent, if the element is smaller than swap the element and its parent
3. If parent is smaller than the element or element itself now is root, the recursion stops
- $O(\log n)$

In **Push**, the inserted element floats up is called **percolation**

# Perfect Binary Trees and Complete Binary Trees

## Perfect Binary Trees

A perfect binary tree of height $h$ is a binary tree where
- All leaf nodes have the same depth $h$
- All other nodes are full

Recursive definition:
- A binary tree of height $h=0$ is perfect
- A binary tree with height $h\gt 0$ is a perfect if both sub-trees are perfect binary trees of height $h-1$

A number of nodes of a perfect binary tree of height $h$ is $n=2^{h+1}-1$

## Complete Binary Trees

A complete binary tree filled at each depth from left to right

This order is identical of a breadth-first traversal

The height of a complete binary tree with $n$ nodes is $h=\left\lfloor \lg n \right\rfloor$

# Binary Heap with Complete Binary Tree

**Top** operation is same as naive binary heap

**Push**
1. We push the node with complete binary tree insertion order
2. It percolates up with swapping with the parent, the resulting tree is also a complete binary tree

**Pop**
1. We exchange the top node and the last inserted node, and delete the last node
2. It is swapped downward with minimum value of its subtrees, the resulting tree is also a complete binary tree

## Implementation: Array

We can store a complete binary tree using an array:
- If we associate an index starting at 1, and each entry gets an index for the breadth-first traversal order,
- The parent of node is $k/2$
- The children are at $2k$ and $2k + 1$

The next empty node location is $posn = count + 1$, where we maintain the number of elements of the tree as $count$
- We can push the new element at $posn$, percolate up

The last node location is $count$,
- We can pop the top element with exchange index $1$ and $count$, delete the element of index $count$

## Runtime Analysis

## Push

For the worst case (inserting an object less than the root), the runtime is $\Theta(\lg n)$

For the best case (inserting the largest object), the runtime is $\Theta(1)$

For the average,
- if the percolation stops at the height $k$, it is $\frac{2^k}{n}$ likely, the number of percolation is $h-k$

For a perfect tree of height $h$ with $n=2^{h+1}-1$ nodes,

$$
\begin{aligned}
\frac{1}{n}\sum_{k=0}^{h}(h-k)2^k&=\frac{2^{h+1}-h-2}{n} \\
&=\frac{n-h-1}{n}=\Theta(1).
\end{aligned}
$$

## Remove

An arbitrary removal, we must search all entries -> $O(n)$

A removal of the largest object, we must search all leaf entries -> $O(n/2) = O(n)$

---

$$
\begin{array}{lcc}
\text{Operation} & \text{Average} & \text{Worst case}\\ \hline
\text{Search} & O(n) & O(n)\\
\text{Push} & O(1) & O(\lg n)\\
\text{Pop} & O(\lg n) & O(\lg n)\\
\text{Remove} & O(n) & O(n)
\end{array}
$$

---

We can do change the comparison for less to greater, we can make a binary max heaps.
