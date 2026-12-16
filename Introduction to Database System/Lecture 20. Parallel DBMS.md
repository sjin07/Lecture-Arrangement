# Parallel DBMS

## Several Architecture of Parallel DBMS

**Shared Memory**: Several CPUs are connected with shared memory, a memory connects with a database

**Shared Disk**: Each cpu has own memory, all CPUs share a disk

**Shared Nothing**: Each cpu, memory, and database pair is disconnected, CPUs are exchanging the processes and results

## Parallel Query Processing

Data Server Manager (DSM) connects several memories connected with several CPUs, handling Cache Coherence

Can execute the computation in parallel

# Map Reduce

## PageRank

Inlinks are good, inlinks from good site gets higher weight and inlinks from bad site gets lower weight

For any connected finite graph, PageRank algorithm always converges

## Map and Reduce

**Map** is the parallel algorithm that allows computation in parallel, different partition
- *e.g. 1, 2, 3, 4 can be parallelly converted into 1, 4, 9, 16*

**Reduce** is combine those partition in parallel
- *e.g. the sum of 1, 4, 9, 16, divided 1+4, 9+16, and sum those*

In TF-IDF score,
- A document is divided into several chunks
- With **map**, count each word occurrence for each chunk
- With **reduce**, shuffle the chunk with hash function, combine each word occurrence

Every programming code can be converted into map and reduce

**Failure becomes common, to use parallel computing**
