# Dynamic Programming

Solving a complex problem by breaking it into smaller overlapping subproblems
- Divide the original problem into smaller subproblems
- Solve each subproblem once
- Store and reuse the solution
- Combine subproblem solutions to solve the original problem

## Requirements of Dynamic Programming

Dynamic programming is a general method for problems with two key properties:

**Optimal Substructure**
- An optimal solution can be constructed from optimal solutions to subproblems
- If any subproblem were solved optimally, the overall solution could also be improved

**Overlapping Subproblems**
- The same subproblems recur many times
- Their solutions can be stored and reused

Here, **Markov Decision Process** satisfy both properties:
- Bellman equation gives recursive decomposition
- Value function stores and reuses solutions

## Planning by Dynamic Programing

Assume that we have full knowledge of the MDP

For **prediction** (evaluation):
- Input: MDP $\left<\mathcal{S},\mathcal{A},\mathcal{P},\mathcal{R},\gamma \right>$ and policy $\pi$
- Output: Value function $v_\pi$

For **control** (improvement):
- Input: MDP $\left<\mathcal{S},\mathcal{A},\mathcal{P},\mathcal{R},\gamma\right>$ and policy $\pi$
- Output: optimal value function $v_\ast$ and optimal policy $\pi_\ast$

## Iterative Policy Evaluation

At each iteration $k+1$,
For all states $s\in \mathcal{S}$,
Update $v_{k+1}(s)$ from $v_k(s')$
With:

$$
\begin{aligned}
v_{k+1}(s)&\doteq\mathbb E_\pi[R_{t+1}+\gamma v_k(S_{t+1})\mid S_t=s] \\
&=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\big[r+\gamma v_k(s')\big].
\end{aligned}
$$

Here, $v_k$ converge to $v_\pi$ as $k\to\infty$

### Policy Iteration

Given a policy $\pi$,
- Evaluate the value function of policy $\pi$

$$
v_\pi(s)=\mathbb{E}[R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}+\dots|S_t=s]
$$

- Improve the policy by acting greedily with $v_\pi$

$$
\pi'=greedy(v_\pi)
$$

The policy iteration always converges to optimal policy $\pi^\ast$

#### Policy Improvement

Consider a deterministic policy $a=\pi(s)$

We can improve the policy by acting greedily:

$$
\pi'=greedy(v_\pi)=\underset{a\in\mathcal{A}}{\operatorname{arg\,max}}q_\pi(s,a)
$$

Here, policy improvement is guaranteed.

$$
v_{\pi'}(s)\ge v_\pi(s)
$$

If improvement is stopped,

$$
q_\pi(s,\pi'(s))=\max_{a\in\mathcal{A}}q_\pi(s,a)=q_\pi(s,\pi(s))=v_\pi(s)
$$

The bellman optimality equation has been satisfied:

$$
v_\pi(s)=\max_{a\in\mathcal{A}}q_\pi(s,a)
$$

---

So, the policy iteration algorithm is separated into two parts:
1. Policy Evaluation for current policy (also be called as bellman backup)
2. Policy Improvement with choosing maximum $a$ of $q_\pi(s,a)$ values for each state

## Value Iteration

To find optimal policy, we just iterate policy evaluation with one sweep (just one evaluation)

From update $v_{k+1}(s)$ from $v_k(s')$,

$$
\begin{aligned}
v_{k+1}(s)&\doteq\max_a\mathbb E[R_{t+1}+\gamma v_k(S_{t+1})\mid S_t=s,A_t=a] \\
&=\max_a\sum_{s',r}p(s',r\mid s,a)\big[r+\gamma v_k(s')\big].
\end{aligned}
$$

Here, the policy is implicitly updated with:

$$
\pi(s)=\underset{a\in\mathcal{A}}{\operatorname{arg\,max}}\sum_{s',r}p(s',r|s,a)\left[r+\gamma v_k(s')\right]
$$

## Summary

Algorithm are based on state-value function $v_\pi(s)$ or $v_\ast(s)$: Policy Iteration
- Complexity is $\mathcal{O}(mn^2)$ per iteration, $m$ actions, $n$ states

Can apply to action-state-value function $q_\pi(s,a)$ or $q_\ast(s,a)$: Value Iteration
- For naive approach, complexity $\mathcal{O}(m^2n^2)$
- For evaluating $q\pi(s,a)$ for each $s\in\mathcal{S}$ and $a\in\mathcal{A}$ first, complexity $\mathcal{O}(mn^2)$
