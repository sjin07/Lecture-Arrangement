# Connectivity

Match the ends of $N$ wires between two distant buildings using continuity tests with a battery, a bulb, and temporary connections. The cost is the number of trips between buildings.

## Solution

### Constant Time Solution

Create pairs of wires on one side and then connect those pairs into a single identifiable chain on the other side

Label all terminals $A_1,\dots, A_N$ from A
- If $N$ is even, leave two terminals unconnected
- If $N$ is odd, leave one terminal unconnected
- Pair all remaining terminals

For example, connect with $A_1-A_2$, $A_3-A_4$, ... remaining $A_N$ or $A_N,A_{N-1}$ not connected

Travel from A to B, travel 1

Using the battery and light build, check pairs of terminals at B

There are $\left\lfloor \frac{N-1}{2} \right\rfloor$ pairs, can be determined at B
- Let those pairs are: $P_1, P_2,\dots$, unconnected terminal $U_1, U_2$
- The first one is $K_1$, second one is $L_1$ in the pair $P_1$

Choose one unconnected terminal as the starting point.

Make the temporary connections at B:
- Connect $U_1$ to $K_1$
- Connect $L_1$ to $K_2$
- Connect $L_2$ to $K_3$
- and so on, remaining $L_{\left\lfloor \frac{N-1}{2} \right\rfloor}, U_2$

Travel from B to A, travel 2

Using the battery and light bulb, discover the new connections created by the temporary wires at B

We can connect each pair and identify what to what

### 2. Logarithmic-Time solution

Assign binary tags for each terminal of $A$,
- $A_i = i_{(2)}$

Round 1, identify bit 0

At building A, connect all terminals whose bit 0 is 1 together

Travel to B, find the bit 0 is 1

Unconnected lightbulbs are bit 0 is 0

Travel B to A, remove the temporary connections

Round 2, identify bit 1

At building A, connect all terminals whose bit 1 is 1 together

Travel to B, find the bit 1 is 1

Unconnected lightbulbs are bit 1 is 0

And so on, to identify all bit-level of terminals, we can uniquely identify each from A to B
