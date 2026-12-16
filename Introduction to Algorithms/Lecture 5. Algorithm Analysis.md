The goal of algorithm analysis is to take a block of code and determine the asymptotic run time or asymptotic memory requirements based on various parameters

Merge sort requires $\Theta(n\log n)$ time and $\Theta(n)$ additional memory with array size $n$

Binary search runs in $\Theta(\lg n)$ time

# Machine Instructions

Given any proccesor, it is capable of performing only a limited number of operations (instructions)

Any instruction runs in a fixed amount of time (an integer number of CPU cycles)

Assembly language has an almost one-to-one translation to machine instructions
- Assembly language is a low-level programming language

Other programming languages are higher-level:
- Fortran, Pascal, MATLAB, Java, C++, C#, ..

The word 'high' refers to the level of abstraction
- Java, C++, C# have abstractions such as "object-oriented"
- MATLAB and Fortran have operations requires a lot of machine instructions
	- *e.g.* `1.27^2.9` or `1.27 ** 2.9`

The C programming language can be refered to as a mid-level programming language
- It directly access to memory
- There is abstraction, but the language is closely tied to the standard capabilities
- There is a closer relationship between operators and machine instructors

## Operators

Each operation requires a fixed number of cycles

The cost model here counts each operation below as $\Theta(1)$ for fixed-size operands.

![Primitive operations in the unit-cost model, from memory access to allocation](figures/05-primitive-operations.svg)

Here, memory allocation and deallocation are the slowest by a significant factor

The constructor and destructor call may not run in $\Theta(1)$ time

# Conditional Statements

For conditional statements, 
- Some cases which statement must be run or which statement doesn't
- Some cases the conditional statements happen with some probability or determined by input sequence

## Condition-Controlled Loops

For $n$-iteration of for loop,
```C++
for (int i = 0; i < n; ++i){
	// the code with f(n) 
}
```
- Here, the time complexity is $\Theta(nf(n))$

Assume that there are no break or return statements in loop, the runtime is $\Omega(n)$

If the body is $O(f(n))$, the runtime of the loop is $O(nf(n))$

### Repetition Statements

If the body depends on the variable, then the runtime of
```C++
for (int i = 0; i < n; ++i){
	// code which is \Theta(f(i, n))
}
```

is $\Theta\left(1+\sum_{i=0}^{n-1}(1+f(i, n)\right)$

If the body is $O(f(i, n))$, the result is $O\left(1+\sum_{i=0}^{n-1}(1+f(i, n))\right)$

# Switch-Case Statement and If-Else Statement

If-else statement must observe the comparison sequentially, which is $O(n)$

Switch-Case Statement, the compiler can make a jump table which can jump into direct code with $O(1)$

# Serial Statements

For given array,
- Searching for the maximum entry must observe til the end, which is $\Theta(n)$
- Searching for a particular entry may end earlier, which is $O(n)$

If the leading term is $\Theta$, the result must be $\Theta$

If the leading term is $O$, the result must be $O$

# Functions

A subroutine of function can be called from anywhere, we must prepare some environment
- We assume the overhead of function call and to return is $\Theta(1)$

For a given function $f(n)$, the corresponding runtime is $T_f(n)$

**Task**: Factorial, Insertion sort, Binary search, Merge sort prove

## Recursion Tree

With recurrence relation, we can draw a recursion tree and prove the asymptotic analysis

For example, the recursion tree of merge sort is like this.

$$
T(n)=\begin{cases}
c & \text{if } n=1,\\
2T(n/2)+cn & \text{if } n>1.
\end{cases}
$$

![Each level of the merge sort recursion tree costs cn and the final level contains n leaves](figures/05-merge-sort-recursion.svg)

$$
2^i\cdot c\frac{n}{2^i}=cn,\qquad 0\le i\le \lg n
$$

**Task**: Prove merge sort time complexity with recursion tree
# Master's Theorem

Given a recurrence relation

$$
T(n)=aT(n/b)+f(n),\quad a\ge 1,b\gt 1, f(n)>0 (\text{for }n\gt n_0)
$$

If $f(n) = O(n^{\log_b{a-\epsilon}})$ for some constant $\epsilon\gt 0$, then $T(n)=\Theta(n^{\log_ba})$

If $f(n)=\Theta(n^{\log_ba})$, then $T(n)=\Theta(n^{log_ba}\lg n)$

If $f(n) = \Omega(n^{\log_ba+\epsilon})$ for some constant $\epsilon > 0$, and if $af(n/b)\le cf(n)$ for some constant $c<1$ and all sufficiently large $n$, then $T(n)=\Theta(f(n))$

**Task**: Master's theorem applied on:
1. $T(n)=2T(n/2)+\Theta(n)$
2. $T(n)=9T(n/3)+n$
3. $T(n)=T(2n/3)+1$
4. $T(n)=3T(n/4)+n\lg n$
