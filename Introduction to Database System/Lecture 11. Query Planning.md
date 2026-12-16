# Basic Steps in DB Query Planning

1. Parsing and translation
2. Optimization
3. Evaluation

**Parsing and Translation**
- Parser checks syntax, verifies relations
- Translate the query into relational algebra

**Relational Algebra and Optimization**
- A sequence of relational algebra converted into equivalent a binary tree, find the minimum cost -> **query evaluation plan**

**Evaluation**
- The query-execution engine takes a query-evaluation plan, returns answers to the query

## Optimization 

In optimization stage,
1. Generate equivalent queries with a binary tree
2. Predict I/O, select the query-evaluation plan with lowest cost

A single query is transformed into multiple equivalent query-evaluation plans

# Measure of Query Cost

The disk I/O can be divided:
- transfer time: time to transfer one block from disk to memory $T_t$
- seek time: time to seek the block $T_s$

## Selection Operation

### Linear Search

Scan all file blocks in linear, check each record is matched or not

With $b_r$ blocks in the page,

**Cost**
- non-unique attribute: $b_r\cdot T_t + T_s$
- unique attribute: $\frac{1}{2}b_r\cdot T_t + T_s$

Can be applied regradless of
- Selection condition
- Ordering of records
- Availability of index

### B+ Tree Index, equality on key

**Cost**: $(h+1)\cdot (T_t+T_s)$

Since pointers are not sequential, we need to add seek time for each access

## Implementation of Complex Selections

### Conjunction: $\sigma_{\theta_1\wedge \theta_2\wedge\dots\wedge\theta_n}(r)$

**Using one index**
- Select one condition $\theta_i$ that can use the most efficient algorithm (*e.g. B+ Tree*)
- Find tuples with brute force of remaining attributes

**Using intersection of identifiers**
- Use an index for each condition
- Take intersection of record pointers

### Disjunction: $\sigma_{\theta_1\vee\theta_2\vee\cdots\vee\theta_n}(r)$

