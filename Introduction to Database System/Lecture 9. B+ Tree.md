# Indexing

Indexing is used to speed up access to data

**Search key**: A set of attributes used to look up records

**Index file** consists of **index entries** of the form: (search-key, pointer)

![An index entry contains a search key and a pointer](figures/09-index-entry.svg)

- Here, **search key** is a set of attributes
- **Pointer** points to tuple

There are two basic kinds of indices:
- **Ordered indices**: keys are stored in sorted order
	- Good for processing range query
	- It usually takes $lg(n)$ time to address index
- **Hash indices**: search keys are distributed uniformly across "buckets", using hash function
	- Can not process range query
	- It usually takes constant time to address index

## Index Evaluation Metrics

Access types are
- Point query (*i.e. key = value*)
- Range query (*i.e. low < key < high*)

Four basic metrics:
- Access time
- Insertion time
- Deletion time
- Space overhead

## Ordered Indices

In an **ordered index**, keys are stored in sorted way

**Primary index** (clustered index)
- Order of rows (keys) in index is equal to order of rows of the file

![Clustered index on dept_name pointing to the instructor file](figures/09-clustered-index.svg)

**Secondary Index** (non-clustered index)
- Order of rows (keys) in index is not equal to order of rows of the file

![Secondary index on salary pointing to the instructor file](figures/09-secondary-index.svg)

### Dense Index Files

**Dense Index**: index for every search key in the data file

![Dense index on dept_name pointing to the instructor file](figures/09-dense-index.svg)

- In here, if corresponding *Comp. Sci.* or *Finance* repeated in corresponding index order, we also see this as Dense Index

### Sparse Index Files

**Sparse Index**: index only some search-key values

To locate a record with search-key value K,
- Find index record with largest search-key value less than K
- Iterate from the record found

![Sparse index on ID pointing to the instructor file](figures/09-sparse-index.svg)

## Secondary Indices

For example,

![The bucket for salary 80000 points to both Singh and Kim](figures/09-salary-buckets.svg)

Secondary Indices have to be dense to identify unique search-key value

# Multilevel Index

If index does not fit in DRAM, search becomes expensive
-> We use **Multilevel indexing**

For top-level index, it points next level index.
- Usually top-level index is in DRAM

For lower-level index, it points the next level index
- Lower-level index is in Disk
- For the last level index, it stores real data

# B+ Tree Index

**B+ Tree** is a rooted tere satisfying the following properties:
- All paths from root to leaf are of the same length
	- Balanced tree
- Each node that is not a root of a leaf has between $\left\lceil n/2 \right\rceil$ and $n$ children (here, n is the number of entries in page)
- A leaf node has between $\left\lceil (n-1)/2 \right\rceil$ and $n-1$ values
	- Why $n-1$? Because the last pointer points to the next sibiling
- If the root is not a leaf, it has at least 2 children
- If the root is a leaf, it can have between $0$ and $(n-1)$ values

By it's properties, it ensures +50% utilization
## Node Structure

![A B+ tree node alternates pointers and keys and ends with a pointer](figures/09-b-plus-node.svg)

$K_i$ are the search-Key values

$P_i$ are pointers each
- points to children for non-leaf nodes,
- points to records or buckets of records for leaf nodes

For leaf nodes, $P_n$ points to the next sibiling

The search-keys in a node are ordered

$$
K_1<K_2<K_3<\dots<K_{n-1}
$$

### Leaf Nodes in B+ Tree

Pointer $P_i$ points to a record with search-key value $K_i$ for $(0<i<n)$

The search-keys in a node are ordered

$$
K_1<K_2<K_3<\dots<K_{n-1}
$$

$P_n$ points to the next leaf node in search-key order

### Internal Nodes in B+ Tree

Non-leaf nodes from a multi-level sparse index on the leaf nodes

For a non-leaf node,
$P_i$ points to the next child less than $K_i$, greater than $K_{i-1}$

