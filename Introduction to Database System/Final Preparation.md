# Query Planning

Filter pushdown, projection pushdown을 하자.

Left-deep join을 하되 이후 join의 input이 줄어드는 방향으로 join 하자.

index가 있을 경우 index nested loop join 생각.

없을 경우 Hash join.

sort 된 경우 sort-merge join

Sort해야 하는 경우 가장 마지막에.

Aggregating function은 Hash 이용.

만약 엄청나게 큰 heap file을 join해야 한다면 작은 relation hash에 미리 만들어놓고 large data를 streaming하며 hash join 함.

## Probing

Heap file search: N
Heap file insert: $1$

Sequential file search: $\log(N)$
Sequential file shift: $N/2$
- 즉, insert시 $\log{N}+N/2$ 만큼이 발생.

B+ file update: $h$ 만큼 발생.
- Select first 100 tuples: leaf노드까지 $h$, 그 이후 sequential하게 next node 참고하며 search.

B+ index의 경우 $h+1$

## Block Nested Loop Join

Block nested loop join에서, outer relation을 buffer에 넣고, inner relation을 iterate 하며 join 한다.

즉, Outer relation의 block 갯수를 $B_O$, inner relation의 block 개수를 $B_I$ 라고 한다면,

$$
B_O + \left\lceil \frac{B_O}{b_f} \right\rceil\cdot B_I
$$

## External Merge Sort

$R$개의 disk pages가 있다고 하자.

만일 $b_f$ 개의 buffer을 사용할 수 있다면, 첫번째 pass는:

$$
\left\lceil \frac{R}{b_f} \right\rceil
$$

개의 run이 생성. 이때는 각 부분을 분할한 뒤 inplace로 sorting 한 후, disk에 쓸 수 있기 때문.

이후는

$$
\left\lceil \frac{R^{(i)}}{b_f - 1} \right\rceil
$$

- 하나는 output buffer로 삼아야 하기 떄문.

각 pass는 $2R$ 만큼의 disk I/O 발생. 한번은 read, 한번은 write

마지막 pass는 write가 발생하지 않으므로, $R$ 만큼의 disk I/O 발생
- 다음 단계로 바로 stream 가능하므로

## Hash Join

### Buffer size가 작아서 한 relation이 전부 들어가지 않는 경우

Recursive partitioning이 필요하지 않다고 할 때,

$B_R$, $B_S$ 가 각각 R과 S의 블록 개수라고 하자.

Partitioning cost: $2\cdot(B_R + B_S)$
Probing cost: $B_R + B_S$, 따라서

$$
3\cdot (B_R+B_S)
$$

Seek: ($b_b$ is number of bucket size)

$$
2\left(\left\lceil\frac{b_r}{b_b}\right\rceil+\left\lceil\frac{b_s}{b_b}\right\rceil\right)
$$

### Buffer size가 커서 한 relation이 전부 들어가는 경우

그 relation을 buffer에 load해서 hash table을 build 한 뒤, 다른 relation을 순차적으로 보며 buffer 안에 있는 것들을 확인.

Cost: build relation과 probe relation을 읽는데 드는 cost

$$
B_R + B_S
$$

Seek: R 한번, S 한번

$$
2
$$

# Serializability

## Recoverable and Cascade-less and Conflict, View serializable

**Recoverable**: Write - Read pair 가 있을 때, Write된 transaction이 먼저 commit 하는 경우 recoverable

$$
W_1(X) \rightarrow R_2(X) \rightarrow C_1 \rightarrow C_2
$$

**Cascasde-Less**:

$$
W_1(X) \rightarrow C_1 \rightarrow R_2(X) \rightarrow C_2
$$

**Conflict Serializable**: Write - read 또는 Write-Write에서 시간 순서대로 precedence graph를 그릴 때, cycle이 안생기는 경우

**View serializable**:
- **Initial read condition**: 첫번째 read는 무조건 같은걸 읽어야 함
- **Read-from condition**: Write-read pair에 대해서 순서가 전이랑 후랑 똑같아야 함. 즉, 모든 read는 같은 value를 읽어야 함.
- **Final write condition**: 마지막 write는 무조건 같은걸 써야함.

## 2PL locking

