# Chip Manufactering

A strict majority of the $2N$ chips work correctly. In each mutual test, a good chip reports the other chip’s status accurately, while a faulty one can give either answer. The objective is to identify all faulty chips and bound the number of tests.

## Solution

An algorithm using at most $3N-3$ pairwise tests can identify all defective chips in $O(N)$ time

### 1. Find a guaranteed normal chip

Choose an arbitrary chip $c$ as a candidate and initialize two sets:
- $A = \{c\}$
- $B = \emptyset$

Test $c$ against each remaining chip $x$, one at a timme
- If both chips report that the other is normal, add $x$ to $A$
- Otherwise, add $x$ to $B$

Whenever $|A|=|B|$, set aside both sets, recording their members, and restart with the untested chips

If only two chips remaining when restarting, both must be normal. Otherwise, continue until all remaining chips have been tested

#### Why does this work?

Every chip in $A$ has the same status as $c$, because a normal chip would never report a defect chip as normal

When $|A|=|B|=k$, there are two posibillities

| Status of $c$ | Guaranteed defective chips |
| ------------- | -------------------------- |
| Normal        | All $k$ chips in $B$       |
| Defective     | All $k$ chips in $A$       |

Thus, every discarded group of $2k$ chips contains at least $k$ defective chips. Removing such a group preserves the strict majority of normal chips among the remaining chips

Eventually, we obtain a group with $|A|\gt |B|$, the candidate $c$ must be normal. Otherwise, every chip in $A$ will be defective, contradicting the strict majority condition

### 2. Identify all defective chips

Let $g$ be the guaranteed normal chip.

The chips in the final group are already classified by $g$'s reports

For each previously discarded group with $|A|=|B|=k$,
- Test $g$ against the group's original candidate. This determines the status of every chip in $A$
- Test $g$ against each chip in $B$, using at most $k$ additional tests

### 3. Upper bound on the number of tests

For each discarded group of $2k$ chips,
- Phase 1 requires $2k-1$ tests
- Phase 2 requires at most $k+1$ tests

The total is therefore

$$
(2k-1)+(k+1)=3k
$$

Suppose the final group contains $2r$ chips, all discarded groups together contain $2(N-r)$ chips and require at most $3(N-r)$ tests

The final group requires at most $2r-1$ tests when $r\ge 2$, and zero tests when $r=1$. Either case, this is at most $3r-3$.

Hence,

$$
T(2N)\le 3(N-r)+(3r-3)=3N-3
$$

Time complexity is $O(N)$
