# Dijkstra's Algorithm

Finds the shortest paths from one starting vertex in a graph with non-negative edge weights

## Methods

Set the starting vertex's distance to `0` and every other distance to `inf`

Pick the vertex with the smallest tentative distance among we've not finalized. Its distance is now final

For each outgoing edge, add its weight to the distance we just finalized. If that gives a shorter route to the neighbor, update the neighbor's distance and record the parent. This update is called **relaxation**

Repeat until every reachable vertex is finalized. If we need only one destination, stop as soon as we finalize it

The parent table gives a rooted parental tree

## Time Complexity

#### Without Priority Queue

Finding next closest vertex to the source gives $\Theta(V)$

It gives $O(V^2)$

#### With Priority Queue

Iterate for $V$ times, each time finding the closest vertex
This takes $O(V\ln{V})$

For visiting each edge, it takes $\ln{V}$ to update it
This takes $O(E\ln{V})$

So, total runtime is $O(V\ln{V}) + O(E\ln{V}) = O(E\ln{V})$

#### With fibonacci heap

Pop is $O(\ln{V})$, inserting and moving key is $\Theta(1)$

So the runtime reduces to $O(E+V\ln{V})$

# A\* Algorithm

Ranking each candidate node $n$ using

$$
f(n)=g(n)+h(n)
$$

- $g(n)$ is the cost of the best path to $n$ found so far
- $h(n)$ is heuristic, an estimate of the remaining cost from $n$ to the goal
- $f(n)$ is estimated total cost of a path through $n$

If heuristic is **admissible** (it estimates at most the true remaining cost and is zero at the goal), the search guarantees optimal

Run in polynomial time if

$$
|h(u,v)-d(u,v)|=O(\ln{d(u,v)})
$$

- Doubling the length of optimal solution only increases the error by a constant