**2PL**: growing phase에서는 lock을 held 만 하고, shrinking phase에서는 lock을 release만 함 (upgrade, downgrade 마찬가지)

**Strict 2PL**: growing phase에서는 lock을 held만 하고, shrinking은 commit시 다 release

## Multi Version Timestamp Ordering

각 version별로 RTS, WTS 따로 있음

WTS가 가장 큰, 현재 Timestamp보다 작은 version 선택

$$
WTS(X_k) \leq TS(T_i)
$$

Read는 항상 success

Write는, 해당 version의 RTS가 현재 TS보다 크면 abort
- 만약 WTS가 같은 경우 overwrite
- 다른 경우 overwrite

## Snapshot Isolation

First-commiter wins. 현재 읽은 version이 old version이면 abort. (i.e. 새 버전이 있으면 abort)

Write-Skew problem발생 가능. Cross-row invariant 지키지 못함.

Not always serializable

## Timestamp Ordering

Read 하는 경우, 현재 Timestamp와 WTS만 봄. 현재 Timestamp가 더 크면, abort

Write하는 경우, 현재 Timestamp와 RTS, WTS 모두 봄. 현재 timestamp가 그 둘중 어느것보다 크면, abort

Thomas의 write rule의 경우 write에서 WTS 문제의 경우 그냥 그 write 무시.
- blind write의 경우임.

## Wait die and wound wait

**Wait die**
- 늙은 transaction이 젊은 transaction을 기다리는 경우, 기다림.
- 젊은 transaction이 늙은 transaction을 기다리는 경우, 죽음.

**Wound wait**
- 늙은 transaction이 젊은 transaction을 기다리는 경우, 젊은 transaction을 죽임
- 젊은 transaction이 늙은 transaction을 기다리는 경우, 기다림

## Recovery

### WAL

checkpoint부터 commit이나 start 제외하고 redo

마지막부터 working process들 (commit이나 abort 안된 processes들) undo. undo 하며 undo record 추가. start 만나면 그 process를 abort 하는 기록 추가. 다 없어질때까지 쭉 반복.

**Redo**가 필요한 이유
- durability를 제공한다. no-force의 경우, commit 시 disk에 모두 쓰이지 않아도 된다. 따라서, commit된 데이터는 memory에만 남고 시스템이 crash되면 사라진다. 따라서 recovery시, redo를 하여 disk에 차마 업데이트 되지 못한 내용을 업데이트 해줘야 한다.

**Undo**가 필요한 이유:
- atomicity를 제공한다. incomplete work를 reverse 하여, 중간에서 중단된 transaction은 모두 되돌린다.
# Multi-dimensional Index

## R-Tree

**NN query**
stack에 최소 범위가 겹치는 경우 추가. 만일 update된 최소 거리보다 그 node까지 가는 최적 거리가 더 크면, prune

**Search**
모든 partition을 모두 search

## Map Reduce

Map reduce에서 partitioned hash equijoin (hash join)을 통해, parallelize 함.

Reduce function은 number of unique keys에 대해 number of workers가 정해짐.

## NoSQL

CAP theorem: distributed system에서 CAP중 3개를 모두 만족하기는 어려움.
- C: consistency
- A: availablility
- P: partition tolerance
- 주로 consistency를 희생 → eventually consistent

# True False

LSM tree에서 read가 write보다 더 빠르다. **false**

LSM tree는 write intensive workload에서 유리 **True**

Wound-wait과 wait-die는 pessimistic deadlock prevention이다. **True**
- Optimistic은 cycle dependency 판단, victim 설정 후 죽임

Strict two-phase locking은 sufficient condition of conflict serializability. Strict 2PL은 dirty read 또한 막는다.
- 즉, strict 2PL is iff conflict serializable **False**

Schedules that are conflict serializable have to be produced by 2PL **False**
- 2PL is sufficient condition

2PL은 cascading abort를 막는다. **False**
- 이 설명은 Strict 2PL

MongoDB는 DDL을 통해 dynamic modification을 제공한다. **False**
- MongoDB는 DDL 지원 안함. attribute 추가하면 그냥 추가 됌

MongoDB는 ACID를 제공한다. **False**
- MongoDB는 BASE를 기본 principle로.
