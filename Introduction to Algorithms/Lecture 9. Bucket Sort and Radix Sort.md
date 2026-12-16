# Bucket Sort

Insert every entries of array into memory, read the occupied element of the array

The runtime is $\Theta(n)$

## Counting Sort

Count the occurrence of each element

Always requires $\Theta(m)$ memory

Runtime is $\Theta(n+m)$

# Radix Sort

Comparing digit by digit

With binary representation, we can use two array to implement this

## Method

Use two array

Fill into another array:
- Fill from left side if the current position of number is 0
- Fill from right side if the current position of number is 1

Recursively fill to the another array, with above rule
- When filling, first read left side, read all of 0s
- Second, read from right side, read all of 1s

When it is all sorted, copy back with swapping second half
- First read left side, read all of 0s
- Second read right side, read all of 1s

## Time Complexity

$m$ is number of buckets, $\Theta(n+m)$

With range $m$, requires $\left\lfloor \log_2(m)+1 \right\rfloor$
- $\Theta(n\lg(m))$ where $m$ is range

$\Theta(n)$ memories for queues
