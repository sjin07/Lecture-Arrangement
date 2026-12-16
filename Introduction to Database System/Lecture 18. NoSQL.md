# Dealing with Unstructured Data

For **structured data**, data organized in a predefined format

**First Normal Form**
- Each column in a table contains atomic values (*e.g. not array*)

#### Unstructured Data

Data that doesn't have a predefined structure
- *e.g. emails, news articles, SNS posts, images, audio, video*

Lack of structure make it difficult to search, sort, and analyze

Unstructured data type is dominating over time

## Semi-Structured Data

Contains **tags** or **markers** to separate semantic elements

**Characteristics**
- **self-describing**: contains metadata about its own structure
- **flexible schema**: allows to modify the structure
- **hierarchy**: represent hierarchical relationships
- **ierregular or incomplete**: not all data elements present for every record

Semi-structured data is important to support web data and big data

### XML

XML uses tags to mark up text

*e.g.*
```XML
<course>
	<course id> CS-101</course id>
	<title> Intro. to Computer Science</title>
	<dept name> Comp. Sci. </dept name>
	<credits> 4</credits>
</course>
```
- Tags make the data self-describing
- Tags are hierarchical

### JSON (JavaScript Object Notation)

```JSON
{
  "id": 101,
  "name": "Ada Lovelace",
  "isActive": true,
  "score": 98.5,
  "middleName": null,
  "address": {
    "city": "London",
    "country": "UK"
  },
  "roles": ["admin", "editor"],
  "projects": [
    {
      "title": "Analytical Engine Notes",
      "completed": true
    },
    {
      "title": "Calculus Study",
      "completed": false
    }
  ]
}
```
- Key: Value form
	- Here, value can be **atomic**, **set**, **hierarchical**
- Do not need pair (opening-close) like as XML
- It has indexed tree over each key values, in NOSQL

---

The data of semi-structured data is **Nested Data**, different from first normal form

![Splitting a nested order makes one row for each item with its order number and line number.](figures/18-nested-order-items.svg)

Since structured table for semi-structured data is too sparse; we use **Key-Value Stores** (schema less) of each document
- due to using different name over documents, some unit doesn't include every key

### Key-Value Store

KV-stores are multi-threaded indexing systems
- simpler and more scalable database
- mostly doesn't support standard SQL query

![A lookup for user:42 returns the stored object containing the name Ava.](figures/18-key-value-lookup.svg)

**Interface**
- `put(key, value)`: insert value associated with key
- `value = get(key)`: read data associated with key

If workload is write-intensive, strong consistency is not required: choose **Key-value stores** over **Relational DBMS**

For huge datasets, we divide the dataset and use distributed system
- Distributed and parallel DBMS is not **scalable**, because **consistency** is hard for large-scale systems

#### CAP Theorem

**Consistency**: A update is immediately applied on B system
**Availability**: System is always available
**Partition Tolerance**: System must be continued even network switch is downed (connection between two distributed system is down)

 CAP theorem is a distributed system can satisfy any two of these, but not all three

We usually forgive Consistency
- **Eventual Consistency**: Expecting consistency with having some time

# Log-Structured Merge Tree

## Skiplists

Skiplists use **randomization** to support $O(\log n)$ search and update

A skiplist is a series of lists: $\{S_0,S_1,\dots, S_h\}$
- $S_0$ contains all three elements
- $S_i$ contains a randomly chosen subset of elements from $S_{i-1}$

Searching from top level, narrowing the search space, stop when found the exact key

Inserting, starting from searching the preds and succs, insert new node at $S_0$ and iteratively insert into next level with probability

Deleting, searching the key, removing the item from the list $S_0$

An iten in $S_i$ is in $S_{i+1}$ with probability $\alpha$ (*e.g.* $\alpha = 0.5$)
- Here, the height of skip list becomes $\log_{1/\alpha}(n)$ (*e.g.* $\log_2(n)$)

---

**Log-Structured Merge-Tree** is designed for write-intensive workloads
- fast insertion
- slow search

#### Procedure

When SkipLists Memtable is full, make it immutable memtable and insert the new incoming elements in mutable memtable

In background, immutable memtable's $S_0$ is compacted into SSTable (sorted string table), in disks

In Disks, periodically merge sort is happened, sort level 0 tables into level 1
- If there are tables in level 1 and level 0 both, merge sort all of them
- Store where to split of SSTable, as a metadata

To move SSTs from level 1 to Level 2, or deeper, it merge sorts **the part of level 1 tables** and deeper table with disjoint key ranges

---

Here, same key-values are written multiple times
- **Write Amplification Problem** happens

If there are too many MemTables or Level 0 SSTables, the system blocks incoming writes
- **Write Stall** problem happens

# Mongo DB

It folllows **BASE** principle rather than ACID principles:
- **Available**
- **Eventually Consistent** (asynchronous propagation)

No Data Definition Language

Uses BSON format (Binary JSON)

## Properties

Supports query language via API function call

Master-slave replication (main node handles all write operation, while copy nodes getting the update)

Easy and fast integration of data

## Data Storing Method

Records are **partitioned** across multiple machines

Records are **replicated** across multiple machines to ensure availability

### Relation Database Concepts in MongoDB

It is schema free: we can add new attribute simply just on the document

**RDBMS vs. MongoDB**

| RDBMS     | MongoDB           |
| --------- | ----------------- |
| Database  | Database          |
| Table     | Collection        |
| Row       | Document (BSON)   |
| Column    | Field             |
| Index     | Index             |
| Join      | Embedded Document |
| Partition | Shard             |

### Sharding and Replication

**Shard**: the collection of data is stored across several shards
- Each nodes store data with key-value store

**Replication**: provides redundancy and increases data availability
- Here, it uses primary nodes and secondary nodes
- One data is stored 2~3 shards
- Primary node handles update, while it propagates to its secondary nodes
- If main node is unavailable, set a new primary node from secondaries

#### Range Sharding

Shard key is range-based: partitioned into ranges

It can handle range query than hash sharding

No data balancing

#### Hash Sharding

Shard key is hash-based

Better data balancing, good for many point queries

## Query Processing

**Shards**
- MongoDB servers store the data
- Multiple shard servers form a replica set: original and its replicas

**Routers**
- MongoDB interfaces with clients and routers operations to appropriate shards

**Config**
- Stores collection level metadata

1. Query inserted into router
2. Router checks config
3. Router accesses to appropriate shards
4. Fetch the results, return it into the user

## Consistency Control

**Strongly Consistent**: read preference is master

**Eventually Consistent**: read preference is slave, eventually consistent
- Fetching from secondary may have stale data

## Query

Query consists API calls of find, insert, update, delete, ...

Find from key-value store, fetch the result
