# Floyd-Warshall Algorithm

Finding all shortest path between all pairs, dijkstra takes:
- **Binary heap**: $O(V^2\lg{V}+EV\lg{V})$ → worst case $O(V^3\lg{V})$
- **Fibonacci heap**: $O(EV + V^2\log{V})$ → worst case $O(V^3)$

## Method

For intermediate vertex $1,\dots, k$,

$$
\boxed{dist[i][j] = \min(dist[i][j],\ dist[i][k]+dist[k][j])}
$$

To find the path, we use `next_hop` array additionally

`next_hop` is first initialized with:

$$
p_{i,j}=\left\{ \begin{array}{ll} \emptyset & if\quad i = j \\ j & \text{if there is an edge from }i\;to\;j \\ \emptyset & otherwise \end{array} \right.
$$

With `next_hop` array, to update if we find a shorter path, update it the next node $p_{i,j} = p_{i, k}$ to pass through $k$

To find the cheaper path go through vertex $k$

```Python
def floyd_warshall(graph):
    n = len(graph)
    dist = [row[:] for row in graph]

    for k in range(n):          # Intermediate vertex
        for i in range(n):      # Starting vertex
            for j in range(n):  # Destination vertex
                dist[i][j] = min(
                    dist[i][j],
                    dist[i][k] + dist[k][j]
                    next_hop[i][j] = next_hop[i][k]
                )

    return dist
```

If `prev_hop` is initialized with:

$$
p_{i,j} = \left\{ \begin{array}{ll} \emptyset & if\; i=j \\ i & \text{if there is an edge from i to j} \\ \emptyset & \mathrm{otherwise} \end{array} \right.
$$

```Python
def floyd_warshall(graph):
    n = len(graph)
    dist = [row[:] for row in graph]

    for k in range(n):          # Intermediate vertex
        for i in range(n):      # Starting vertex
            for j in range(n):  # Destination vertex
                dist[i][j] = min(
                    dist[i][j],
                    dist[i][k] + dist[k][j]
                    prev_hop[i][j] = k
                )

    return dist
```

Here, $p_{i,j} = p_{k, j}$ when passing through $k$ is cheaper

### Find Connectivity

To find connectivity (transitive closure), we can do it with boolean operation

```Python
for k in range(n):
	for i in range(n):
		for j in range(n):
			tc[i][j] = tc[i][j] || (tc[i][k] && tc[k][j])
```
