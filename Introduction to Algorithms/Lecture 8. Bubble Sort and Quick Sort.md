# Bubble Sort

Bubble sort is sorting the largest element into the last of the array, and so on.

It has a simple idea, but significantly worse than insertion sort

## Implementation

1. Each pass, compare adjacent item, if front one is bigger than bottom one, swap them, to the last of the array.
2. Repeat this pass $n-1$ times

Every pass takes $n-1$,

$$
\sum_{k=1}^{n-1}(n-k) = \frac{n(n-1)}{2}=\Theta(n^2)
$$

# Quicksort

Recursive algorithm to take a pivot and divide the two: less than pivot, larger than pivot

## Naive Algorithm

In the best case, the pivot will split the list into two equal sub-lists:

$$
\Theta(n\lg n)
$$

In the worst case, the pivot will split the list by one of each step:

$$
T(n) = T(n-1)+\Theta(n)=\Theta(n^2)
$$

## Median of Three

The median value is the best way to split the array,
- **the approximation**: choose the median of the first, middle, and last entries in the list

Let's assume that median of three algorithm split the array $a$ and $1 - a$ ratio, where $a\in (0, 1)$

Let $b=\max(a, 1-a)$, the time complexity becomes $T(n) = O(n\log_{1/b}n)$

## Inplace Quick Sort

To split the array with pivot, we use hoare's partition scheme.

1. Choose pivot with algorithm (median of three, random, last or first, ...)
2. Swap the last element and the pivot
3. Use two pointers: one from first, one from last - 1
	1. Start from the left: stops when current number is bigger than pivot
	2. Start from the right: stops when current number is less than pivot
	3. Swap the two pivot element, go on
4. Stops when left pointer index exceeds right pointer index
5. Swap the left pointer with pivot
6. Do quicksort for $[0, \mathrm{pivot})$, $(\mathrm{pivot}, \mathrm{last}]$ recursively

We can use insertion sort when the array is small enough to reduce function call overhead.

---

The memory use is
- Best case: $\Theta(\lg n)$ ($\lg n$ function stacks)
- Worst case: $\Theta(n)$ ($n$ function stacks)

---

**Summary**

| Complexity | Average Run Time  | Worst-case Run Time | Average Memory  | Worst-case Memory |
| ---------- | ----------------- | ------------------- | --------------- | ----------------- |
| Heap sort  | $\Theta(n \lg n)$ | $\Theta(n \lg n)$   | $\Theta(1)$     | $\Theta(1)$       |
| Merge sort | $\Theta(n\lg n)$  | $\Theta(n\lg n)$    | $\Theta(n)$     | $\Theta(n)$       |
| Quicksort  | $\Theta(n\lg n)$  | $\Theta(n^2)$       | $\Theta(\lg n)$ | $\Theta(n)$       |
