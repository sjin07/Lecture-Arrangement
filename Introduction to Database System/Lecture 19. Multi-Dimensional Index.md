# Spatial Data

Data types such as points, lines and polygons

**Nearest neighbor queries**: find the nearest objects

**Range queries**: dealing with spatial regions

# Multi-Dimensional Indexing

## K-D tree: space partitioning

Each level of K-D tree partitions the space into two

In each node, choose one dimension for partitioning, cycling through the dimensions

![A k-d tree uses alternating x and y comparisons to split a set of six points.](figures/19-kd-partitions.svg)

*Reference — [OpenDSA on k-d trees](https://opendsa-server.cs.vt.edu/ODSA/Books/CS3/html/KDtree.html)*

### Nearest Neighbor

1. Insert stack for overlapping range
2. Pop stack
	1. if it is leaf node, check the range
	2. else, insert stack for overlapping range
3. Repeat the step 2, until finding nearest point

## Quadtrees

Each non-leaf node divides its region into four equal sized quadrants

**Octtree**: 3D version

## R-Trees

N-dimensional extension of B+ Trees

The **bounding box** of node is a minimum sized rectangle that contains all rectangles or polygons

Bounding boxes of children of a node are allowed to overlap

### Nearest Neighbor Query

1. Start with range $r=\infty$
2. Put the stack within the range
3. Pop the stack, and insert all of its children in stack
4. For leaf node A, update $r=\min(\|A_1-q\|_2,\dots,\|A_a-q\|_2)$ for euclidean distance
5. If optimal distance to bounding box exceeds $r$, prune

### Splitting

For inserting the instances, if it exceeds the limit, the node should be split

Two goal to partitioning:
- **No overlap, large MBB**: large dead space
- **Allow overlap, small MBB**: have to search many MBBs

# High Dimensional Nearest Neighbor Search

**Curse of dimensionality**: if dimension is too big, pruning area becomes very small in R-Tree, data partitioning methods suffer from large overlaps
- Ball-tree (hypersphere) reduces overhead of distance computations in high dimensionality, but still suffers from large overlaps

Large overlaps → brute force scan like

## LLM and Vector DB

LLMs are context-limited → need external knowledge

**RAG system** (Retrieval Augmented Generation)
1. For user query, find the relevant document with Vector DB
2. extract information from the selected documents
3. generate the output with user query + relevant information

**Approximate Nearest Neighbor** (ANN):
- Provides near-accurate results
- trade-off between performance and accuracy
- For ML, vector embedding contains noise, thus not need to be exact

**Proximity Graph**: if distance less than threshold, connect

## Sparse Neighborhood Graph

Using proximity graph, focus on greedy search on graph

If current node is best among its neighbors, choose the current node

### Navigable Small World

Add a few long-range shortcuts on SNG

## Hierarchical Navigable-Small World (HSNW)

Multiple level version of Sparse Neighborhood Graph

Each level, if the current node is the best among its neighbors, choose the current node

Go to next level starting with current node

## DiskANN

### Robust Prune

$$
\boxed{\alpha\cdot d(p^*,p')\leq d(p,p')}
$$

- $\alpha = 1$, weight is small, thus many vertices get removed
- $\alpha > 1$, weight is big, thus fewer vertices get removed

In DiskANN, we do Robust Prune for 2 times, $\alpha = 1$ once and $\alpha = 1.2$ second
- For second iteration the graph has more long-traveling edge

### Product Quantization

Divide high dimensional spaces into several subspaces

Each subspace, there are codebooks, each vector is assigned to specific index

![Four subvectors map to centroid indices 50, 18, 29, and 47 in separate codebooks.](figures/19-product-quantization.svg)

*Reference — [Towards Data Science on product quantization](https://towardsdatascience.com/similarity-search-product-quantization-b2a1a6397701/)*

In DiskANN, PQ remains in DRAM to calculate the distance approximately

### Beam Search

Beam Search has hyperparameters:
- `k`: find k-nearest neighbors
- `q`: query
- `W`: how many neighbors to keep
- `Ls`: the size of queue

#### Method

1. Initialize priority queue, size `Ls`
2. Pick `W` closest nodes from start
3. Add all its neighbors to priority queue
4. Rerank PQ
5. Retain `Ls` size of PQ
6. Repeat 2 ~ 5 until the algorithm converges

When PQ doesn't change, the algorithm stops

In DiskANN, beamsearch is used for graph searching

### Drawbacks

**Computation & IO bottleneck**
- Frequent accesses to neighbor nodes' coordinates

**Memory Usage**
- Vector compressed with PQ and loaded into memory

**Static Nature**
- Expensive to build
- Updates require full graph reconstruction
