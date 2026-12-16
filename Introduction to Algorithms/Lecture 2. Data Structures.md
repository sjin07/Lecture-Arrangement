# Trees

A tree data structure stores information in nodes

For all nodes other than root node, there is one parent node

**Degree** of a node: number of its children

Nodes with degree zero are called **leaf nodes**
- All other nodes are called **internal nodes**

For unordered tree, these trees are equal:

![Swapping the two subtrees at A preserves the unordered tree, with C and D under B and F under E](figures/02-unordered-trees.svg)

- They are different if order is relevant

A path is a sequence of nodes $(a_0, a_1, \dots, a_n)$, where $a_{k+1}$ is a child of $a_k$
- The length of this path is $n$
- $n=$ number of nodes - 1

For each node in a tree, there exists a unique path from the root node to that node
- The length of this path is **depth** of the node

The height of a tree is the maximum depth of any node within the tree
- The height of a tree with one node is 0
- The height of empty tree is -1

If a path exists from node $a$ to node $b$,
- $a$ is an ancestor of $b$
- $b$ is a descendent of $a$

A node is both an ancestor and a descendant of itself
- If *strict* is attached, a node can not be *strict* descendant or ancestor of itself
- The root node is an ancestor of all nodes
