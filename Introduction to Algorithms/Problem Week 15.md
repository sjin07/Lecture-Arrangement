# N puzzle

With N-puzzle, we can find the solution with graph search

The state takes $(N+1)!/2$ vertices visit

With A\* search with following heuristics,
- Discrete distance -> bad
- Hamming distance -> bad (maximum distance is N + 1)
- Manhattan distance -> good

# P and NP problem

# Class P

Class P consist of problems can be solved in polynomial time by deterministic algorithm

Here, P is **tractable**

## Class NP

Class NP stands for non-deterministic polynomial time

If the problem can be verified in polynomial time, it is NP

$P\subseteq NP$, because any solution in P can be verified by its own algorithm

## Decision and Optimization problem

**Decision problem**: whether this answer is right or not
**Optimization problem**: finding the best solution

For example, TSP problem
- **optimization form**: what is the least weight hamiltonian cycle?
- **decision form**: is there a hamiltonian cycle of weight no greater than K?

Decision version of TSP is **NP** but optimization version of TSP is **not NP**, because it requires all search

## NP-hard

A problem is in **NP-hard**
- At least as hard as any problem in NP
- Any problem in NP can be reduced to NP-hard in polynomial time

**Np-hard** problems are not required to be in **NP**

### Polynomial Reduction

If a NP-hard problem can be reduced into another problem, that problem is also NP-hard

## NP-complete

A problem is **NP-complete** if
- It is **NP**
- It is **NP-hard**

To prove a problem is **NP-complete**,
- Show the problem is in NP
- Reduction from a known NP-hard problem

### SAT problem

Given a boolean expression, is there any one combination of values of the boolean variables such that the expression is true?

There is $2^n$ possible cases, but it can be verifiable in linear time

**SAT** is NP, because it can be verifiable in linear time
**SAT** is NP-hard, because every problem in NP can be reduced to SAT in polynomial time
- Every verification algorithm in NP can be written in a sequence of AND, OR, NOT operation, thus every algorithm in NP can be reduced in SAT in polynomial time

#### 3-SAT problem

SAT can be reduced to 3-SAT in polynomial time

**1. Clauses with fewer than three literals**
- Repeat literals

**2. Clauses with exactly three literals**
- Leave them unchanged

**3. Clauses with more than three literals**
- Introduce fresh variables to split long clauses

$$
(a\vee b\vee c\vee d)
$$

becomes

$$
(a\vee b\vee y)\wedge (\neg y\vee c\vee d)
$$

They are equivalent

Thus, 3-SAT is NP-hard and NP → NP-complete
