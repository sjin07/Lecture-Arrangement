# Multi-Version Concurrency Control

DBMS maintains **multiple versions** of an object, when a transaction **reads** an object, it **reads the newest** version existed when the transaction has started

**Key Ideas**:
- minimizing the blocking
- use timestamps to label versions, determine visibility
- multi-versioning allows time-travel queries (*e.g. to see previous version, 1 month ago*)

MVCC alone does not ensure concurrency, needs TSO or Locking

## Snapshot Isolation

Give snapshot of database to every transaction
- takes snapshot of committed data at start
- first-committer-wins rule

**Methods**
- Each transaction takes snapshot of committed data at first, updates its snapshot at commit
- At commit, if recently committed snapshot is different to current txn snapshot, abort the txn

**Benefits**
- Reads are never blocked (good for OLAP queries)
- Avoid several anomalies due to private copy
	- No dirty read
	- No lost update
	- No non-repeatable read

**Problems**: it does not always give serializable executions
- *e.g. Skew Write*
- can work with `for update` query -> using lock

![Two transactions each see two doctors on call, then independently take one off call.](figures/16-snapshot-write-skew.svg)

## Multi-Version Timestamp Ordering (MVTO)

For **Reading**, read the largest timestamp less than or equal to **TS**($T_i$): always succeed

![A reader at timestamp 25 selects the version written at 20 from timestamps 10, 20, and 40.](figures/16-version-selection.svg)

For **Writing**,
1. If TS($T_i$) < R-timestamp(Q), rollback transaction $T_i$
2. If TS($T_i$) = W-timestamp(Q), overwrite Q
3. Otherwise, create a new version of Q and set W-timestamp and R-timestamp of Q to TS($T_i$)

![The write at timestamp 25 rolls back because a transaction at timestamp 35 has already read Q₂.](figures/16-writer-rollback.svg)

Here, **reads always succeed** and **writes may be rejected**

MVTO guarantees serializability, allows more concurrency

## Multi-Version Two-Phase Locking (MV2PL)

Main goal: differentiate read-only transactions from write transactions

Update transactions using strict two-phase locking
- Every write makes its own tentative version of variable, while other transaction read the original previously committed version

Each version handles lock individually

Each variable handles X-lock individually -> other X-lock can't join, while S-lock can join for read the previous committed data

**Implementation Issues**
- Creation of multiple versions increases storage overhead
- Versions need to be garbage collected
