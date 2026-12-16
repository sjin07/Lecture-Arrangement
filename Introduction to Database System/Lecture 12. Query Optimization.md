An **evaluation plan** defines exactly what algorithm is used for each operation and how the execution is coordinated

# Cost-Based Query Optimization

It follows these procedure:
1. Generate logically equivalent expressions using **equivalence rules**
2. Choose the cheapest plan based on **estimated cost** (using metadata)

Two relational algebra expressions are **equivalent** if two expressions generate same set of tuples
- replacing expression into equivalent version, using **equivalence rule**

## Filter Pushdown and Cascading Join

**Filter Pushdown**
- The selection filter can be gone downside

$$
\sigma_{\theta}(r\bowtie s)\equiv \sigma_\theta(r)\bowtie s
$$

**Cascading Join**
- When we join multiple relations, we choose the input of join operation be small
- Practically, we use **left-deep join** (completely skewed tree structure) when we join multiple step

---

Finding all equivalent expression and estimate cost is very expensive
- Dynamic programming-like cost-based optimization
- Heuristics-based optimization (filter pushdown, cascading join)

**Interaction of Query Processing Algorithms**
- Choosing the cheapest algorithm for each operation is not the best
- *e.g. Hash join is fastest, if the output of downstream operation is already sorted merge join is faster*

**Dynamic Programming-like Optimization**
- Same sub-expression is not generated multiple times, computed optimal cost only one time

**Heuristic-Based Optimization**
- Left-deep join for cascading join
- Interesting Sort Orders: a sort order to make a later operation cheaper
	- individual operator unit may be suboptimal
- Heuristic Optimizations
	- Early Selection (filter pushdown)
	- Early Projection (projection pushdown)
	- Prioritize Small Results (do operations to yield small output first)

## Statistical Information: Historgrams

DBMS stores histogram on specific attribute of a relation

**Equi-width**: width are same (identical value range of attribute)
**Equi-depth**: break up range such that each range has the same number of tuples
- it has advantages for divide buckets with different range -> each bucket has similar number of tuples

DBMS also store n-most frequent values and their counts too

Histogram and other statistics usually computed based on **random sample** to reduce I/O, statistical may be out of date
