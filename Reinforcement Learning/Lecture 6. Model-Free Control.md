With Model-Free control, we make the better policy with unknown MDP

Model Free Control solves these two problems:
- If MDP model is unknown, but experience can be sampled
- MDP model is known, but it is computationally infeasible to use directly, except through sampling

# On and Off Policy Learning

On-Policy Learning
- Direct experience
- Learn to estimate and evaluate a policy $\pi$ from experience obtained from following that policy $\pi$

Off-Policy Learning
- Learn to estimate and evaluate a policy $\pi$ using experience gathered from following a different policy $\pi'$

# Model Free Policy Improvement

With $V(s)$, greedy policy improvement requires model of MDP

$$
\pi'(s)=\underset{a\in\mathcal{A}}{\operatorname{arg\,max}}\mathcal{R}_{s}^{a}+\mathcal{P}^{a}_{ss'}V(s')
$$

With $Q(s,a)$, greedy policy improvement is model-free

$$
\pi'(s)=\underset{a\in\mathcal{A}}{\operatorname{arg\,max}}Q(s,a)
$$

- We can evaluate this, from experience of state and action!

But with greedy policy improvement, sub-optimal policy can be chosen, the similar rollout keeps accumulated again and again.

## $\epsilon$-Greedy Exploration

Simplest idea for ensuring continual exploration

All $m$ actions are tied with non-zero probability

With probability $1-\epsilon$ choose the greedy action, with probability $\epsilon$ choose an action at random

$$
\pi(a|s)=\left\{\begin{array}{cl} \epsilon/m  + (1-\epsilon) & \text{if}\; a^\ast=\underset{a\in\mathcal{A}}{\operatorname{arg\,max}}Q(s,a) \\ \epsilon/m & \text{otherwise} \end{array}\right.
$$

It is proven that $v_{\pi'}(s)\ge v_{\pi}(s)$ for every state $s$

## Greedy in the Limit with Infinite Exploration

If the number of visits for each state goes infinity, the policy converges on a greedy policy

In $\epsilon$-greedy is GLIE if $\epsilon$ reduces to zero at $\epsilon_k = \frac{1}{k}$

## Monte-Carlo Control

For $k^{th}$ episode using $\pi:\{S_1,A_1,R_2,\dots,S_t\}\sim\pi$

For each state $S_t$ and action $A_t$ in the episode,

$$
Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha(G_t-Q(S_t,A_t))
$$

Improve policy based on the new action-value function
- $\epsilon\leftarrow \frac{1}{k}$
- $\pi\leftarrow \epsilon$-greedy(Q)

## SARSA

TD learning has several advantages over MC learning:
- Lower vairance
- Online
- Incomplete sequences

So, SARSA uses $G_t$ as TD target

$$
Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha[R_{t+1}+\gamma Q(S_{t+1},A_{t+1}) -Q(S_t,A_t)]
$$

Here, $Q(S_t,A_t)$ follows $Q(S_{t+1},A_{t+1})$ with same $Q$, so this is on-policy learning

### n-step SARSA

With n-step TD target:

$$
q_{t}^{(n)}=\sum_{n=1}^{T}\gamma^{n-1}R_{t+n} + \gamma^{T}Q(S_{t+T})
$$

Update:

$$
Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha[q_{t}^{(n)} -Q(S_t,A_t)]
$$

## Off-Policy Learning

Evaluate target policy $\pi(a|s)$ to compute $v_\pi(s)$ or $q_\pi(s,a)$ while following behavior policy $\mu(a|s)$

$$
\{S_1,A_1,R_2,\dots,S_T\}\sim\mu
$$

This is useful where:
- Learn from observing humans or other agents
- Re-use experience generated from old policies $\pi_1,\pi_2,\dots,\pi_{t-1}$
- Learn about optimal policy while following exploratory policy
	- Can use the rollouts from several idea and policies

### Importance Sampling

For calculate a function along different probability distribution $P$ and $Q$, we must multiply some ratios on them

$$
\begin{aligned}
\mathbb E_{X\sim P}[f(X)]&=\sum_x P(x)f(x) \\
&=\sum_x Q(x)\frac{P(x)}{Q(x)}f(x) \\
&=\mathbb E_{X\sim Q}\!\left[\frac{P(X)}{Q(X)}f(X)\right].
\end{aligned}
$$

This requires $Q(x)>0$ wherever $P(x)>0$.

#### Importance Sampling for Off-Policy Monte-Carlo

For using $G_t$ generated from $\mu$ to evaluate $\pi$,

$$
\begin{aligned}
G_t^{\pi/\mu}&=\frac{\pi(A_t\mid S_t)}{\mu(A_t\mid S_t)}\frac{\pi(A_{t+1}\mid S_{t+1})}{\mu(A_{t+1}\mid S_{t+1})}\cdots\frac{\pi(A_T\mid S_T)}{\mu(A_T\mid S_T)}\,G_t \\
&=\left(\prod_{k=t}^T\frac{\pi(A_k\mid S_k)}{\mu(A_k\mid S_k)}\right)G_t.
\end{aligned}
$$

Here $T$ indexes the last sampled action.

And update value towards corrected return

$$
V(S_t)\leftarrow V(S_t)+\alpha(G_{t}^{\pi/\mu}-V(S_t))
$$

This has some problems:
- Cannot use if $\mu$ is zero
- Importance Sampling can dramatically increase variance (by exploding or vanishing)

#### Importance Sampling for Off-Policy TD

We can only multiply for one step

$$
V(S_t)\leftarrow V(S_t)+\alpha\left(\frac{\pi(A_t\mid S_t)}{\mu(A_t\mid S_t)}\big[R_{t+1}+\gamma V(S_{t+1})\big]-V(S_t)\right)
$$

Much lower variance than Monte-Carlo importance Sampling

## Q-Learning

This is off-policy TD control

When the MDP changes, the Q-learning update has the same form. New samples reflect the changed transitions and rewards. Continuing to explore and giving recent samples enough weight lets the estimates adapt.

No importance sampling is required

Here, the behavior policy $\mu$ is $\epsilon$-greedy $Q(s,a)$

The target policy $\pi$ is greedy $Q(s, a)$

$$
\pi(S_{t+1})=\underset{a'\in\mathcal{A}}{\operatorname{arg\,max}}Q(S_{t+1},a')
$$

The Q-learning target becomes:

$$
\begin{aligned}
&R_{t+1}+\gamma Q(S_{t+1},A') \\
&\quad=R_{t+1}+\gamma Q\!\left(S_{t+1},\underset{a'}{\operatorname{arg\,max}}\,Q(S_{t+1},a')\right) \\
&\quad=R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a').
\end{aligned}
$$

## Difference between SARSA and Q-Learning

**SARSA** uses TD learning, with target action is chosen with with current policy (epsilon-greedy), Q-value itself is updated with current policy (epsilon-greedy)
- It tends to follow safer path -> have high rewards during episode

**Q-Learning** uses TD learning, with target action is chosen with different policy (greedy), Q-value itself is updated with current policy (epsilon-greedy)
- It tends to follow optimal (dangerous) path -> have low rewards during episode

For fixed epsilon, Sarsa and Q-learning tends to be like this:

![With fixed exploration, SARSA earns a higher return during training than Q-learning in this example](figures/06-cliff-walking-returns.svg)

*Approximate curves redrawn from the lecture example. With $\epsilon=0.1$, SARSA settles near $-25$ per episode and Q-learning near $-50$.*

With $\epsilon=0.1$, exploratory moves can push the agent over the cliff. Q-learning evaluates the greedy next action, so it can favor a route along the edge even while the behavior policy still explores. SARSA accounts for that exploration and can earn more during training when falls are costly. If exploration decays to zero while every state–action pair is visited sufficiently often, both can learn the optimal route.

## Relationship Between DP and TD

| Types of Bellman Equation                   | Full Backup (DP)            | Sample Backup (TD) |
| ------------------------------------------- | --------------------------- | ------------------ |
| Bellman Expectation Equation for $V_\pi(s)$ | Iterative Policy Evaluation | TD learning        |
| Bellman Expectation Equation for $q_\pi(s)$ | Q-Policy Iteration          | SARSA              |
| Bellman Optimality Equation for $q_\pi(s)$  | Q-Value Iteration           | Q-Learning         |

## Maximization Bias

Q-learning selects the largest of several noisy estimates. An action with a positive estimation error is more likely to win the comparison, so its estimate can make the TD target too high. Adding the same offset to every action in one state leaves their ordering unchanged. Uneven errors can make a suboptimal action look best.

### Double Q-Learning

Using two Q-function $Q_1$ and $Q_2$ for TD target:
- One estimate to select the max action $a^\ast=\underset{a}{\operatorname{arg\,max}}Q_1(s,a)$
- One estimate the value of $Q_2(s,a^\ast)$

With probability $1/2$, update $Q_1$ using $Q_2$ for evaluation.

$$
\begin{aligned}
a_1^\ast&=\underset a{\operatorname{arg\,max}}\ Q_1(S',a), \\
Q_1(S,A)&\leftarrow Q_1(S,A)+\alpha\big[R+\gamma Q_2(S',a_1^\ast)-Q_1(S,A)\big].
\end{aligned}
$$

Otherwise, update $Q_2$ using $Q_1$ for evaluation.

$$
\begin{aligned}
a_2^\ast&=\underset a{\operatorname{arg\,max}}\ Q_2(S',a), \\
Q_2(S,A)&\leftarrow Q_2(S,A)+\alpha\big[R+\gamma Q_1(S',a_2^\ast)-Q_2(S,A)\big].
\end{aligned}
$$

In either case, set $S\leftarrow S'$.

More than two estimates can also stabilize learning. Some methods use the smaller of two estimates for the same state–action pair to limit overestimation. Double Q-learning separates action selection from evaluation by alternating the roles of the two estimators.
