# 1. Hiring

Count applicants who are strictly worse than another applicant on both attributes.

**Skyline Algorithm**
1. First, sort the entries in decreasing order of $a$ and `count = 0`
2. For iterate from the first element, store `max_bi` if current `b_i` is bigger than `max_bi`
	1. If `b_i` is less than `max_bi`, `count += 1`
3. Return `count`

**Time Complexity**
- Best: $\Theta(n\log n)$
- Average: $\Theta(n\log n)$
- Worst: $\Theta(n\log n)$

For three attributes: $a_i, b_i, c_i$,
```Pascal
countExcluded(P):
    compress b-values into descending ranks
    sort P by decreasing a

    T = empty prefix-maximum Fenwick tree
    excluded = 0

    for each group G of entries with equal a:
        for each entry p in G:
            r = rank(p.b)
            if T.prefixMax(r - 1) > p.c:
                excluded += 1

        for each entry p in G:
            T.updateMax(rank(p.b), p.c)

    return excluded
```

Here, the best, worst, average case of time complexity is same, $\Theta(n\log n)$
- `T.prefixMax(r - 1)` and `T.updateMax(rank(p.b), p.c)` can be done in $\Theta(\log n)$ time with fenwick tree

# 2. $k$-Smallest Numbers

Select the smallest $k$ of $n$ values when $k\ll n$.

**Binary Max Heap**
1. Make a binary max heap
2. For iterate the array and for the each element,
	1. If the heap size is less than $k$, insert the element
	2. If the heap size ls $k$,
		1. If the element is greater than the top of max heap, skip
		2. If the element is less than the top of max heap, pop the max heap and insert the element

**Time Complexity**
- Best: $\Theta(n)$
- Average: $\Theta(n\log k)$
- Worst: $\Theta(n\log k)$

**Median of Medians Algorithm**
1. Divide the original array with 5 elements
2. Find the median of each group -> $\Theta(n)$
3. Recursively find the median of the groups, use it as a pivot
4. Partition the array less than the pivot and greater than the pivot
	1. If $k$ is less than pivot, search the pivot in the left array
	2. If $k$ is greater than pivot, search the pivot in the right array
	3. If $k$ is equal to the pivot, read the element

**Time Complexity**
- Best: $\Theta(n)$
- Average: $\Theta(n)$
- Worst: $\Theta(n)$
