Exploration is important to find the optimal solution

#### Regret

Let $V^\ast$ is the optimal value function. Total regret is the total opportunity loss:

$$
L_T = \mathbb{E}\left[\sum_{t}^{T}{V^\ast-Q(a_t)}\right]
$$

Maximizing cumulative reward = minimize total regret

![A poor greedy choice and constant exploration can give linear regret. A suitable decay schedule can give sublinear regret.](figures/12-exploration-regret.svg)

*Reference — [Omkar Ranadive on exploration](https://omkar-ranadive.github.io/posts/rl-l9-ds)*

# Naive Explorations

## Optimistic Initialization

Initialize $Q(a)$ to high value

Update action value by incremental monte-carlo approach

$$
\hat{Q}_t(a) = \hat{Q}_{t-1}(a) + \frac{1}{N_t(a)}
\left(r_t - \hat{Q}_{t-1}(a)\right)
$$

Encourages systemic exploration

## Upper Confidence Bounds

#### Uncertainty

With less uncertainty, we have to pick that state-action more, to make less uncertain.

Choose uncertain action-value to explore

### Process

Estimate an upper confidence $\hat{U}_t(a)$ for each action value

$$
Q(a) \leq \hat{Q}_t(a) + \hat{U}_t(a)
$$

The upper confidence $\hat{U}_t(a)$ depends on number of times $N(a)$ has been selected
- Small $N_t(a)$ -> Large $\hat{U}_t(a)$
- Large $N_t(a)$ -> Small $\hat{U}_t(a)$

$$
a_t = \arg\max_{a \in A} \hat{Q}_t(a) + \hat{U}_t(a)
$$

In reinforcement learning, we can insert the exploration bonus term in reward:

$$
r^{+}(\mathbf{s}, \mathbf{a}) = r(\mathbf{s}, \mathbf{a}) + \mathcal{B}(N(\mathbf{s}))
$$

This called count-based approaches

# Curiosity-Driven Exploration by Self-Supervised Prediction

#### Problem with Count-Based algorithm

For large-state space, we count the state differently when two state is semantically same

![A forward model predicts features of the next state. The error against the observed features provides a curiosity reward.](figures/12-curiosity-prediction.svg)

### Calculating Intrinsic Reward

With intrinsic reward, we use a shared encoder $\phi$ maps both observations to feature vectors:

$$
z_t=\phi(s_t), \qquad z_{t+1}=\phi(s_{t+1}).
$$

The **inverse model** $g$ predicts action between those transition

$$
p_t=g(z_t,z_{t+1}), \qquad
\mathcal L_{\mathrm{inv}}=-\log p_t(a_t).
$$

- This trains the encoder to retain information for inferring actions

The **forward model** $f$ sees the current features and the action actually taken. It predicts the next feature vector.

$$
\hat z_{t+1}=f(z_t,a_t), \qquad
\mathcal L_{\mathrm{fwd}} =\frac12\left\|\hat z_{t+1}-z_{t+1}\right\|_2^2.
$$

- Here, it is called **forward dynamics** model, not world model

The intrinsic reward is the scaled forward prediction error, with $\eta>0$:

$$
\boxed{r_t^{\mathrm{int}}=\eta\,\mathcal L_{\mathrm{fwd}}.}
$$

### Training Policy Model

The policy $\pi$ maximizes the expected sum of environment rewards and curiosity rewards:

$$
J(\pi)=\mathbb E_{\tau\sim\pi}
\left[\sum_t \left(r_t^{\mathrm{ext}}+r_t^{\mathrm{int}}\right)\right],
$$

# Random Network Distillation

#### Noisy TV Problem

With using Curiosity-Driven Exploration by Self-Supervised Prediction, random noise TV attracts maximizes the intrinsic reward

For stochastic state transition, agent stalls to proceed

Random Network Distillation (RND) predicts "random network", which is deterministic

![A frozen target and a learned predictor encode the same input. Their squared difference rewards novelty.](figures/12-random-network-distillation.svg)

*Reference — [OpenAI on prediction-based rewards](https://openai.com/index/reinforcement-learning-with-prediction-based-rewards/)*

It uses fixed randomly initialized neural network for same observation, using intrinsic reward from the difference of those embedding

- Target $f_\xi(o)$. Its weights $\xi$ are randomly initialized once and then frozen. The same input always produces the same target vector.
- Predictor $g_\theta(o)$. Its weights $\theta$ are trained to match the target on observations the agent collects.
The prediction error is the squared distance between the two outputs:

$$
e_\theta(o)=\left\|g_\theta(o)-f_\xi(o)\right\|_2^2.
$$

When action $a_t$ leads to observation $o_{t+1}$, the current prediction error becomes the **intrinsic reward**.

$$
r_t^{\mathrm{int}}=e_{\theta_t}(o_{t+1}),
\qquad
r_t=r_t^{\mathrm{ext}}+\beta r_t^{\mathrm{int}},
$$

**First Model to win montezume_revenge in Atari Game**

# Distributed Prioritized Experience Replay

Actors play and store experiences in shared memory
- each actor uses a different epsilon value of $\epsilon$-greedy

A single learner with GPU learns from shared experience replay
- Dueling Double Q-Learning
- Prioritized Replay
- Multi-Step target

## R2D2: Recurrent Experience Replay in Distributed Reinforcement Learning

Investigate the training of RNN-based RL agents with Distributed Prioritized Experience Replay idea

**Better performance**

# Never Give Up

Teaches the reinforcement-learning agent to seek states it hasn't visited **in the current episode**

![NGU combines a within-episode novelty score with a longer-term signal from a predictor trained across episodes.](figures/12-episodic-novelty.svg)

## Measure Novelty Within the Episode

NGU encodes each observation $x_t$ as $z_t=f_\theta(x_t)$. To train the encoder, it asks a classifier $h_\phi$ to predict the action $a_t$ from the observations before and after that action:

$$
\mathcal L_{\mathrm{inv}}(\theta,\phi) =
-\mathbb E\!\left[
\log h_\phi\!\left(f_\theta(x_t), f_\theta(x_{t+1})\right)_{a_t}
\right].
$$

The episodic memory $M_t=(z_0,\ldots,z_{t-1})$ holds previous embeddings from this episode. NGU finds the $k$ nearest memory entries, $N_k(z_t;M_t)$, and computes a soft visit count:

$$
r_t^{\mathrm{episodic}} =
\frac{1}{\sqrt{c+\displaystyle\sum_{u\in N_k(z_t;M_t)}K(z_t,u)}},
\qquad
K(z,u)=\frac{\varepsilon}{\|z-u\|_2^2/d_m^2+\varepsilon}.
$$

Here $d_m^2$ is a running scale for squared neighbor distances, and $c,\varepsilon>0$ are constants. Close neighbors contribute more to the count, shrinking the bonus. NGU scores $z_t$ before adding it to memory, and clears the memory at the start of each episode. The implementation also treats sufficiently close neighbors as exact matches and sets the bonus to zero above a similarity threshold.

#### Agent57

The first agent better than human on all 57 atari games with NGU idea

# Plan2Explore

A policy is trained for one task may explore only a narrow part of the world

Training a world model reusable (task agnostic), learn task policies in imagination

Active visual model learning supports zero-shot and few-shot task adaptation

## Exploration of Training World Model

The world model follows dreamer architecture

Train K-separate predictors by squared error. Each predicts the **next image embedding** $h_{t+1}$ from the current latent state and action

The intrinsic reward is the variance across their predictions

## Algorithms

**Planning to Explore via Latent Disagreement**
1. Train Model on Dataset
2. Train Latent disagreement ensemble on Dataset
3. Train $\pi_{LD}$ on LD reward in imagination of M
4. Execute $\pi_{LD}$ in the environment to expand Dataset

**Zero and Few-Shot Task Adaptation**
- Distill Reward Function into Latent-space reward predictor for sequences in D
- Train $\pi_R$ on Reward function in imagination of M
- Execute $\pi_R$ for zeroshot
- Add task-specific episode to Dataset and repeat for fewshot

#### Contribution

**Better performance than Dreamer itself, for zero-shot or few-shot learning**

# SUPE: Leveraging Skills from Unlabeled Prior Data for Efficient Online Exploration

Exploration at a primitive action level might not be useful

## Offline Skill Learning

Take a segment $\tau=(s_0,a_0,\ldots,s_{H-1},a_{H-1},s_H)$ of $H$ primitive actions. A trajectory encoder $f_\theta(z\mid\tau)$ infers a distribution over a continuous skill vector $z$. A low-level policy $\pi_\theta(a\mid s,z)$ uses the same $z$ to reconstruct each action in the segment, conditioned on the state at that step. The trajectory VAE minimizes

$$
\mathcal L_{\mathrm{VAE}}(\tau) =
\beta D_{\mathrm{KL}}\!\left(
f_\theta(z\mid\tau)\,\|\,p_\theta(z\mid s_0)
\right) -
\mathbb E_{z\sim f_\theta(\cdot\mid\tau)}
\left[\sum_{h=0}^{H-1}\log\pi_\theta(a_h\mid s_h,z)\right].
$$

The reconstruction term makes $z$ encode behavior across the segment. The KL term regularizes that encoding toward a learned prior $p_\theta(z\mid s_0)$ that can represent different plausible skills at different starting states.

## Action Selection

The frozen encoder supplies a skill label $\hat z\sim f_\theta(\cdot\mid\tau)$. SUPE keeps the recorded endpoints and converts the segment into a single high-level transition:

$$
\tau \;\longmapsto\;
\bigl(s_0,\hat z,\underbrace{r_\zeta(s_0,\hat z)+
\alpha b_\phi(s_0,\hat z)}_{\hat R_{\mathrm{offline}}},s_H\bigr).
$$

Every $H$ environment steps, the high-level policy chooses $z\sim\pi_\psi(\cdot\mid s_0)$. The frozen low-level policy then executes $a_h\sim\pi_\theta(\cdot\mid s_h,z)$ for those $H$ steps.

## Exploration

It uses exploration with RND

---

**Discussion: Identify the exploration bottleneck**
- **interrupted exploration**
	- agent repeatedly changes direction before reaching new state
	- **Never Give Up** idea solved this
- **Lost Progress**
	- Once discover a useful distant state once, rarely reaches it again
- **Future Tasks**
	- It must collect experience before the downstream tasks are known
	- **Plan2Explore** idea solved this
