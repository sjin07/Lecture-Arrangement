# Pipeline

Choose the height $m$ of a horizontal pipeline to minimize the combined vertical distances from $N$ fields at $(x_i,y_i)$.

## Solution

$y = m$, which $m$ is median

Total pipeline length is

$$
L(m)=\sum_{i=1}^{N}{|y_i-m|}
$$

### Proof of correctness

Suppose the y-coordinates are sorted:

$$
y_1\le y_2\le\cdots\le y_N.
$$

Pair the smallest coordinate with the largest, the second smallest with the second largest, and so on.

For each pair, by the triangle inequality,

$$
|y_i-m|+|y_{N-i+1}-m|
\ge y_{N-i+1}-y_i.
$$

Equality holds whenever

$$
y_i\le m\le y_{N-i+1}.
$$

If $N$ is odd, choosing $m=y_{(N+1)/2}$ minimizes every pair's contribution and makes the remaining middle term zero.

If $N$ is even, any $m\in[y_{N/2},y_{N/2+1}]$ minimizes every pair's contribution simultaneously.

So the time complexity becomes $O(N)$ with median of medians algorithm

# A fire station

Place a station anywhere on a weighted tree, including inside an edge, to minimize the distance to the most distant building.

## Solution

Find the midpoint of the tree diameter

The optimal location is the midpoint of the longest path in the tree

Start DFS from any building $S$ and find the farthest building $A$

Start DFS from $A$ and find the farthest building $B$, recording each node's parent and distance from $A$

The path from $A$ to $B$ is a diameter with length $D = d(A,B)$

Place a firestation at the mid point of that path

### Proof of correctness

#### Lower bound

Let $A$ and $B$ be diameter endpoints and $M$ be their midpoint

For any possible station location $X$, by the triangle inequality,

$$
d(A,X)+d(X,B)\ge D
$$

Therefore,

$$
\max{(d(A,X), d(X,B))}\ge \frac{D}{2}
$$

No station location can achieve a maximum distance smaller than $D/2$

#### Optimality

Suppose some building $C$ satisfies

$$
d(C, M)\gt \frac{D}{2}
$$

Since the graph is a tree, the path from $C$ to at least one of $A$ or $B$ must pass through $M$. Consequently,

$$
\max(d(C,A),d(C,B))=d(C,M)+\frac{D}{2}\gt D
$$

This contradicts the definition of diameter, thus every building is within distance $D/2$ of M, achieving the lower bound

In tree, simple path between two nodes is unique.

If $C$ does not passes through $M$ to $A$ or $B$. Then we can travel from $A$ to $C$, and then from $C$ to $B$ without visiting $M$. This implies another path between $A$ and $B$ that avoids $M$, contradicting the unique-path property

The total time complexity is $O(N)$
