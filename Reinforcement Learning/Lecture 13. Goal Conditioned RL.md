Policy and value function have to be conditioned with goal

# Hindsight Experience Replay (HER)

#### Sparse Reward Problem

With goal conditioned, when the reward is very sparse with really achieved the goal or not, agent can't learn very much.

## Relabel the Goal and Compute the Reward

Let $g$ be the desired goal and $\phi(s)$ the goal achieved in state $s$, such as the block’s position. One sparse reward gives $0$ for reaching the goal within tolerance $\varepsilon$ and $-1$ otherwise:

$$
r(s_{t+1},g)=-\mathbf{1}\!\left[\|\phi(s_{t+1})-g\|>\varepsilon\right].
$$

After collecting an episode $s_0,a_0,s_1,\ldots,s_T$, the future strategy picks a later state from that same episode and uses its achieved goal:

$$
j\sim\operatorname{Uniform}\{t+1,\ldots,T\},\qquad g'=\phi(s_j).
$$

The replay buffer keeps the original transition and also supplies a relabeled one:

$$
\underbrace{(s_t,a_t,r(s_{t+1},g),s_{t+1},g)}_{\text{original}}
\qquad
\underbrace{(s_t,a_t,r(s_{t+1},g'),s_{t+1},g')}_{\text{relabeled}}.
$$

Here, HER uses sample a later achieved goal (the middle step of the trajectory) instead of the last achieved goal
- Increasing correlation between goal and trajectory

# Visual Reinforcement Learning with Imagined Goals

Goal can be latent vector or image, rather than exact coordinate

A learned representation gives a useful goal space

Let an agent to generate goals, not just in the trajectory

## Goal Generation

RIG collects images $x$ using an exploration policy and trains a $\beta$-variational autoencoder. The encoder $q_\phi(u\mid x)$ is a diagonal Gaussian, and the decoder $p_\psi(x\mid u)$ reconstructs the image. The training objective for each image is

$$
\max_{\phi,\psi}\quad
\mathbb E_{u\sim q_\phi(\cdot\mid x)}[\log p_\psi(x\mid u)]
-\beta D_{\mathrm{KL}}\!\left(q_\phi(u\mid x)\,\|\,\mathcal N(0,I)\right).
$$

We can sample the goal from VAE latent space

## Training Policy with Labeled Goal

Reward is given with the difference between current state and the goal

$$
r_t(z_g)=-\left\|e(x_{t+1})-z_g\right\|_2.
$$

For a recorded transition $(x_t,a_t,x_{t+1})$, RIG can substitute a new goal $\tilde z_g$

The paper uses TD3 to train two goal-conditioned critics. For a nonterminal transition, each critic $Q_i$ minimizes the squared error against the target $y$:

$$
\begin{aligned}
y &= -\|z_{t+1}-\tilde z_g\|_2
    +\gamma\min_{j\in\{1,2\}}\bar Q_j(z_{t+1},a',\tilde z_g),\\
\mathcal L_i &= \mathbb E_{\mathrm{replay}}
    \left[\left(Q_i(z_t,a_t,\tilde z_g)-y\right)^2\right].
\end{aligned}
$$

At the test time, the user's goal image supplies the target directly.

# Few Other Applications of Goal Conditioned RL

## Interactive Language: Talking to Robots in Real Time

The goal is conditioned with language instruction, with observed data policy choose the action

## Hierarchical Goal-Conditioned RL

For high level goal planner, it chooses subgoal every c steps

At the low level, the agent takes an action every step

**High-Level Planner** gets task rewards

**Low-Level Actor** gets subgoal-reaching reward

### 궤적에서 중간 목표를 정하는 방법 (p. 33)

상위 정책이 subgoal을 고르는 동시에 하위 정책이 그 목표에 도달할 행동을 학습하기는 어렵다. 이미 수집한 궤적이 있으면 중간 상태를 학습에 사용할 수 있다.

- **학습** 시간 단계가 1,000개인 궤적에서 마지막 상태를 최종 목표로 두고, 100, 200, …, 900번째 상태를 중간 목표로 삼는다. 상위 계획기는 최종 목표를 보고 중간 목표의 순서를 예측하도록 학습한다.
- **실행** 새 목표를 받으면 계획기가 중간 목표들을 예측한다. 하위 정책은 각 중간 목표를 차례로 입력받아 행동을 선택한다.

## Graph-Based Hierarchical RL

In latent space, a graph can supply the intermediate goals. Its nodes represent candidate subgoals, and a path through them gives the low-level actor a sequence to follow.

# NGTE: Novelty-aware Graph Traversal and Expansion

Hierarchical reinforcement learning method for long-horizon, sparse-reward tasks

A planner routes the agent through a graph of previously visited landmarks, and a low-level policy executes each waypoint.

When the graph stops short of the final goal, the planner selects an outpost subgoal and uses it as the starting point for local exploration.

It takes two steps:
- **Traverse**: follow known connections to an outpost
- **Expand**: explore reachable goals beyond the boundary
