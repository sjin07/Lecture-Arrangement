# Network Flow

We can separate the problem into two:
- **Maximum flow**: the maximum amount of flow passing from source to sink
- **Minimum Cut**: the smallest total weight to disconnect the source from the sink

## Flow Network

Capacity constraint:

$$
\forall{u, v\in V},f(u,v)\le c(u,v)
$$

Skew Symmetry:

$$
\forall{u,v\in V},f(u,v)=-f(v,u)
$$

Flow conservation:

$$
\forall{u\in V-\{s,t\}},\sum_{v\in V}{f(u,v)=0}
$$

**For multiple sources or sinks, creating supersource and supersink**

## Residual Network

Residual capacity of edge $(u, v)$ is:

$$
c_f(u,v)=c(u,v)-f(u,v)
$$

Residual network with only positive residual capacity

With simple path from source to sink on the residual network called augmenting path $p$

We can increase the flow min residual capacity of path $p$ on edge of $p$

## Cut of Flow Network

For maximum flow, any cut is same and equal to the maximum flow of the network $|f|$

Minimum cut is $|f|=c(S,T)$ , the capacity of cut becomes equal to the maximum flow
## Ford-Fulkerson Method

Find augment flow $f$ along $p$, increase the flow

Finding augmented path: $O(E)$
Edge update $O(V)$
- Totally $O(E)$

Increasing flow by one,
$O(Ef^\ast)$

## Edmons-Karp Algorithm

The augmenting path p is the shortest path from s to t in the residual network (treating all edge weights as 1)

Runs in time $O(VE^2)$

Finding all augmenting path: $O(VE)$

Max $O(E)$ iteration, because each iteration it cuts out the one edge at least

**Bipartite matching**: use super source and sink to find maximum flow
