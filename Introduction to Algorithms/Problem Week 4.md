# 1. Finding $k$

Find one occurrence of $k$ in an $N\times N$ matrix with nondecreasing rows and columns, using as few probes as possible.

**Staircase Search Algorithm**
1. Starts with top-right corner, which guarantee the in the same row, it is the most greatest and in the same column, it is the smallest
2. If $A(i, j)<tar$, we can discard all numbers of the current row, move downward: $i\leftarrow i+1$
3. If $A(i, j)>tar$, we can discard all numbers of the current column, move left: $j\leftarrow j - 1$
4. If $A(i, j)=tar$, search is ended
5. If $i\ge M \text{ or } j<0$, search is ended and $tar$ doesn't exist in the array

**Optimal Time Complexity**
- Best: $\Theta(1)$
- Average: $\Theta(n + m)$
- Worst: $\Theta(n + m)$

# 2. Matrix Addition

Apply $N$ rectangular updates to an $N\times N$ matrix. A direct implementation visits every cell in the updated rectangle.
```pascal
for k = 1 to N do
	read(R1, R2, C1, C2, V)
	for i = R1 to R2 do
		for j = C1 to C2 do
			A[i, j] = A[i, j] + V
		end
	end
end
```

Each operation specifies fresh row and column bounds and an increment $V$.

**2D Difference Array**
1. Make another array has the same size of original array $A'$, for indexing out of boundary always returns 0
2. For each $R_1, R_2, C_1, C_2, V$, `A'[R1, C1] += V`, `A'[R1, C2 + 1] -= V`, `A'[R2 + 1, C1] -= V`, `A'[R2 + 1, C2 + 1] += V`
3. Use prefix sum method: for `i = 1 to N`, `j = 1 to N`, `A'[i, j] += A'[i - 1, j] + A'[i, j - 1] - A'[i - 1, j - 1]`, Add `A[i, j] = A'[i, j]`

**Optimal Time Complexity**
- Best: $\Theta(N^2)$
- Average: $\Theta(N^2)$
- Worst: $\Theta(N^2)$
