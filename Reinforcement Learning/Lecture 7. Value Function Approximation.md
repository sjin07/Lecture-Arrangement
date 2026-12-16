Limitation of Q-learning using a Q-Table
- We have to make a data for every state-action pair
- For large-scale problem, we can't make those

# Value Function Approximation

Problem with large MDPs:
- There are too many states or actions to store in memory
- It is too slow to learn the value of each state individually

Solution for large MDPs:
- Estimate value function with function approximation (with parameterized function)

$$
\hat{v}(s,w)\simeq v_\pi(s)
$$

$$
\hat{q}(s,a,w)\simeq q_\pi(s,a)
$$

## Benefits of Approximation

Compact representation that generalizes across state or state and actions
- Reduce memory needed to store
- Reduce experience needed to explore
- Reduce computation needed to compute
- Can learn for continuous state

## Feature-Based Representations

Describe a state using a vector of features (properties)
- *e.g. distance to closest ghost, distance to closest dot, number of ghosts, ...*

Made from hand-crafted:
- **Pros**
	- Train is very efficient
- **Cons**
	- Feature-based may not be optimal or useful
	- Need a domain knowledge

### Linear Value Function Approximation

Represent value function by a linear combination of features

$$
\hat v(S,\mathbf w)=\mathbf x(S)^\top\mathbf w=\sum_{j=1}^{n}x_j(S)w_j
$$

Find parameter vector $w$ minimizing mean-squared error between approximate $\hat{V}(s,w)$ and true value $V(s)$

$$
J(\mathbf w)=\mathbb E_\pi\!\left[\big(v_\pi(S)-\hat v(S,\mathbf w)\big)^2\right]
$$

With gradient descent:

$$
\begin{aligned}
\Delta\mathbf w&=-\tfrac12\alpha\nabla_{\mathbf w}J(\mathbf w) \\
&=\alpha\mathbb E_\pi\!\left[\big(v_\pi(S)-\hat v(S,\mathbf w)\big)\nabla_{\mathbf w}\hat v(S,\mathbf w)\right].
\end{aligned}
$$

It is same to apply on Action-Value function too

Since we don't know the true value function $v_\pi$ generally, we use the target:
we substitute a target for $v_\pi(s)$
- For **MC**, the target is the return $G_t$

$$
\Delta\mathbf w=\alpha\big(G_t-\hat v(S_t,\mathbf w)\big)\nabla_{\mathbf w}\hat v(S_t,\mathbf w)
$$

- For **TD**, the target is 1-step **TD** target $R_{t+1}+\gamma \hat{V}(S_{t+1},w)$

$$
\Delta\mathbf w=\alpha\big(R_{t+1}+\gamma\hat v(S_{t+1},\mathbf w)-\hat v(S_t,\mathbf w)\big)\nabla_{\mathbf w}\hat v(S_t,\mathbf w)
$$

With this value-function approximation, we can approximate policy evauluation $\hat{q}(s,a,w)\simeq q_\pi$, we can do policy improvement with $\epsilon$-greedy policy improvement

## Type of Value Function Approximation

There are three types of the approximation:
- For state $s$, predict $\hat{v}(s,w)$
- For state $s$ and action $a$, predict $\hat{q}(s,a,w)$
- For state $s$, predict all $q$ function and action pair $\hat{q}(s,a_1,w), \hat{q}(s,a_2,w),\dots, \hat{q}(s,a_m,w)$
	- Most Common!

![Three ways to map states or state–action pairs to scalar or vector outputs](figures/07-value-approximators.svg)

$$
\begin{aligned}
s&\mapsto\hat v(s,\mathbf w), \\
(s,a)&\mapsto\hat q(s,a,\mathbf w), \\
s&\mapsto\big(\hat q(s,a_1,\mathbf w),\dots,\hat q(s,a_m,\mathbf w)\big).
\end{aligned}
$$

# Deep Q Network

For **Deep Reinforcement Learning**, use deep neural networks to represent:
- **Value function**
- **Policy**
- **Model** (environment model)

Here, DQN represent **Value function** and optimize loss function by stochastic gradient descent (SGD)

## Deep Q-Networks (DQNs)

Represent state-action value function by Q-network with weights $w$

![A shared network maps state features to action values, one output per available action](figures/07-q-network.svg)

$$
S_t\longmapsto\big(\hat q(S_t,a_1;\mathbf w),\ldots,\hat q(S_t,a_m;\mathbf w)\big)
$$

With loss function:

$$
J(\mathbf w)=\mathbb E_\pi\!\left[\left(\underbrace{R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,\mathbf w)}_{\text{target from }S_{t+1}}-\underbrace{\hat q(S_t,A_t,\mathbf w)}_{\text{prediction from }S_t}\right)^2\right]
$$

## The Architecture

End to end learning of values $Q(s,a)$ from pixels $s$

Input state is stack of raw pixels from last 4 frames

A single frame shows position. Comparing successive frames also reveals the direction and speed of motion. With $84\times84$ grayscale pixels per frame and 256 possible values per pixel, four stacked frames have up to

$$
256^{84\times84\times4}
$$

possible pixel patterns. Even before accounting for actions, this makes a lookup table impractical.

Output is $Q(s,a)$ for 18 joystick / button positions

Reward is change in score for that step

---

There are two main problems for learning, convergence:
- Sample Correlation
- Moving Target

## Sample Correlation

For sequence decision making, the sample pair $(s_t, a_t, r_{t+1}, s_{t+1})$ is highly correlated in short term time steps, so it may generalize wrong Q function

For solution, **Experience Replay** is proposed

### Experience Replay

To remove correlations, build data-set from agent's own experiences
- Take an action according to $\epsilon$-greedy policy
- Store experience $(s,a,r,s')$ in replay memory $D$
- Sample random mini-batch of transitions $(s,a,r,s')$ from $D$
- Optimize MSE between $Q$-predictions and $Q$-targets

$$
J(\mathbf w)=\mathbb E_\pi\!\left[\left(R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,\mathbf w)-\hat q(S_t,A_t,\mathbf w)\right)^2\right]
$$

- Q-learning optimization

## Moving Target

Whenever updating prediction $Q$, target $Q$ is affected too.

This never happened in SARSA or Q-learning, becuase it stores and updates Q function for action-state pair independently

We need to separate target $Q$ from prediction $Q$

For solution, **fixed target** is proposed

### Fixed Target

To avoid oscillations, fix parameters used in $Q$-target network
- Compute $Q$-target network with regard to old, fixed parameters $w^{-}$

$$
R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,\mathbf w^{-})
$$

- Optimize MSE between Q-prediction network and Q-target network

$$
J(\mathbf w)=\mathbb E_\pi\!\left[\left(R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,\mathbf w^{-})-\hat q(S_t,A_t,\mathbf w)\right)^2\right]
$$

- Here, only $w$ is online
- Separate networks, and periodically update fixed parameters $w^{-}\leftarrow w$
