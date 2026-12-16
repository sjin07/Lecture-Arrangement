If conflicts between transactions are rare and most transactions are short-lived, acquiring locks add overhead

# Timestamp-Based Protocols

Each transaction has timestep, can be based on logical counter

## Timestamp-Ordering Protocol (TSO)

Serializes transactions in timestamp order

Manage two timestamp for each data:
- **W-timestamp(Q)**: write timestamp on Q
- **R-timestamp(Q)**: read timestamp on Q

Rules for read and write
- Conflicting operations are executed in timestamp order
- Out of order operations trigger transaction rollback

### Methods

If transaction $T_i$ issues $\mathrm{read}(Q)$

1. **W-timestamp**(Q) $\le$ **TS**($T_i$)
	- The read is allowed
	- **R-timestamp**(Q) is set to $\max(\mathrm{R\mathbin{\scriptstyle -}timestamp}(Q), \mathrm{TS}(T_i))$
2. **TS**($T_i$) $\le$ **W-timestamp**(Q)
	- out of order in timestamp ordering
	- reject read and rollback $T_i$

If transaction $T_i$ issues $\mathrm{write}(Q)$

1. **TS**($T_i$) < **R-Timestamp**(Q)
	- younger transaction already **read Q**
	- Reject write and rollback $T_i$
2. **TS**($T_i$) < **W-Timestamp**(Q)
	- younger transaction already **Wrote Q**
	- reject write and rollback $T_i$
3. Otherwise
	- allow write
	- set **W-timestamp**(Q) to **TS**($T_i$)

### Correctness of TSO

TSO guarantees serializability
- All edges in the precedence graph follow timestamp order

TSO ensures **freedom from deadlock**

**Limitations**
- May not be **casecade-free**
- May not be **recoverable**

### Thomas' Write Rule

If **TS**($T_i$) < **R-Timestamp**(Q): abort $T_i$

If **TS**($T_i$) < **W-Timestamp**(Q)
- It happens when txn does blind write
- ignore the current conflicting write

Thomas' write rule allows some view-serializable schedules that are not conflict-serializable

## Validation-Based Concurrency Control (OCC)

It's also called as Optimistic Concurrency Control (OCC)

It check the concurrency in **commit time**

**Protocol**
1. **Read and Execution Phase**: writes on only temporary local variables
2. **Validation Phase**: performs validation test if local variables can be written without violating serializability
3. **Write Phase**: if the txn is validated, updates are applied. Otherwise, the txn is rolled back

Here, we assume validation and write phase occur together atomically

## Methods

Each transaction has 3 timestamps:
- **StartTS**($T_i$): the time when $T_i$ starts
- **ValidationTS**($T_i$): the time when $T_i$ entered validation phase
- **FinishTS**($T_i$): the time $T_i$ finished its validation

The serializability order follows validation time

Here, validation for $T_j$.
For all $T_i$ with **ValidationTS**($T_i$) < **ValidationTS**($T_j$), either one of the following condition must hold:
- **FinishTS**($T_i$) < **StartTS**($T_j$): Execution is not concurrent
- **StartTS**($T_j$) < **FinishTS**($T_i$) < **ValidationTS**($T_j$) and $T_j$ does not read any data item written by $T_i$: there is no dependency

Otherwise, validation fails and $T_j$ aborted
