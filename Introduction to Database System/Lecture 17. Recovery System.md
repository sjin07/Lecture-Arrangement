# Recovery

Non-atomic modifications result in inconsistent DB

**Undo**: removing the effects of aborted txn
**Redo**: re-applying the effects of committed txn

**Steal Policy**
- **Steal**: Uncommitted txn can overwrite committed data on disk
- **No-Steal**: uncommitted transactions cannot overwrite committed data

**Force Policy**
- **Force**: all updates must be written to disk before commit
- **No-Force**: updates don't need to be written to disk at commit time -> using logging

## No-Steal + Force - Shadow Paging

**Never have to undo or redo** -> because committed data must be written on disk, if not, it isn't written

Use two page tables:
1. **current page table**: use to access during execution of transaction
2. **shadow page table**: fixed during execution

**Procedure**
1. Set the shadow page table as current page table, and set the original page table as shadow page table
2. For updates some pages, copy it and updates, make the current page table points at the new pages
3. For commit
	- flush all modified pages in memory to disk
	- output current page table to disk
	- make the current page table as the new shadow page table

Here, old pages (copied and updated) need to be garbage collected

**Pros**
- No overhead of writing logs
- **recovery is not needed**

**Cons**
- Copying the entire page table is expensive
- commit overhead is still high
- old pages need garbage collection
- concurrent transactions is not supported -> additionally 2PL, TSO, ... required

## Steal + No-Force - Write-Ahead Log (WAL)

Keep a seperate log file records all changes made by transactions

The log must be on stable storage, contains where to undo and redo

Before flushing a data object to disk, the corresponding log records must be written to disk

### Concurrency Control of WAL

**Single Buffer** and **Single Log** are shared by all transactions

Here, no dirty read is allowed (*ensured by Strict 2PL*)

**REDO** when
- Log contains $T_i$ start, $T_i$ commit or $T_i$ abort

**UNDO** when
- Log contains $T_i$ start, does not contain $T_i$ commit or $T_i$ abort

#### Checkpointing

DBMS periodically flushed all dirty pages to disk, this marks a safe point in the log

After the crash, recovery can start from the last checkpoint

**Redo** starts after checkpoint, **Undo** starts end of the log and can grow beyond of checkpoint

### Recovery with WAL

**Logging**
- $<T_i\;start>$ at transaction start
- $<T_i,X_j,V_{old},V_{new}>$ for each update (transaction, variable, value before, value updated)
- $<T_i\;commit>$ at transaction end

**Transaction Rollback**
- Scan the log backwards, perform the undo ($V_{old}\to X_j$)
- Write an undo record $<T_i,X_j,V_{old}>$
- Once $<T_i\;start>$ found, end

Recovery from failure has two phases:
- **Redo Phase**: replay updates of all transactions,
- **Undo Phase**: undo all incomplete transcations

**Redo Phase**
1. Find the last checkpoint record, set undo-list to $L$ (active transactions list)
2. Scan forward from the $<checkpoint\;L>$ record
	1. For each log record $<T_i,X_j,V_1,V_2>$ or $<T_i, X_j, V_2>$, redo it by writing $V_2\to X_j$
	2. For each log record $<T_i\;start>$, add $T_i$ to undo-list
	3. For each log record $<T_i\;commit>$ or $<T_i\;abort>$, remove $T_i$ from undo-list

**Undo Phase**
- Scan the log backwards
1. For each log $<T_i,X_j,V_1,V_2>$ where $T_i$ is in undo-list
	1. Perform undo by writing $V_1\to X_j$
	2. write an undo log record $<T_i, X_j,V_1>$
2. For each log record $<T_i\;start>$ where $T_i$ is in undo-list
	1. Write a log record $<T_i\;abort>$
	2. Remove $T_i$ from undo-list
3. Stop when undo-list is empty ($T_i$ in undo list are found all)
