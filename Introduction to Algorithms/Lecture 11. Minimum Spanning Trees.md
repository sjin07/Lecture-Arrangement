# Spanning Tree

Given a connected graph with $|V| = n$ vertices, a spanning tree is connecting all vertices with $n-1$ edges

Not necessarily unique

## Minimum Spanning Tree

Minimum costs of spanning tree (cost = $\sum{W_e}$)

For unweighted graph, all spanning tree has minimum weight $|V|-1$

# Prim's Algorithm

## Prove

Start at any vertex, let $S$ be a set of reached vertices and $F$ is the set of chosen edges

At each step, prim's algorithm adds a lightest edge from $S$ to $V\setminus S$ and adds its new endpoint to $S$

Suppose prim's choosing an edge $e$

Let $T$ be a minimum spanning tree containing $F$, $T$ already contains $e$, it also contains $F\cup\{e\}$
- Proved

Otherwise, adding $e$ to $T$ creates a cycle. The path in $T$ between the endpoint of $e$ starts in $S$ and ends outside $S$, so it contains an edge $f$ that also crosses the cut $(S,V\setminus S)$. Every edge in $F$ lies entirely inside $S$, removing $f$ preserves $F$. Thus $T' = T+e-f$ is a spanning tree contains $F\cup\{e\}$. Since prim's chose a lightest crossing edge, $w(e)\le w(f)$

$$
w(T')=w(T)+w(e)-w(f)\le w(T)
$$

$T$ already has minimum weight, $T'$ is also a minimum spanning tree.

## Methods

Start from any vertex

Look at the edges with one edpoint inside the tree and one outside it. Choose the edge with the smallest weight. If there is a tie, choose any of tied edges.

Add that edge and its outside endpoint to the tree. Repeat every vertex is included.

## With Data Structure

`adj[u]`: pairs `(neighbor, weight)` for every edge incident to `u`
Indexed min-heap: one entry per vertex outside the tree, ordered by its connection cost
`parent[v]`: the vertext in the tree that gives `v` its current cheapest connection
`in_tree[v]`: whether `v` has already been added

Set the start vertex's priority to `0` and every other priority to `inf`

```Pascal
prim(adj, start):
	parent[v] = none for every vertex v
	in_tree[v] = false for every vertex v

	heap = indexed min-heap with priority infty for every vertex
	heap.decrease_key(start, 0)

	while heap is not empty:
		u = heap.extract_min()
		in_tree[u] = true

		for (v, weight) in adj[u]:
			if not in_tree[v] and weight < heap.priority(v):
				parent[v] = u
				heap.decrease_key(v, weight)

	return the edges (parent[v], v) for all v except start
```

### Time Complexity

#### Without using min heap

Iterate takes $O(V)$ for selection, for $O(V^2)$

Check all neighbors takes $O(E)$
Apply up to $E$ key decreases: $O(1)$, for $O(E)$ total

Totally $O(V^2 + E) = O(V^2)$

#### With using min heap

Iterate takes $O(\log{V})$ for selection, for $O(V\log{V})$

Check all neighbors takes $O(E)$
Apply up to $E$ key decreases: pos update $O(1)$ and sift up $O(\log{V})$, for $O(E\log{V})$

Totally $O((V+E)\log{V})$

# Kruskal's Algorithm

## Methods

Sort the edges and add edges from the minimum

Start with each vertex in its own connected group

Go through the sorted edges, if an edge joins two different groups, add it into the tree and merge those group. If both endpoints are already in the same group, skip the edge.

Stop when we've added $V-1$ edges.

### Complexity Analysis

#### Without Union Find

Use DFS or BFS to determine the cycle $O(V)$

The runtime will be $O(E\log{E}) + O(E\cdot V) = O(EV)$
- sorting plus determine cycle

#### With Union Find

Use union-find algorithm, processing each edge takes $O(\alpha(V))$
Without optimality: union-find algorithm take up to $O(\log{V})$

Processing up to E edges: $O(E\log(V))$

The runtime will be $O(E\log{E})+O(E\log{V})=O(E\log{V})$