**Using union of identifiers**
- If all conditions have available indices, take the union of record pointers
- Otherwise, use linear scan (that condition doesn't have index requires full linear scan)

### Negation: $\sigma_{\neg\theta}(r)$
- Usually we use linear scan
- If $\neg\theta$ is very smaller than $\theta$, we find it with index

# External Sort-Merge

For relations that don't fit in memory, do external sort-merge

## Methods

1. Create sorted runs;
	a. Read M blocks and sort them in memory
	b. Write sorted data to run $R_i$, increment $i$
2. Merge Runs
	a. Use N pages for input buffers and 1 page for output buffer
	b. Read the first page of each run into memory
	Repeat:
		1. Select the smallest record across all buffer pages
		2. Write it to the output buffer, flush to disk
		3. Delete the record from its input buffer page, read the next block from that run
	Until all input buffer pages are empty

![One sort pass creates eight one-page runs and three pairwise merge passes produce a sorted file](figures/11-external-sort-merge.svg)

For each run, use increasing counter (moving cursor) and retrieve the elements in increasing order

## External Sort-Merge (Multi-Pass)

If number of runs is more than the memory, multiple merge passes are required.
- If number of runs $N\ge M$, multiple merge passes are required (one for output buffer)

In each pass, merge $M-1$ runs

Each pass needs $2\cdot b_r$ cost, the last pass only need $b_r$ because the output is sent to the parent operator directly.

Let the number of pass is $n$,

$$
2\cdot(n-1)\cdot b_r + b_r
$$

Block transfers
# Join Operation

## Nested-Loop Join

To compute the theta join $r\bowtie_{\theta}s$, for each tuple in r check the condition for every tuple in s.

r is called outer relation and s is the inner relation.

Simple but not efficient.

### Costs

In worst case (memory only hold one block), 
- **Block Transfers**: each tuple has to see $b_s$ blocks in relation $s$ and we must iterate $b_r$ blocks in relation $r$. 
- **Seeks**: we need to seek the relation $s$ from the first to end every time we process $n_r$ tuples. And we have to move the disk head into $s$ and $r$ every time to move $b_r$ blocks in relation $r$. 

Therefore, the cost is:
**block transfers**

$$
n_r\cdot b_s + b_r
$$

**seeks**

$$
n_r + b_r
$$

If the smaller relation fits entirely in memory, 
- **block transfer**: we need to transfer all blocks in relation $s$ costs $b_s$, iterate $b_r$.
- **seek**: we need to move the head from r and s, only 2.

Thus, the cost is:
**block transfers**

$$
b_s + b_r
$$

**seeks**

$$
2
$$

## Block Nested-Loop Join

For each block in relation $r$ and relation $s$, check the condition of tuples of them.

### Costs

In worst case (the memory only can hold 2 blocks):
**Block Transfer**: for each relation $r$ block, $b_s$ transfer; plus read $b_r$ blocks

$$
b_r\cdot b_s + b_r
$$

**Block Seek**: read $r_1$ -> seek to $s_1\sim$ -> read $r_2$ -> seek to $s_1\sim$, ...  

$$
2\cdot b_r
$$

In best case (the memory can hold entire data):
**Block Transfer**:

$$
b_r + b_s
$$

**Block Seek**:

$$
2
$$

## Indexed Nested-Loop Join

Use index lookups for each tuple of relation $r$, to find the tuples in $s$, check the pair $(t_r, t_s)$ satisfies the join condition

### Cost

In worst case, buffer has space for only one page of $r$.
**Block Transfer**:

$$
b_r+n_r\cdot(C+1)
$$

**Block Seek**: each tuple in $r$, we have to seek to relation $s$ page

$$
b_r+n_r\cdot(C+1)
$$

**Index Lookup Cost**: where lndex lookup cost is $C$ for finding one entry,

$$
n_r\cdot C
$$

## Sort-Merge Join

Sort both relations on their join attribute, use two pointer algorithm, search the page

### Cost

**Block Transfer**:

$$
b_r + b_s
$$

**Block Seek**:

$$
0
$$

**Cost of Sorting Relations**: if both relations are already sorted, $K = 0$ (by downstream task)

$$
K
$$

## Hash Join

Insert two relation into hash buckets, compare the condition in bucket-wise
Here, outer table is called **probe input** and inner table is called **build input**

**Block Transfers**: Partitioning takes $2(b_r+b_s)$, probe takes $(b_r+b_s)$

$$
3(b_r + b_s)
$$

**Block Seeks**: partitioning takes read and write to hash table

$$
2(\left\lceil b_r/b_b \right\rceil +\left\lceil b_s/b_b \right\rceil)
$$

## Complex Joins

### Join with conjunction

$$
r\bowtie_{\theta_1\wedge \theta_2\wedge \dots\wedge\theta_n}s
$$

1. Use nested loop or block nested loop
2. Compute the result of one of the simpleset join $r\bowtie_{\theta_i}s$, check the result satisfy the remaining conditions

### Join with disjunction

$$
r\bowtie_{\theta_1\vee \theta_2\vee \dots\vee\theta_n}s
$$

1. Use nested loop or block nested loop
2. Compute the union of the records in individual joins:

$$
(r\bowtie_{\theta_1}s)\cup(r\bowtie_{\theta_2}s)\cup\cdots\cup(r\bowtie_{\theta_n}s)
$$

## Other Operations

**Duplicate Elimination (distinct)**
- Implemented by hashing or sorting
- Hashing: duplicates will come into the same bucket; delete the duplicate in the bucket
- Sorting: duplicates will come adjacent

**Projection**:
- perform projection and apply duplicate elimination

**Set Operations**: can use merge-join after sorting, or variant of hash join

**Outer join**: join followed by addition of null-padded non-participating tuples

**Aggregation**: Sorting or hashing can be used
- sorting and hashing brings tuples in the same group together

# Materialization and Pipelining

## Materialization

Generates results of an expression and reuse them

High level operation output table is stored

**Method**: Evaluate one operation at a time, starting at the lowest-level. Materialize the intermediate results into temporary relations, evaluate next-level operations

Materialized evaluation is always applicable

**Double Buffering**
- If buffer is full, we have to call `fsync()` call -> it is very expensive and stall block I/O
- Use two buffer, if one is full call `fsync()`. While `fsync()` fill the second buffer

## Pipelining

Evaluate several operations simultaneously, passing the results of one operation on to the next

It doesn't store a temporary relation to disk

Pipelining isn't always possible: *e.g. hash join or sort*

Two ways to be executed: **demand driven**, **producer driven**

### Demand Driven

Also called **lazy** evaluation

The operation requests the next tuple from children operations

### Producer Driven

Also called **eager** pipelining

Operators produce tuples eagerly and pass them up to their parents

Buffer is maintained between operators, child puts tuples in buffer, parent removes tuples from buffer

If buffer is full, child waits until there is space in the buffer
