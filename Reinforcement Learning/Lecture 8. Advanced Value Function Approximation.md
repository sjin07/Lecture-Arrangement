There were some advanced methods than Deep Q Network

# Massively Parallel Methods for Deep Reinforcement Learning (GoRiLA)

In previous version,
DQN has only been applied to single-machine
Long training times (12 - 14 days) on a single Atari game

This research scaled up the DQN with:
- Parallelized deep learning computation
- Consider a unique property of RL

![Gorila connects an actor, replay memory and learner to a sharded parameter server](figures/08-gorila.svg)

- Here, (Actor, Learner, Replay Memory) is bundled

It reduces the training time and outperformed single DQN

**Summary**
- First massively distributed architecture for deep reinforcement learning
- GoRiLA architecture acts and learns in parallel, using a distributed replay memory and distributed neural network
- GoRiLA DQN outperformed single DQN, while reducing learning time significantly

# Double DQN

TD target has maximization bias, double Q-learning reduce overestimations.

Here, DQN already has additional target network, so for calculating DQN target, we choose the action with live parameter $w$

$$
\begin{aligned}
Y_t^{\mathrm{DQN}}&=R_{t+1}+\gamma\max_a Q(S_{t+1},a;\mathbf w^{-}) \\
&=R_{t+1}+\gamma Q\!\left(S_{t+1},\underset a{\operatorname{arg\,max}}\,Q(S_{t+1},a;\mathbf w^{-});\mathbf w^{-}\right), \\
Y_t^{\mathrm{Double\ DQN}}&=R_{t+1}+\gamma Q\!\left(S_{t+1},\underset a{\operatorname{arg\,max}}\,Q(S_{t+1},a;\mathbf w);\mathbf w^{-}\right).
\end{aligned}
$$

**Summary**
- Indicate overestimations are more common and severe in practice
- Double DQN uses the existing DQN architecture without additional networks, and outperformed single DQN
- More stable and reliable learning
- Train with less cost but almost equally good as GoRiLA

# Prioritized Experience Replay

Original DQN uniformly sample from a replay memory

Simply replays experiences at the same frequency, regardless of their significance

## Prioritizing with TD-error

Measure the magnitude of temporal-difference errors
- TD error indicates how surprising the experience was
- Greedy TD-error prioritization: sampling $O(1)$, updating $O(\log N)$

### Stochastic Prioritization

Greedy TD-error prioritize:
- Focus on a small subset of the experience
- Experiences with a low TD-error may not be replayed forever
- Sensitive to noisy spikes of TD errors

Probability of sampling experience $i$ as $P(i)=\frac{p_i^\alpha}{\sum_kp_k^\alpha}$

Here, the exponent $\alpha\in[0,1]$ determines how much prioritization is used

Priority $p_i$ is measured with two methods:
1. Proportional prioritization: $p_i=|\delta_i|+\epsilon$
2. Rank-based prioritization: $p_i=\frac{1}{rank(i)}$
	- $rank(i)$ is the rank of experience $i$ in sorted replay memory

## Annealing the Bias

Prioritized replay introduces bias because it changes experience distribution

We use Importance Sampling:

$$
w_i=\left(\frac{P'(i)}{P(i)}\right)^\beta=\left(\frac{1}{N}\cdot\frac{1}{P(i)}\right)^\beta
$$

Q-learning update by using $w_i\delta_i$ instead of $\delta_i$

Linearly anneal $\beta$ from $\beta_0$ to $1$

---

Some of the data structure is needed

Can make learning more efficient

Speed up learning by a factor of 2

# Dueling Network Architectures for Deep Reinforcement Learning

We separates the state values and action advantages stream

Two streams are combined via aggregating layer to produce Q-function

Dueling network can learn $V(s)$ and the advantages of each action

## Dueling Network Design

$$
Q(s,a)=V(s)+A(s,a)
$$

Here, $V(s)$ and $A(s,a)$ are unidentifiable with given $Q$,
- $Q=4$, $V=1,A=3$, $V=2,A=2$ both plausible

To address the identifiability on $V(s)$ and $A(s,a)$,

$$
V_\pi(s)=\mathbb{E}_{a\sim\pi(s)}[Q_\pi(s,a)],\qquad \mathbb{E}_{a\sim\pi(s)}[A_\pi(s,a)]=0
$$

- By bellman optimality equation $V_\pi(s)=\max_{a}Q_\pi(s,a)$

So, they made $A(s,a)=0$ for the maximum action:

$$
Q(s,a;\theta,\alpha,\beta)=V(s;\theta,\beta)+(A(s,a;\theta,\alpha)-\max_{a'\in|A|}A(s,a';\theta,\alpha))
$$

For stable and empirical method, use mean as baseline:

$$
Q(s,a;\theta,\alpha,\beta)=V(s;\theta,\beta)+(A(s,a;\theta,\alpha)-\frac{1}{|A|}\sum_{a'}A(s,a';\theta,\alpha))
$$

---

For visualization of value and advantage,
- **Value**: what should I see now? What score do I have? -> see goal and score
- **Advantage**: In state what action to choose? -> see nearest enemy

## Evaluation

For simple task, with several many dummy actions, duel stream performed better than single stream

# Distributional RL

Make given state, value function is not a scalar, returns it as a distribution

Bellman Equation:

$$
Q(s,a)=R(s,a)+\gamma Q(s',a')
$$

Distributional Bellman Equation:

$$
Z(s,a)=R(s,a)+\gamma Z(s',a')
$$

It performed well on Atari games

**Pros**
- Good performance
**Cons**
- high computational cost
- Logic is highly complicated

# Noisy Network

For exploration, epsilon greedy is inefficient -> if current state is explored much, then it can reduce the exploration in that state

This network add noise on neural networks -> state-dependent exploration

## Network Design

$$
y=(\mu^w+\sigma^w\odot\epsilon^w)x+(\mu^b+\sigma^b\odot\epsilon^b)
$$

The learnable parameters are $\mu^w,\sigma^w\in\mathbb R^{q\times p}$ and $\mu^b,\sigma^b\in\mathbb R^q$. The noise variables are $\epsilon^w\in\mathbb R^{q\times p}$ and $\epsilon^b\in\mathbb R^q$. The operator $\odot$ denotes elementwise multiplication.

Here, $\sigma^w$ and $\sigma^b$ controls the significance of perturbation

# RAINBOW

It combines the above ideas:
- **DQN**: Large State spaces and unstable learning
- **Double DQN**: Overestimating action values
- **Prioritized Experience Replay**: Inefficient use of stored experience
- **Dueling Network Architecture**: Inefficient learning when many actions have similar values
- **Multi-Step Learning**: Slow propagation of delayed rewards
- **Distributional Reinforcement Learning**: A single average hides the range of possible outcomes
- **Noisy Nets**: Inefficient exploration

It outperformed all of those ideas
