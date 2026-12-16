# Sample Correlation Problem

For on-policy algorithm, we can't use sample correlation problem -> previously solved by replay buffer

## A3C: Asynchronous Advantage Actor-Critic

Use parallel actor-learner workers, each collecting experience and computing gradients, asynchronously update a shared global network

Using a single multi-core CPU without GPUS

Using N-step returns

Can support both discrete and continuous action spaces

### Contributions

**Training speedup for number of threads**
- For increasing number of threads, it has super-linear speedups

**Better performance with just one machine, one CPU**

## A2C: Synchronous version of A3C

In A3C, the agent with old gradient (stale gradients) can disrupt training

In A2C, each agent gets same gradient, gathering experiences with multi-core, gathering experiences -> use GPU, train the global network efficiently

Better performance than A3C

# Policy Gradient in Trusted Region

Gradient descent updates the weights a step-in direction of gradient -> the policy might be worsen

In supervised learning,
- the data distribution is fixed
- one bad updates not change the distribution of data

In on-policy reinforcement learning,
- one bad updates determine future experience, the policy can be worsen iteratively
## Trust Region Policy Optimization

**Monotonic Policy Improvement**: optimizing the **surrogate objective**, subject to **KL divergence** constraint between the old policy and new policy

Use Minorization-Maximization idea.

It uses heuristic approximation -> instead of using max, using average through the experiences

**Contribution**
- 500 iterations about 30 hours, on a 16 core-computer
- Better performance than before

## Proximal Policy Optimization

PPO is simpler version of TRPO
- More general
- Better sample efficiency
- Less computational cost
- On-policy algorithm

### Clipped Surrogate Objective

$$
r_t(\theta)= \frac{\pi_\theta(a_t\mid s_t)} {\pi_{\theta_{\mathrm{old}}}(a_t\mid s_t)}.
$$

At the start of the update, $r_t=1$. A ratio above $1$ means the new policy assigns more probability to the sampled action. The estimated advantage $\hat A_t$ tells us whether that action did better or worse than expected at $s_t$. It estimates $Q^{\pi_{\mathrm{old}}}(s_t,a_t)-V^{\pi_{\mathrm{old}}}(s_t)$.

PPO-Clip maximizes

$$
\boxed{
L^{\mathrm{CLIP}}(\theta)=
\hat{\mathbb E}_t\!\left[
\min\!\left(
r_t(\theta)\hat A_t,\;
\operatorname{clip}\!\left(r_t(\theta),1-\epsilon,1+\epsilon\right)\hat A_t
\right)
\right].
}
$$

If $r_t$ exceeds the bound of epsilon, this sample gives **zero additional gradient**, still the policy can assign probability.

**PPO** uses the minibatch several times, providing increased sample efficiency

### Generalized Advantage Estimation (GAE)

PPO also uses GAE idea

GAE estimates an advantage with later TD errors from the same rollout (*e.g. k-step*)

$$
\hat A_t^{(k)} =\sum_{\ell=0}^{k-1}\gamma^\ell\delta_{t+\ell} =\sum_{\ell=0}^{k-1}\gamma^\ell r_{t+\ell}
+\gamma^k\hat V(s_{t+k})-\hat V(s_t).
$$

GAE geometrically averages these $k$-step estimates. For $0\leq\lambda<1$, the infinite-horizon form is

$$
\boxed{
\hat A_t^{\mathrm{GAE}} =(1-\lambda)\sum_{k=1}^{\infty}\lambda^{k-1}\hat A_t^{(k)} =\sum_{\ell=0}^{\infty}(\gamma\lambda)^\ell\delta_{t+\ell}.
}
$$

What $\lambda$ changes
- $\lambda=0$ gives $\hat A_t=\delta_t$. This typically has lower variance and relies more on the learned value estimate, which can introduce bias.
- $\lambda=1$ gives the observed discounted return minus $\hat V(s_t)$ for a complete episode. This typically has higher variance. An inaccurate $\hat V(s_t)$ can shift the numerical advantage, but that state-only shift cancels in the expected policy gradient.

### Contributions

**Caps the benefit of the objective gets**

**Easier training**
- normal batching ordinary gradient step, instead of calculating KL curvature, conjugate gradient, ... in TRPO

**Better Sampling Efficiency**
- Makes several passes over the same fresh batch

# Off-Policy Actor Critic

## DDPG: Deep Deterministic Policy Gradient

#### Critic Update

The critic fits $Q(s,a)$ for the action $a$

Using target $r+\gamma Q_{\text{targ}}(s',\mu_{\text{targ}}(s'))$ for a nonterminal transition

#### Actor Update

The actor takes the replayed state $s$, generates its own current action $\mu_\theta(s)$, and backpropagates through $Q(s,\mu_\theta(s))$ to improve that action

Both Critic and Actor slowly updates its weight with EMA (polyak averaging)

$$
\theta_{\text{target}} \leftarrow
(1-\tau)\,\theta_{\text{target}} + \tau\,\theta_{\text{online}}
$$

