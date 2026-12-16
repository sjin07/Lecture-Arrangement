Only if the entire schedule is given, we can determine the serializability

Scheduling at runtime:
- Locks
- Timestamps
- Versions

# Lock-Based Concurrency Control

Locks are managed in the background manager
## Lock Types

**S-Lock**: Shared locks for reads
**X-Lock**: exclusive locks for reads and writes

---

Lock alone can't provide ACID principles

## Two-Phase Locking Protocol

It uses two phases:
- **Growing Phase**: transaction can obtain locks, can't release locks
- **Shrinking Phase**: transaction can release locks, can't obtain locks
- the number of lock increases monotonically first, decreases monotonically last

**Lock Point**: a time changed from growing phase to shrinking phase

Two-Phase locking ensures serializable schedule, with the order of lock points

### Strict Two-Phase Locking Protocol

It prevents cascading roll-back: do not allow dirty read

Hold all exclusive locks until commit or abort. Holding shared locks until then as well gives rigorous 2PL.

![The transaction releases its shared lock first and holds both exclusive locks until commit.](figures/14-lock-lifetime.svg)

---

### Lock Conversions

TPL with lock conversions:

**Growing Phase**
- Acquire lock-S
- Acquire lock-X
- Upgrade lock-S to lock-X

**Shrinking Phase**
- Release lock-S
- Release lock-X
- Downgrade lock-X to lock-S

### Deadlocks

If lock-dependency makes cycle: deadlock happens

To solve:
- **deadlock detection** (optimistic)
- **deadlock prevention** (pessimistic)

#### Deadlock Detection

DBMS creates **waits-for** graph (lock dependency), if there is a cycle, kill the one process

Select victim with:
- by age (lowest timestamp)
- by progress
- by the # of itmes already locked
- by the # of axis that we have to rollback with it

Also have to consider # of times a txn has been restarted in the past to prevent starvation
- if the txn has been aborted, we have to calculate the timestamp from the first txn started

#### Deadlock Prevention

If txn tries to acquire a lock is held by another txn, DBMS kills one of them to prevent a deadlock

Assign prorities based on tiemstamps: older timestamp has higher priority than younger timestamp

Let requesting txn prority is $T_r$, holding txn priority is $T_h$

**Wait-Die** (old requesting: wait, young requesting: die)
- $T_r>T_h$, then requesting txn waits for holding txn
- $T_h > T_r$, then requesting txn dies

**Wound-Wait** (old requesting: kill, young requesting: wait)
- $T_r > T_h$, then requesting txn kills holding txn, requesting txn doing work
- $T_h > T_r$, then requesting txn waits for holding txn

This ensures only one type of direction, prevents deadlock

A txn restarts, it uses the original timestamp to prevent starvation

![Serial schedules satisfy strict 2PL, which avoids cascading rollback and implies basic 2PL.](figures/14-schedule-inclusion.svg)

# Lock Granularities

To ensure more concurrency of locks, DBMS gives granularity of the lock:
- Attribute, Tuple, Page, Table

## Intention Lock Modes

Intention locks allow a higher level node to be locked

**Intention-Shared** (IS): some of lower level of trees are shared-locked
**Intention-Exclusive** (IX): some of lower level of trees are exclusive-locked
**Shared and Intention-Exclusive** (SIX): every lower level tree is shared-locked and some are exclusive-locked
**Shared** (S): every lower level tree is shared-locked
**Exclusived** (X): every lower level tree is exclusive-locked

**Compatibility Matrix**

| Type | IS    | IX    | S     | SIX   | X     |
| ---- | ----- | ----- | ----- | ----- | ----- |
| **IS**   | True  | True  | True  | True  | False |
| **IX**   | True  | True  | False | False | False |
| **S**    | True  | False | True  | False | False |
| **SIX**  | True  | False | False | False | False |
| **X**    | False | False | False | False | False |

---

**Multiple Granularity Locking Scheme**
- Each txn obtains appropriate lock at highest level
- In each node, if the locks are not compatible, new transaction is stalled

**Lock Escalation**
- DBMS can automatically switch coarse-grained locks when txn acquires too many low-level locks at the high level
