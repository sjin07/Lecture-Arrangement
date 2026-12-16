# Transaction

Transaction is a **sequence of operations** performed as a **single logical unit**
- Satisfies ACID properties

Two main issues:
- Failures: hardware failures and system crashes
- Concurrent execution of multiple transactions

## ACID Principle

**Atomicity**: all operations are executed or none of them
**Consistency**: Concurrent execution preserves consistency of the database
**Isolation**: intermediate transaction results must be hidden from other transaction
**Durability**: transaction completes, the change must be in database persist

---

The advantages of concurrent execution:
- **Increased resource utilization**: higher throughput due execute multiple transaction in parallel
- **Reduced waiting time**: yield low response time
# Scheduling

**Schedule** is interleaving instructions of concurrent transactions

Last instruction of transaction:
- **Commit**: successful / **Abort**: failed

Serial schedule satisfies ACID always

**Serializability**: if a schedule is equivalent to a serial schedule, the schedule is **serializable**

## Conflict Serializability

**Conflict Equivalent**
- If two contiguous instructions do not conflict, we can swap them -> **conflict equivalent**

If **conflict equivalent** schedule is serial schedule -> the schedule is **conflict serializable**

## View Serializable

Two schedules are **view equivalent** if following holds:

**1. Same Initial Reads**: initial read data is same
**2. Same Read-From**: Write(Q) -> Read(Q) order is preserved
**3. Same Final Write**: Final write data is same

Every conflict serializable schedule is also view serializable

Every view serializable schedule that is not conflict serializable has **blind writes**
- **blind writes**: no read, just write

## Testing for Serializability

We use **precedence graph** to test the transactions are serializable
- draw an arc from $T_a$ to $T_b$ where $T_a$ reads conflicting data earlier than $T_b$
- A schedule is conflict serializable iff precedence graph is **acyclic**
- Serializability order is **topological sorting** of the graph

Testing **view serializable** is **NP-Complete**, while testing **conflict serializable** is easy.

## Recoverable Schedule

If a transaction $T_b$ reads a data written by a transaction $T_a$, $T_a$ must commit before $T_b$ commit
- If $T_b$ do dirty reads that depends on $T_a$, the commit order: $T_a\longrightarrow T_b$

### Cascading Rollback

If the dependency is cascaded among several transactions, the transaction aborts following transactions must abort

Leads a huge fallback

**Cascadeless Scheules**
- Read committed data only (no dirty read) -> no need cascading rollback

# Concurrency Control

A schedule must be:
- either conflict or view serializable
- recoverable, preferably cascadeless

## Weak Levels of Consistency

**On Line Transaction Processing** (OLTP): transaction need to be serializable, transactions access only a small fraction of the database

**On Line Analytic Processing** (OLAP): transactions not need to be serializable, read only

## Phenomena Caused by Concurrent Transactions

**Dirty Read**: a transaction reads data written by uncommitted transaction
**Non-repeatable read**: reads same data twice, diffferent result (about isolation)
**Phantom Read**: while range query, new records are written and be seen due to another committed transaction
**Serialization Anomaly**: transactions are inconsistent with all possible orderings

**Transaction Isolation Level**

| Isolation Level  | Dirty Read   | Nonrepeatable Read | Phantom Read | Serialization Anomaly |
| ---------------- | ------------ | ------------------ | ------------ | --------------------- |
| Read uncommitted | Allowed      | Possible           | Possible     | Possible              |
| Read committed   | Not possible | Possible           | Possible     | Possible              |
| Repeatable Read  | Not possible | Not possible       | Allowed      | Possible              |
| Serializable     | Not possible | Not possible       | Not possible | Not possible          |
