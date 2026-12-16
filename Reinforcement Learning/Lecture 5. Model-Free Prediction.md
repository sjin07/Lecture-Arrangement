# Model-Free Reinforcement Learning

Model-free prediction (evaluation)
- Estimate the value function of an unknown MDP

Model-free control (improvement)
- Optimize the policy function of unknown MDP

## Monte-Carlo Reinforcement Learning

**Properties**
- Learns directly from episodes of experience
- Model-Free: no knowledge of MDP transitions and rewards
- Learns from complete episodes: no bootstrapping
- Uses the idea: approaching from value to actual expected return
- Only for episodic MDPs (all episodes must terminate)

### Monte-Carlo Policy Evaluation

Goal: learn $v_\pi(s)$ from episodes of experience under policy $\pi$

$$
S_1,A_1,R_2,S_2,A_2,R_3,\dots,S_k\sim\pi
$$

Monte-Carlo Policy Evaluation uses empirical mean return

#### Methods

**First-Visit MC Policy Evaluation**
To evaluate state $s_t\in\mathcal{S}$
- The first time-step $t$ that state $s$ is visited in an episode
- Increment counter $N(s_t)\leftarrow N(s_t)+1$
- Update value function $V(s_t)\leftarrow V(s_t)+\frac{1}{N(s_t)}(G_t-V(s_t))$
	- Here, we use incremental mean in case to find $V(s_t)=\frac{\sum{G_t}}{N(s_t)}$ , $\sum{G_t}$ gets too large 
- By law of large numbers, $V(s_t)\rightarrow V_\pi(s_t)$ as $N(s_t)\to \infty$

**Every-Visit MC Policy Evaluation**
- Do **first visit MC** at every timestep of $s_t$ is visited

With non-stationary problems, we may need constant update alongside experiences, we use a running mean:

$$
V(S_t)\leftarrow V(S_t)+\alpha(G_t-V(S_t))
$$

## Temporal-Difference Learning

**Properties**
- Learns directly from episodes of experience
- Model-Free: no knowledge of MDP transitions or rewards
- Learns from incomplete episodes, by bootstrapping
- Updates a guess towards a guess

### Method

Temporal difference learning targets not return, with the next state-value function:

$$
V(S_t)\leftarrow V(S_t)+\alpha(R_{t+1}+\gamma V(S_{t+1})-V(S_t))
$$

Here, 
- $R_{t+1}+\gamma V(S_{t+1})$ is called TD target
- $\delta_t = R_{t+1}+\gamma V(S_{t+1})-V(S_t)$ is TD error

## Comparing Between MC and TD

**Monte-Carlo Reinforcement Learning**
- MC can only learn from **complete** sequences
	- MC must wait until end of the episode
	- MC only works for episodic (terminating) environments
- Bias is low, Variance is high
	- Because return $G_t$ is unbiased estimate of $v_\pi(s_t)$
- MC doesn't exploit markov property
	- Usually more effective in non-Markov environments

**Temporal Difference Learning**
- TD can learn from **incomplete** sequences
	- TD can learn before knowing the final outcome $G_t$
	- TD can learn online after every step
	- TD works in continuing (non-terminating) environments
- Bias is high, Variance is low
	- Because TD target $R_{t+1}+\gamma V(S_{t+1})$ is biased estimate of $v_\pi(s_t)$
- TD exploits markov structure
	- With Markov domain, this is helpful

### Bias / Variance of MC and TD

MC has **high variance, zero bias**
- Good convergence properties with function approximation
- Not very sensitive for initial value
- Simple to understand and use

TD has **low variance, some bias**
- Usually more efficient than MC
- TD converges to $v_\pi(s)$ but not always with function approximation
- More sensitive to initial value

## Sampling and Bootstrapping

**Sampling**: gather information from episodes of experience
- DP does not sample
- MC samples
- TD samples

**Bootstrapping**: update estimates on the basis of other estimates
- DP bootstraps
- MC doesn't bootstrap
- TD bootstraps

## n-Step TD

With TD target for observing n-step further:

$$
G_{t}^{(n)} = R_{t+1}+\gamma R_{t+2}+\dots+\gamma^{n-1}R_{t+n}+\gamma^{n}V(S_{t+n})
$$

Learning similarly as TD:

$$
V(s_t)\leftarrow V(s_t)+\alpha(G_{t}^{(n)}-V(s_t))
$$

## TD($\lambda$)

TD($\lambda$) is one particular way of averaging $n$-step updates

Here, each weighted proportionally to $\lambda^{n-1}$ (where $\lambda\in[0, 1]$)

$$
G_{t}^{\lambda}=(1-\lambda)\sum_{n=1}^{\infty}\lambda^{n-1}G_{t:t+n}
$$

Back up using $\lambda$-return

$$
V(s_t)\leftarrow V(s_t)+\alpha(G_{t}^{\lambda}-V(s_t))
$$

With terminal state,

$$
G_{t}^{\lambda}=(1-\lambda)\sum_{n=1}^{T-t-1}\lambda^{n-1}G_{t:t+n}+\lambda^{T-t}G_{t:T}
$$

With $\lambda=0$, it is TD learning, with $\lambda = 1$, it is MC learning
