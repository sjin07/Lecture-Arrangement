# Topological Sort

## Prove

**Theorem**: A graph is a DAG if and only if it has a topological sorting

**Lemma 1**: A DAG always has at least one vertex with in-degree zero
### Lemma 1 Proof

If we cannot find a vertex with in-degree zero, there must be a cycle

Start with any vertex and define a list $L=(v)$

Then iterate this loop $|V|$ times:
- Given the list $L$, the first vertex $l_1$ does not have in-degree zero
- Find any vertex $w$ s.t. $(w,l_1)$ is an edge
- Create a new list $L=(w,l_1,\dots, l_k)$

By the pigeon-hole principle, if we visit $n+1$ vertices, at least one vertex must appear twice
- This forms a cycle

We can always find a vertex with in-degree zero

**Lemma 2**: any sub-graph of a DAG is a DAG
### Lemma 2 Proof

If a sub-graph has a cycle, that same cycle must appear in the super-graph

Super-graph is a DAG, so sub-graph doesn't have any cycle

The sub-graph is DAG too

($\Rightarrow$) If $G$ is a DAG, then it has a topological sorting

We proceed by induction on the number of vertices $n$

**Base Case**. if $n=1$, the single vertex trivially forms a topological sorting

**Inductive step**. Assume every DAG with $n-1$ vertices has a topological sorting

Let $G$ be a DAG with $n$ vertices
- Since $G$ is acyclic, there must exist a vertex $v$ with in-degree 0
- Remove $v$ and all its outgoing edges. The remaining graph $G'$ is still a $DAG$ with $n-1$ vertices
- By the induction hypothesis, $G'$ has a topological solting
- Place $v$ at the beginning of this sorting, since $v$ has no incoming edges, the resulting ordering is a valid topological sorting of $G$

($\Leftarrow$) if $G$ has a topological sorting, then it is a DAG

Suppose $G$ has a topological sorting. Let $p(v)$ denote the position of vertex $v$ in this ordering

By definition, for every directed edge $(u, v)\in E$,

$$
p(u)\lt p(v)
$$

Assume for contradiction, that $G$ contains a directed cycle

$$
v_1\to v_2\to \cdots \to v_k \to v_1
$$

Then the topological ordering requires

$$
p(v_1)\lt p(v_2)\lt \cdots \lt p(v_k)\lt p(v_1)
$$

This implies $p(v_1)\lt p(v_1)$, a contradiction

Therefore, $G$ contains no directed cycle and is a DAG. $\square$

## Method

Compute the in-degree of every vertex

Insert all vertices with in-degree 0 into a queue

Initialize `count = 0`

While the queue is non-empty:
- remove a vertex $u$ and increment `count`
- for every outgoing edge $u\to v$, decrement the in-degree of $v$
- if the in-degree of $v$ becomes 0, enqueue it

If `count < V`, the graph contains a cycle

### Finding Critical Time

Finding the **longest weighted path** in a DAG

Let
- $d(v)$ be the duration of task $v$.
- $T(v)$ be the earliest completion time of task $v$.
For each vertex in topological order, calculate

$$
\boxed{T(v)=d(v)+\max_{u\to v}T(u)}
$$

If $v$ has no predecessors, then $T(v)=d(v)$.

We take the **maximum** because a task must wait until **all** its prerequisites have finished.

```Python
def critical_time(G, V, duration):
    indegree = [0] * V
    T = duration.copy()

    for u in range(V):
        for v in G[u]:
            indegree[v] += 1

    queue = deque(u for u in range(V) if indegree[u] == 0)
    count = 0

    while queue:
        u = queue.popleft()
        count += 1

        for v in G[u]:
            T[v] = max(T[v], T[u] + duration[v])

            indegree[v] -= 1
            if indegree[v] == 0:
                queue.append(v)

    if count < V:
        return "Cycle detected"

    return max(T)
```