---

For B+ Tree, the height of tree is very shallow

For 50% utilization,
Tree height = $\left\lceil log_{\left\lceil n/2 \right\rceil}(K) \right\rceil$

The B+ tree allows several duplicated values

## Insertion

For inserting Key-Value pair $(K, P)$,
1. Find the leaf node in which the search-key would appear
2. If there is room in the leaf node, insert $(K, P)$ pair
3. Otherwise, split the node and propagate updates to parent nodes

For example,

![Insert 5, 10, 2 and 8. The fourth key splits the leaf and 8 becomes the root](figures/09-first-leaf-split.svg)

- Here, if the node is split, the<span class='blue'> minimum key of the right child </span>is inserted into the parent node

For here,

![The full root has keys 8, 10 and 12 above four linked leaves](figures/09-insert-three.svg)

When we insert 4,

![The new leaf begins with 4 and needs a pointer in an already full root](figures/09-insert-four.svg)

![Promoting the median separator 10 creates two internal nodes and a new root](figures/09-split-root.svg)

- Here, (4, 8, 10, 12) node is split into two -> generates an additional pointer
- Median of 10 becomes the root node

## B+ Tree Deletion

For example,
Here, deleting *Srinivasan* breaks the 50% utilization rule

![Before deleting Srinivasan](figures/09-before-deletion.svg)

So, merging two nodes:

![Merge the last two leaves. Remove the obsolete separator.](figures/09-merge-leaves.svg)

Here, we don't need *Srinivasan* node in second layer, so we delete it too.

Then, we borrow an entry from the super node, the rotation happens

![Rotate through the parent. Gold moves up and Mozart moves down.](figures/09-rotate-separators.svg)

Here, if *Singh* and *Wu* are deleted, borrow *Kim* and insert it in super node

![After removing Singh and Wu, redistribute Kim to the right leaf.](figures/09-redistribute-kim.svg)

Delete *gold* here,
1. Katz, Kim, Mozart are merged into one Node
2. The root node has only one child, so it is deleted and the key is borrowed from its child

![Deleting Gold merges the leaves and reduces the height.](figures/09-collapse-root.svg)

After deletion, if the node has too few entries and its sibling has enough free space, then <span class='blue'>merge siblings</span>
- If it cannot be merged into a sibling, then **redistribute pointers**

## Complexity of Updates

With $K$ entries and maximum fanout of $n$, the worst case of complexity of insert/delete of an entry is $O(log_{\left\lceil n/2 \right\rceil}(K))$
- In practice, number of I/O operations is less

Average node occupancy depends on insertion order
- 2/3rds with random, 1/2 with insertion in sorted order
- In sorted order, the node always split in half, so every node is half utilized
- If a data is given, we can bottom-up construction, make the nodes 100% utilized

## B+ Tree File Organization

Leaf nodes in a B+ Tree file organization store records instead of pointers

To improve space utilization, involve more sibling nodes in redistribution during splits and merges
- To involve both left and right when redistribution, each node having at least $\left\lfloor 2n/3 \right\rfloor$ entries

## Secondary Indexing of B+ Tree

If a secondary index points at the B+ tree file structure, the B+ Tree file structure splits and merges the node frequently -> The secondary index of B+ Tree of pointers must be changed all

We store search key of B+ Tree inside of the secondary index instead of record pointer

## Prefix Compression

We keep just enough characters to distinguish entries in the subtrees
- *e.g. we only store E where distinguish Katz and Einstein*

## Bulk Loading and Bottom-Up build

Inserting entries one-at-a-time to a B+ tree is too expensive

Method 1: sorting and insert them in sorted order
- Much improved IO performance
- Most of leaf nodes become only half full

For predetermined dataset, we construct B+ tree with bottom-up, to ensure 100% utilization

## B-Tree Index File

Non-leaf node contains the pointer to the actual value
