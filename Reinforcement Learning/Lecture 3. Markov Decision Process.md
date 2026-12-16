# Markov Decision Process (MDP)

MDP formally describe an environment for reinforcement learning, where the environment is fully observable
- Establishes Markov Property

Almost all RL problems can be formalized as MDPs:
- Optimal control primarily deals with MDPs
- Partially observable problems can be converted into MDPs

## Markov Process

A markov process is a memoryless random prcoess; *i.e. a sequence of random state $S_1, S_2,\dots$ with the Markov property*

A Markov Process is a tuple $\left<\mathcal{S}, \mathcal{P}\right>$
- $\mathcal{S}$ is finite set of states
- $\mathcal{P}$ is a state transition probability matrix

$$
\mathcal{P}_{ss'}=P[S_{t+1}=s'|S_t=s]
$$

State transition matrix $P$ denotes transition probabilities from all state $s$ to all successor states $s'$

$$
\mathcal P=\begin{bmatrix}
\mathcal P_{11}&\cdots&\mathcal P_{1n}\\
\vdots&\ddots&\vdots\\
\mathcal P_{n1}&\cdots&\mathcal P_{nn}
\end{bmatrix}
$$

Row $i$ gives the probabilities of moving **from** state $i$ **to** each column state $j$.

## Markov Reward Process

A Markov Reward Process is a tuple $\left<\mathcal{S}, \mathcal{P},\mathcal{R},\gamma \right>$
- $\mathcal{S}$ is finite set of states
- $\mathcal{P}$ is a state transition probability matrix

$$
\mathcal{P}_{ss'}=P[S_{t+1}=s'|S_t=s]
$$

- $\mathcal{R}$ is a reward function, $\mathcal{R}_s = E[R_{t+1}|S_t=s]$
- $\gamma$ is a discount factor, $\gamma\in [0, 1]$

### Return

The Return $G_t$ is the total discounted reward from time-step $t$

$$
G_t = R_{t+1} + \gamma R_{t+2}+\cdots = \sum_{k=t+1}^{T}\gamma^{k-t-1}R_k
$$

- Here, discount factor $\gamma\in[0, 1]$ is the present value of future rewards
- The value of receiving reward $R$ after $k+1$ time-steps is $r^kR$
- This values immediate reward more than delayed reward
	- $\gamma$ close to 0 leads "myopic" evaluation, tends to be greedy
	- $\gamma$ close to 1 leads "far-sighted" evaluation

#### Why Do We Discount?

Makes returns finite in continuing tasks

Makes bellman updates mathematically well-behaved

To control $\gamma$ -> gives value on future or shorter evaluation

For finite episodic tasks, $\gamma=1$ is appropriate when all rewards should be valued equally over time

## Value Function

The state value function $v(s)$ of an MRP is the expected return starting from state $s$

$$
v(s)=\mathbb{E}[G_t|S_t=s]
$$

## Bellman Equation for MRPs

The value function can be divided into two parts:
- Immediate reward $R_{t+1}$
- Discounted value of successor state $\gamma V(S_{t+1})$

$$
\begin{aligned}
v(s)&=\mathbb E[G_t\mid S_t=s] \\
&=\mathbb E[R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}+\cdots\mid S_t=s] \\
&=\mathbb E[R_{t+1}+\gamma(R_{t+2}+\gamma R_{t+3}+\cdots)\mid S_t=s] \\
&=\mathbb E[R_{t+1}+\gamma G_{t+1}\mid S_t=s] \\
&=\mathbb E[R_{t+1}+\gamma v(S_{t+1})\mid S_t=s].
\end{aligned}
$$

