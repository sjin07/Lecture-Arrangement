# Storage Management

DBMS interacts with file systems for **durability**

Media can be stored into:
- **volatile storage**: loses contents when power is off
- **non-volatile storage**: contents persist even power is off

**Performance of storage media**
- **Latency**: the time takes for a storage device to respond to a request for data
- **Bandwidth**: the amount of data a storage device can transfer per second
- **Cost**: how much of money is required compared its capacity

**Throughput**: how much work a memory or storage system can actually complete in a given time (*e.g. how much of data the device actually reads or writes per second*)
- If input rate is slow, throughput can be low

**Performance measures of Disks**
- **Access time**
	- **seek time**: time to reposition the arm over the correct track
		- Generally slow
	- **rotational latency**: time to rotation the platter
		- Generally fast
- **Data-transfer rate**: the rate at which data can be retrieved from or stored to the disk
- Usually sequential access is more faster than random access in Hard Disk

# File organization

Each table is stored as a file

Each file is a sequence of records (rows)

A record is a sequence of fields (attributes)

## Fixed Length Records

![Ten 28-byte records with a fixed width for each field and the name Katz highlighted](figures/08-fixed-records.svg)

We can calculate for record $k$ is $n\cdot (k-1)$, where $n$ is the size of record

For removing k-th record,
1. Moving records k+1, ..., n to k, ..., n-1
	- Computationally too heavy
2. Move record n to k, reduce the table size to n - 1
	- Since there is no order in table
3. Manage a free-list

## Variable-Length Records

Variable-length record
- A tuple with column(s) of `varchar` type
- An array of \<offset, length\> pairs points to actual data stored after the fixed-length array

![Three offset and length pairs point to the ID, name and department after the salary and null bitmap](figures/08-variable-record.svg)

- Here, Null bitmap represents whether each attribute value is null or not

### Page Layout with Variable-Length Records

**Slotted page** header contains:
- Number of record entries
- End of free space in the block
- Location and size of each record

![Slot entries locate records stored from the end of a page towards the header](figures/08-slotted-page.svg)

For inserting variable length records with
- Primary key 30 (48 bytes)
- Primary key 50 (100 bytes)
- Primary key 40 (50 bytes)

It doesn't change the order of how the each record is stored; just sort the order of primary key on record offset array

![Offsets 4000, 3850 and 3900 give key order 30, 40 and 50 independently of physical order](figures/08-slot-order.svg)

- Here, the record content is stored backward of the page!

# Organization of Records in Files

There are 4 ways to record files:
- **Heap**: record can be placed in any free space in the file
- **Sequential**: store records in sorted order by key
- **B+-Tree file organization**
	- Dynamic ordered index
- **Hashing**
	- Unordered but fast index

## Heap File

Heap file is similar to record content area of slotted page structure
- Records can be placed anywhere in the file
- Records do not move once allocated

**Heap file** structure uses <span class='blue'>free space map</span> to find free space in a heap file
- Each entry indicates the number of free blocks
- For large free map, build max heap for few entries

![A free-space map counts free blocks on eight pages and summarizes each group by its maximum](figures/08-free-space-map.svg)

## Sequential File Organization

Suitable for application that perform sequential writes and sequential reads a lot

The records in the file are ordered by search-key

For deletion, we use pointer chains; make the previous tuple points to the next tuple of deleted tuple

![Deletion in a sequential file with a logical chain ordered by ID](figures/08-sequential-delete.svg)

For insertion, if there is free space, insert there in order

![Reuse of a free slot in a sequential file with a logical chain ordered by ID](figures/08-sequential-insert.svg)

If there is overflow, inserted record is stored in an overflow block, points it again

![Overflow block in a sequential file with a logical chain ordered by ID](figures/08-sequential-overflow.svg)

## Multitable Clustering File

Store several tables in one file
- Useful when queries involving join operation a lot

![Each department record is followed by its instructors in the clustered file](figures/08-multitable-clustering.svg)

## Column-Oriented Storage

Also known as **columnar representation**, store each attribute of a relation separately

When we read selected attributes a lot, it is generally faster

![ID, name, department and salary are stored separately in matching row order](figures/08-column-store.svg)

## Data Dictionary

**Data dictionary** (a.k.a. **system catalog**) stores **metadata**
- Information about tables
	- File names of tables
	- File formats (Sequential, Heap, ...)
	- Names, types, and lengths of attributes of each table..

- Statistical and descriptive data
	- Number of records in each table
	- Key distribution for query optimization, etc..

Data dictionary is also a Database -> can be represented as E-R diagram

# Storage Access

Block (Page) is a unit of storage allocation and data transfer (I/O)

DBMS tries to minimize the number of block transfers by keeping as many blocks as possible in main memory

**Buffer** (or **Buffer Cache**): portion of main memory available to store copies of disk blocks

**Buffer manager**: subsystem responsible for managing buffer cache

## Buffer Manager

DBMS calls on the buffer manager when it needs a block
- If the block is in buffer, just returns
- If the block is not in the bufffer,
	- Allocates space in the buffer for the block
		- Evict some other block to make space for unpinned block
		- Write back if the evicted block was modified (*i.e. dirty*)
	- Reads the block from disk to buffer, and returns the memory address of the block to the requester

For **pinned block**, we can't evict the block

**Pinned block** is not allowed to be written to disks
- **Pin** before reading/writing data from a block
- **Unpin** when read/write is complete
	- Multiple concurrent pin/unpin operations is possible
		- We use counter, if counter is 0 we can evict

**Shared and exclusive locks on buffer**
- Use reader - Writer lock
	- multiple reader allowed (with **shared lock**), only one writer is allowed (with **exclusive lock**)
	- If writer lock is held, reader can't join

### Buffer-Replacement Policies

#### Least Recently Used (LRU)

**LRU** policy is the most popular in OS

![LRU buffer trace from least to most recently used](figures/08-cache-lru.svg)

LRU can be bad for database queries:
<span class='blue'>Sequential Flooding</span>
- For when computing the join, we have to iterate a large for loop sequentially all over table again and again.
- If the table size is larger than the buffer cache, there will be no cache hits
	- First half is stored in buffer cache,
	- For processing next half we must evict the first half all
	- For the next loop, while we processing the first half, buffer cache stores the second half

DBMS is aware of the disk access patterns before processing the query, so it <span class='red'>can choose another cache replacement policy better than LRU</span>

#### Toss-Immediate Strategy

If there is no free space in the buffer cache, use the block from disk and discard it
- Buffer Cache remains same even there are cache misses

![Toss-immediate leaves pages 3, 2, 1 and 5 in place after the miss on page 4](figures/08-cache-toss-immediate.svg)

#### Most Recently Used (MRU) Strategy

We evict the **most recently used** block

![MRU buffer trace from least to most recently used](figures/08-cache-mru.svg)

---

**MRU or Toss-Immediate doesn't change the cache much!**
