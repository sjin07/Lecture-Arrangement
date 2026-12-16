# Dynamic Programming

Dynamic programming requires two conditions:
- **Optimal Substructure**: higher level solution can be obtained from lower level substructure
- **Overlapping Sub-problems**: optimal solution of subproblem must be reoccured

## Top-Down Approach

Divide and conquer like

Recursive function call

## Bottom-Up Approach

For-loop or while-loop

Fill from the bottom

# Applications

## Matrix Chain Multiplication

Without dynamic programming: it takes $\Theta(3^n)$

With dp,

$$
dp[i,j]=\min_{i\le k<j} \left(dp[i,k]+dp[k+1,j]+p_{i-1}p_kp_j\right).
$$

- $O(n^3)$ time complexity
- $O(n^2)$ space complexity

## Weighted Interval Scheduling

For each interval $i$, let $p(i)$ be the index of the last earlier interval that vinishes at or before $i$ starts

Let $D[i]$ be maximum total value using the first $i$ intervals. With $D[0] = 0$,

$$
D[i]=\max\bigl(D[i-1],\;v_i+D[p(i)]\bigr).
$$

Sorting and finding all predecessors take $O(n\log{n})$

Filling DP table takes $O(n)$

## 0/1 Knapsack

For $n$ items and integer capacity $W$, let $K[i,c]$ be the maximum value using the first $i$ items with capacity $c$. Start with $K[0, c] = 0$ for every capacity

For an item with weight $w_i$ and value $v_i$, use

$$
K[i,c]=\max\bigl(K[i-1,c],\;v_i+K[i-1,c-w_i]\bigr).
$$

The full table uses $O(nW)$ space and time
