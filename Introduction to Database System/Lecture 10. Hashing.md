# Static Hashing

**Bucket**: storage unit holding index entries, typically 4KB block

**Hash function(h)**: maps search keys to bucket addresses

**Hash Index**: buckets store pointers to records

**Hash File**: buckets store records

Often uses **cryptographic hash function** (*e.g. SHA-256*)

## Bucket Overflows

For there are few buckets, hash collision happens and buckets can be filled up unbalance

This occurs because of
- Insufficient buckets
	- This type of cause cannot be eliminated
- Skew in distribution of records

This handled with:
- **Overflow chain** (with linked list)
- **Closed Hashing** (Open Addressing)

### Overflow Chain

Overflow buckets are chained together in a linked list

### Closed Hashing (Open Addressing)

**Linear Probing**: use the next bucket in cyclic order that has space

In worst case, we must search $N$ buckets all -> limit probing distance (*e.g. go no more than 4*)

## Deficiencies of Static Hashing

Static hashing uses fixed-size array of buckets

Databases grow or shrink with time

Solution: **Rehashing**
- Periodic reorganization using a new hash function
- Expensive, disrupts normal operations for a long period (a lot of IO)

Allow the number of buckets to be modified dynamically

# Dynamic Hashing: Extendable Hashing

**Properties**
- It designed for disk-based hash tables
- Buckets may be shared by multiple hash values
- Uses a directory (array) of pointers to buckets

## Directory

There are directory (bucket address table) with global depth

**Global Depth**: number of bits used to look up the directory

**Local Depth**: number of bits used to index keys in each bucket

Directory has $2^{G}$ entries where $G$ is a global depth

For each hash function address, it sees last $G$ digits and each entries points to the each bucket

## Buckets

Each bucket has **Local Depth**

**Local Depth** means how many last bits are identical of each entries of the bucket

A bucket is shared by $2^{(G-L)}$ directory entries

### Bucket Split

For a bucket collision and bucket is already full, the bucket is split

#### $G>L$

Allocate a new bucket, and set $L\leftarrow L+1$

Update the directory to point to the new bucket

Further splitting is required if the bucket is still full

#### $G=L$ -> Directory Doubling

Increment $G$ and double the size of directory

Now $G>L$, split the bucket with above rule

Copied bucket points to the same bucket

## Benefits and Disadvantages

**Benefits**
- Hash performance doesn't degrade with growth of file
- Minimal space overhead

**Disadvantages**
- Extra level of indirection to find records
- Directory doubling is expensive
- Directory can be large -> use B+ Tree structure for bucket address table

## Hashing in Practice

PostgreSQL supports hash indices, but discourages use due to poor performance

Oracle supports static hash organization, but not hash indices

SQLServer supports only B+-Trees

# Bitmap Index

A bitmap index has a bitmap for each value (region) of the attribute

For example, if the gender attribute 1st and 4th entries are male, 2nd, 3rd, 5th entries are female, we can store:
- $m:\;10010$
- $f:\;01101$

For intersection, we can use bitwise AND operator and union, bitwise OR operator over two bitmaps

Bitmap indices generally very small compared with relation size

It can't be used when we can't group the attribute
- Because it increases number of bit sequences significantly

# Creation of Indices

```SQL
CREATE INDEX takes_pk
	ON takes (ID, course_ID, year, semester, section)
	
DROP INDEX takes_pk
```

Indices on primary key created automatically by all databases

Some database also create indices on foreign key attributes

Indices can speed up lookups, but impose cost on updates