$$
v(s) = \mathcal{R}_s+\gamma\sum_{s'\in\mathcal{S}}\mathcal{P}_{ss'}v(s')
$$

### Bellman Equation in Matrix Form

$$
V = R + \gamma PV
$$

$$
\begin{bmatrix}v(1)\\ \vdots\\ v(n)\end{bmatrix}=\begin{bmatrix}\mathcal R_1\\ \vdots\\ \mathcal R_n\end{bmatrix}+\gamma\begin{bmatrix}
\mathcal P_{11}&\cdots&\mathcal P_{1n}\\
\vdots&\ddots&\vdots\\
\mathcal P_{n1}&\cdots&\mathcal P_{nn}
\end{bmatrix}\begin{bmatrix}v(1)\\ \vdots\\ v(n)\end{bmatrix}
$$

#### Solving the Bellman Equation

For calculating optimal value function,

$$
v = (I-\gamma\mathcal{P})^{-1}\mathcal{R}
$$

It can be solved directly with transition probability and reward for each state:
- Computational complexity is $\mathcal{O}(N^3)$

There are many iterative methods for large MRP to calculate v:
- Dynamic Programming
- Monte-Carlo Evaluation
- Temporal-Difference Learning

## Markov Decision Process

A Markov Decision Process (MDP) is a Markov Reward Process with actions

A Markov Reward Process is a tuple $\left<\mathcal{S},\mathcal{A}, \mathcal{P},\mathcal{R},\gamma \right>$
- $\mathcal{S}$ is finite set of states
- $\mathcal{P}$ is a state transition probability matrix with action $a$

$$
\mathcal{P}_{ss'}^{a}=P[S_{t+1}=s'|S_t=s,A_t=a]
$$

- $\mathcal{R}$ is a reward function, $\mathcal{R}_s^a = E[R_{t+1}|S_t=s, A_t=a]$
- $\gamma$ is a discount factor, $\gamma\in [0, 1]$

### Policies

A policy $\pi$ is a distribution over actions given states:

$$
\pi(a|s)=\mathbb{P}[A_t=a|S_t=s]
$$

MDP policies depend on the current state, not the history

### Action-Value Function

$$
q_\pi(s,a)=\mathbb{E}_\pi[G_t|S_t=s,A_t=a]
$$

## Bellman Expectation Equation

$$
v_\pi(s)=\mathbb{E}_\pi[R_{t+1}+\gamma v_\pi(S_{t+1})|S_t=s]
$$

$$
q_\pi(s,a)=\mathbb{E}_\pi[R_{t+1}+\gamma q_\pi(S_{t+1},A_{t+1})|S_t=s,A_t=a]
$$

For conversion,

$$
v_\pi(s)=\sum_{a\in\mathcal{A}}\pi(a|s)q_\pi(s,a)
$$

$$
q_\pi(s,a)=\sum_{s'\in\mathcal{S},r\in\mathcal{R}}P(s',r|s,a)[r+\gamma v_\pi(s')]
$$

Substitute $q_\pi$ and $v_\pi$ with each other,

$$
v_\pi(s)=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\big[r+\gamma v_\pi(s')\big]
$$

$$
q_\pi(s,a)=\sum_{s',r}p(s',r\mid s,a)\left[r+\gamma\sum_{a'}\pi(a'\mid s')q_\pi(s',a')\right]
$$

## Optimal Value Function

The optimal value function specifies the best possible value function in given MDP

An MDP is "solved" when we know the optimal value function

The optimal state-value function $v_\ast(s)$ is the maximum value function over all policies:

$$
v_\ast(s)=\max_\pi v_\pi(s)
$$

Equivalently, the optimal action-state-value function $q_\ast(s)$ is the maximum action-value function over all policies:

$$
q_\ast(s,a)=\max_\pi q_\pi(s, a)
$$

### Compare Two Value Functions

$\pi$ is said to be better than or equal to a policy $\pi'$ if for every state, the value of $v_\pi(s)\ge v_{\pi'}(s)$

$$
\forall s\in\mathcal{S},v_\pi(s)\ge v_{\pi'}(s)\longrightarrow\pi\ge\pi'
$$

## Bellman Optimality Equation

If below is satisfied, $v_\pi(s)=v_\ast(s)$

$$
v_\ast(s)=\max_a q_\ast(s,a)
$$

$$
q_\ast(s,a)=\sum_{s',r}P(s',r|s,a)[r+\gamma v_\ast(s')]
$$

With substitute each other,

$$
v_\ast(s)=\max_a\sum_{s',r}p(s',r\mid s,a)\big[r+\gamma v_\ast(s')\big]
$$

$$
q_\ast(s,a)=\sum_{s',r}p(s',r\mid s,a)\left[r+\gamma\max_{a'}q_\ast(s',a')\right]
$$

### Solving the Bellman Optimality Equation

Bellman optimality equation is non-linear (due to max operation)

No closed form solution in general

Many iterative solution methods:
- Policy Iteration
- Value Iteration
- SARSA
- Q-Learning

### Finding an Optimal Policy

An optimal policy can be found by maximizing over $q_\ast(s,a)$

$$
\pi_\ast(a|s)=\left\{\begin{array}{cl} 1 & \text{if}\; a=\underset{a\in\mathcal{A}}{\operatorname{arg\,max}}q_\ast(s,a) \\ 0  & \text{otherwise} \end{array}\right.
$$

If we know $q_\ast(s,a)$, we have the optimal policy