Here, actor doesn't need to be trained for the sampled replay. Critic is updated from the replay buffer, while actor is updated with current action $\mu_\theta(s)$ with critic.
- **DDPG can be off policy learning**

**Off Policy Learning** -> **Better Sampling Efficiency**

## Twin Delayed DDPG: TD3

DDPG maximizes the **critic's estimate** -> **overestimation problem**

### TD3 stabilizes DDPG

| Modification              | Changes                                                             | Why it helps                                                                     |
| ------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Clipped Double Q-Learning | Use two critics, evaluate same next action. Use the lower Q-value   | Overly optimistic critic has less influence                                      |
| Delayed Policy Updates    | Every two critic steps, update actor once                           | Critics get time to learn                                                        |
| Target Policy Smoothing   | Add a small random nudge to the target actor's proposed next action | Nearby actions can contribute to critic. Reducing the influence of sharp Q peaks |

### Contribution

**Better Sampling Efficienty**

**Good convergence than DDPG**

## Soft Actor-Critic (SAC)

It is improved:
- **Off policy** + **stochasticity**
- **spread probability evenly through action space**

DDPG/TD3 use a deterministic policy and add noise for exploration

SAC learns stochastic policy by maximizing both expected reward and policy entropy

Maximizes the expected discounted sum of reward and policy entropy

$$
J(\pi)=
\mathbb E_{\tau\sim\pi}\!\left[
\sum_{t=0}^{\infty}\gamma^t
\bigl(r_t-\alpha\log\pi(a_t\mid s_t)\bigr)
\right].
$$

#### Actor Update

$$
L_\pi(\phi)=
\mathbb E_{s\sim\mathcal D,\,a_\pi\sim\pi_\phi(\cdot\mid s)}
\left[\alpha\log\pi_\phi(a_\pi\mid s)
-\min_{i=1,2} Q_{\theta_i}(s,a_\pi)\right].
$$

#### Critic Update

**Soft Bellman Equations** to estimate value function. It is mathematically proven, to lead bellman optimality state

$$
\begin{aligned}
V^\pi(s) &=
\mathbb E_{a\sim\pi(\cdot\mid s)}
\bigl[Q^\pi(s,a)-\alpha\log\pi(a\mid s)\bigr],\\
Q^\pi(s,a)&=
\mathbb E_{r,s'\mid s,a}\bigl[r+\gamma V^\pi(s')\bigr].
\end{aligned}
$$

$$
\begin{aligned}
y &= r+\gamma(1-d)
\left[\min_{i=1,2} Q_{\bar\theta_i}(s',a')
-\alpha\log\pi_\phi(a'\mid s')\right],\\
L_{Q_i} &= \tfrac12\,\mathbb E
\left[(Q_{\theta_i}(s,a)-y)^2\right].
\end{aligned}
$$

#### Automatic Temperature Adjustment

If entropy below target, increase $\alpha$.
If entropy above target, decrease $\alpha$.

$$
L_\alpha(\alpha)=
\mathbb E_{s\sim\mathcal D,\,a_\pi\sim\pi_\phi(\cdot\mid s)}
\left[\alpha\bigl(-\log\pi_\phi(a_\pi\mid s)-\mathcal H_{\rm target}\bigr)\right].
$$

---

**Comparing PPO, TD3, SAC**

| Dimension       | PPO                               | TD3                                | SAC                                    |
| --------------- | --------------------------------- | ---------------------------------- | -------------------------------------- |
| Policy          | Stochastic                        | Deterministic                      | Stochastic                             |
| Action Space    | Discrete or Continuous            | Continuous                         | Continuous                             |
| Data Reuse      | On-Policy / K-iteration per batch | Off-Policy / Replay Buffer         | Off-Policy / Replay Buffer             |
| Critics         | $V(s)$                            | 2Q + targets                       | 2 soft Q + targets                     |
| Actor Objective | Clipped Advantage Objective       | Maximize $Q_1$                     | Maximize min Q + $\alpha$H             |
| Key Mechanism   | Ratio Clipping                    | twin Q, smoothing, delayed updates | Maximum entropy + twin Q               |
| Exploration     | Sample the policy                 | Add action noise                   | Sample the policy with entropy control |

# Group Relative Policy Optimization

For LLM, training Q-function is very expensive.

To estimate the advantage, it generates few responses to the same starting point, use it as a baseline

$$
\bar r=\frac{1}{G}\sum_{j=1}^{G}r_j,
\qquad
A_i=\frac{r_i-\bar r}{\operatorname{std}(r_1,\ldots,r_G)}.
$$

## Applications

**Reasoning with Verifiable Rewards**
- Deepseek's Reinforcement Learning Model
- Better reasoning with verifiable rewards -> coding or math

**Improving Image Generation**
- Flow matching extension
- Reinforcement Learning with language conditioning

## Trade-Offs

| Benefit                    | Cost or Limitation                              |
| -------------------------- | ----------------------------------------------- |
| No learned critic          | Group generation has a computational cost       |
| Simple outcome feedback    | Weak credit assignment within a response        |
| Relative reward comparison | Mean reward = reward, there is no reward signal |
| Direct reward optimization | Reward hacking and normalization bias           |
