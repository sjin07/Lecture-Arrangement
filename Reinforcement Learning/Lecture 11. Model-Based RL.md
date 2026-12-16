# Model-Based Reinforcement Learning

Learn a model directly from experience

Use planning to construct a value function or policy

#### Pros and Cons of Model Based RL

**Pros**
- Can efficiently learn model with supervised learning methods
- Can plan the optimal policy without further sampling
- Sample efficient

**Cons**
- Training model, actor (or value function) -> two sources of approximation error

#### Planning with Inaccurate Model

The model is only as good as the estimated model

## Table Lookup Model

Model the MDP explicitly

$$
\mathrm{Model}[s,a]\leftarrow (s',r).
$$

Let $N(s,a,s')$ count transitions from $s$ to $s'$ after taking $a$, and let $N(s,a)=\sum_{s'}N(s,a,s')$. The empirical transition probability and mean reward are

$$
\widehat P(s'\mid s,a)=\frac{N(s,a,s')}{N(s,a)},
\qquad
\widehat R(s,a,s')=
\frac{\text{sum of rewards observed on }(s,a,s')}
{N(s,a,s')}.
$$

It can be useful when state space is small enough

Sample the experience like dictionary lookup

## Sample-Based Planning

Use model-free RL to samples (*e.g. MC, Sarsa, Q-Learning*) from the sample of model

Sample-based planning methods are often more efficient than model-free RL

## Dyna-Q

![Dyna-Q updates the same action values from real experience and from transitions sampled from its model.](figures/11-dyna-q.svg)

*Reference — [Paras Dahal on Dyna-Q](https://parasdahal.com/notes/dyna-q%2B-%2Bplanning%2Band%2Blearning/)*

1. Take an action, observe the MDP
2. Train q-function and model both
3. loop to train q-function with sampling from trained model

**Contributions**
- Faster convergence than naive q-learning (*sarsa or TD learning*)

# Model-Ensemble Trust Region Policy Optimization

#### Overfitting in Model-Based RL

Simple dynamics work well on low-dimensional task

Policy optimization tends to exploit regions where insufficient data is available (incomplete model) -> overfitting

---

To handle the overfitting, use an ensemble of deep neural networks to maintain model uncertainty

## Process

First, train the ensemble models with experienced data, each model learns slightly different dynamics

$$
\min_{\phi_k}\;
\frac{1}{|\mathcal D|}
\sum_{(s,a,s')\in\mathcal D}
\left\|(s'-s)-g_{\phi_k}(s,a)\right\|_2^2,
\qquad k=1,\ldots,K.
$$

For policy, select the action with current state

With state and action pair, select one model from ensemble randomly

$$
a_t\sim\pi_{\mathrm{old}}(\cdot\mid s_t),\qquad
k_t\sim\operatorname{Uniform}\{1,\ldots,K\},\qquad
s_{t+1}=\hat f_{k_t}(s_t,a_t).
$$

Use the model, predict next state and reward, train the policy

#### Contributions

**Improved Generalization**
- Using one model, sim to real error can be large

**Training efficient**

**More Models, Better Performance**

# Model Predictive Control

Model predictive control, roll out the actions from model, plan several actions with current state, execute the next action of the best rollout

#### Process

At time $k$, let $\hat x_k$ be the current state estimate and $N$ the number of steps to look ahead.

a candidate sequence $U=(u_0,\ldots,u_{N-1})$ can be scored by rolling it forward through the model $x_{i+1}=f(x_i,u_i)$ and computing

$$
S(U)=\sum_{i=0}^{N-1}\gamma^i r(x_i,u_i)+\gamma^N V(x_N).
$$

Choose the best rollout, execute the next action only

## Method

**CEM**
- Cross-Entropy Method
- Keep elite candidates only (like genetic algorithm)
- always consistent performance

**MPPI**
- Model predictive path integral
- weight candidates by return

# Dream to Control: Learning Behaviors by Latent Imagination

Scalable RL from pixels using a world model

Learn actor and value in imagination for long-sighted behaviors

Efficiently update actor by backprop through imagined sequences

#### Recurrent State Space Model

Recurrent Neural Network is
- deterministic
- nice capture of state dynamics
- can be overfitted

State Space Model is
- stochastic
- noisy when length is long

So, Dreamer v1 uses Recurrent State Space Model

## Training World Model

Let $o_t$ be the observed image, $a_t$ the action, $r_t$ the reward, and $s_t$ a compact latent state that summarizes the observation and action history. Dreamer learns two ways to obtain $s_t$:

$$
\begin{aligned}
P_t &= p_\theta(s_t\mid s_{t-1},a_{t-1},o_t)
&&\text{posterior, with the current image},\\
Q_t &= q_\theta(s_t\mid s_{t-1},a_{t-1})
&&\text{transition prior, from the previous state and action}.
\end{aligned}
$$

The training objective:

$$
\mathcal L_{\mathrm{model}}(\theta) =
\mathbb E\sum_t
\left[
-\log q_\theta(o_t\mid s_t)
-\log q_\theta(r_t\mid s_t)
+\beta D_{\mathrm{KL}}(P_t\Vert Q_t)
\right].
$$

The first two term make the latent state informative about images and rewards

The KL term makes the observation-informed posterior predictable by the prior

## Imagine a trajectory and estimate its return

Start at a posterior state $s_0$ inferred from replay, and index the imagined rollout from $0$ to $H$. At each step, the current policy samples an action and the world model predicts the next state. For continuous control, Dreamer writes the action sample as a differentiable function of Gaussian noise:

$$
\begin{aligned}
a_i &= \tanh\!\left(\mu_\phi(s_i)+\sigma_\phi(s_i)\odot\epsilon_i\right),
&\epsilon_i&\sim\mathcal N(0,I),\\
s_{i+1} &\sim q_\theta(\cdot\mid s_i,a_i),\\
\hat r_i &= \mathbb E_{q_\theta(r\mid s_i)}[r].
\end{aligned}
$$

The critic $v_\psi(s_i)$ estimates the future discounted return from $s_i$. Dreamer combines predicted rewards with critic estimates using a **$\lambda$-return**. In recursive form, the target on one sampled rollout is

$$
\begin{aligned} G_H &= v_\psi(s_H),\\ G_i &= \hat r_i+\gamma\left[(1-\lambda)v_\psi(s_{i+1}) +\lambda G_{i+1}\right], \qquad i=H-1,\ldots,0 . \end{aligned}
$$

## Training Actor Critic

The **actor** maximizes the returns across imagined states. The **critic** regresses onto those returns, treating each target as a fixed number during its update:

$$
\begin{aligned}
\max_\phi \quad
&\mathbb E_{\mathrm{imag}}\!\left[\sum_i G_i\right],\\
\min_\psi \quad
&\mathbb E_{\mathrm{imag}}\!\left[
  \sum_i \tfrac12\big(v_\psi(s_i)-\operatorname{stopgrad}(G_i)\big)^2
\right].
\end{aligned}
$$

During the actor update, the world-model and critic parameters stay fixed

Here, the actor learns the **derivative of world model**
- Action - world synchronizing

## Contribution

**Training efficiency was good**

**Better performance**
