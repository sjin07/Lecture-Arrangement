Policy based learning algorithms uses only policy function, and there is no value function.

# Policy Based Reinforcement Learning

Previously, a policy is generated from the action-value function in Q learning, by bellman optimality equation.

## Properties of Policy-based RL

**Advantages**
- Better convergence properties, due to no bootstrapping
- Effective in high-dimensional or continuous action spaces
- Can learn stochastic policies -> some case, stochastic policy is the optimal

**Disadvantages**
- Less stable during training process due to high variance
- Sample inefficient

## Policy Optimization

Policy optimization requires to find the best parameters $\theta$ to maximize:

$$
J(\theta)=\mathbb{E}_{\pi_\theta}\left[\sum \gamma\cdot R\right]=\mathbb{E}_{\tau\sim \pi_\theta(\tau)}[r(\tau)]
$$

And since this is not differentiable, we use trick to calculate the gradient with log:

$$
\nabla_\theta J(\theta)=\mathbb{E}_{\tau\sim\pi_{\theta}(\tau)}\left[\left(\sum_{t=1}^{T}\nabla_\theta \log\pi_\theta(a_t|s_t)\right)\left(\sum_{t=1}^{T}r(s_t,a_t)\right)\right]
$$

Here, we do not need to know an environment dynamics

## Differentiable Policy Classes

For discrete action space, we use softmax function -> expect each logits

For continuous action space, we use gaussian function -> expect $\mu$ and $\Sigma$

## Monte-Carlo Policy Gradient (REINFORCE)

**Reducing Variance**
- Since true return has high variance, at step t, we only observes after the timestep t

## Baselines in Policy Gradients

We subtract a baseline function $B(s)$ from the policy gradient return:

$$
\sum_{t'=t}^{T}R(s_{t'},a_{t'},s_{t' + 1})-b(s_t)
$$

This acts like advantage.

Good baseline is the state value function $B(s)=V_\pi(s)$

This results in faster and more stable policy learning

Baseline does not introduce bias is proven.

Since $V_\pi(s)$ can't be computed exactly, so it has to be approximated

### Vanilla Policy Gradient Algorithm

Fit the value function with policy $\pi_k$

$$
\phi_k = \underset{\phi}{\operatorname{arg\,min}}\mathbb{E}_{s_t,\hat{R}_t\sim\pi_k}[(\hat{R}_t-V_{\phi}(s_t))^2]
$$

This is still policy based, because value function parameter follows the policy

# Actor Critic

It uses learned value function and learned policy

Monte-Carlo policy gradient still has high variance:
- Still using return; the episode must be ended
- High variance

Using bootstrapping to train the model.

## Reducing Variance Using a Critic

We can use a critic to estimate the action-value function:

$$
Q_w(s,a)\simeq Q_{\pi_{\theta}}(s,a)
$$

We can use it as a return:

$$
\nabla_\theta J(\theta)\simeq \mathbb{E}_{\pi_\theta}[\nabla_\theta \log\pi_\theta (s,a)Q_w(s,a)]
$$

## Estimating the Advantage Function

Subtracting the value function of the Q function, can reduce variance significantly.

There are several ways to predict advantage function,

$$
\nabla_\theta J(\pi_\theta)=\mathbb{E}_{\tau\sim\pi_\theta}\left[\sum_{t=0}^{T}\nabla_\theta \log\pi_\theta (a_t | s_t)\Phi_t\right]
$$

$$
\Phi_t = R(\tau)
$$

- Use just return

$$
\Phi_t = \sum_{t' = t}^{T}R(s_{t'}, a_{t'}, s_{t'+1})
$$

- Use reward to go

$$
\Phi_t = \sum_{t' = t}^{T}R(s_{t'}, a_{t'}, s_{t'+1}) - b(s_t)
$$

- Subtract baseline; Vanilla Policy Gradient

Use $\Phi_t$ as:

$$
A(s,a) = Q_w(s,a)-V_v(s)
$$

- Training both Q function and Value function.

$$
\text{TD error}=(r_{t+1}+\gamma V_v(s_{t+1}))-V_v(s_t)
$$

- Predict Q value with learned V function
