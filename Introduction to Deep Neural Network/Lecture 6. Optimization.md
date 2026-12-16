# Global vs. Local Optima

We say $\theta^{\ast}$ is a **global optimum** if

$$
\forall\theta\in\mathbb R^D,\qquad \mathcal L(\theta^\ast)\le\mathcal L(\theta)
$$

We say $\theta^{\ast}$ is a **local optimum** if

$$
\exists\,\delta>0,\;\forall\theta\in\mathbb R^D,\quad \lVert\theta-\theta^\ast\rVert<\delta\ \Longrightarrow\ \mathcal L(\theta^\ast)\le\mathcal L(\theta)
$$

For check whether a parameter $\theta$ is a local minimum;
We use gradient vector and hessian matrix:

$$
\underbrace{\mathbf g(\theta)=\nabla_\theta\mathcal L(\theta)}_{\text{gradient vector}}\qquad\underbrace{\mathbf H(\theta)=\nabla_\theta^2\mathcal L(\theta)}_{\text{Hessian matrix}}
$$

## Condition of Local Optima

$\theta$ is a local minimum $\Rightarrow$ $g(\theta) = 0, H(\theta)$ is positive and semi-definite (necessary condition)
$g(\theta)=0, H(\theta)$ is positive definite $\Rightarrow$ $\theta$ is a local minimum (sufficient condition)

The prove based on second-order Taylor approximation of the loss function

$$
\mathcal L(\theta+\mathbf x)=\mathcal L(\theta)+\mathbf g(\theta)^\top\mathbf x+\tfrac12\mathbf x^\top\mathbf H(\theta)\mathbf x+o(\lVert\mathbf x\rVert^2)
$$

### Prove

#### Necessary Condition

For prove necessary condition,
We must show: if $\theta$ is local minimum, $g(\theta)=0, H(\theta)$ is positive semi-definite

Let's prove by prove contrapositive.
Contrapositive: if $g(\theta) = 0$ or $H(\theta)$ is not positive semi-definite, then $\theta$ is not local minimum

If $g(\theta)\neq 0$, we can move $\theta$ into the following $-g(\theta)$ direction with small distance, so $\theta$ is not optimal
If $H(\theta)$ is not positive semi-definite, there exists $\mathrm{x}$ such that $\mathrm{x}^{T}H(\theta)\mathrm{x}<0$, which can decrease the loss. So $\theta$ is not optimal.

#### Sufficient Condition

For prove sufficient condition,
We must show: if $g(\theta) = 0$ and $H(\theta)$ is positive definite, then $\theta$ is optimal

For $g(\theta) = 0$, for any $\mathrm{x}$ we choose $\mathcal{L}(\theta +\mathrm{x})>L(\theta)$ -> optimal
However, if $H(\theta)$ is positive semi-definite, the last term $o(\left\|\mathrm{x}\right\|^2)$ may negative, so $\theta$ may not be optimal
- *e.g. $L(x,y)=x^2-y^4$*

If $H(\theta)$ is indefinite, there is a direction decreases the loss

## Saddle Point

A **saddle point** has zero gradient but it is not a local optimum

![A saddle rises along one axis and falls along the other](figures/06-saddle-point.svg)

$$
f(x,y)=x^2-y^2,\qquad \nabla f(0,0)=\mathbf 0
$$

## Flat or Sharp Optima

Flat minimum of training function is generally better than sharp minimum;
- For testing function or true function is biased from training function, the loss of true function is significantly larger from sharp minimum than flat minimum
- For better generalization, flat minimum is good

![Equal shifts of a quadratic loss have a greater effect near the sharper minimum](figures/06-flat-and-sharp.svg)

# Optimization Algorithm

Naive Gradient Descent algorithm moves very slowly along the flat regions, because $g(\theta)\simeq 0$ for flat regions

There are few ways to escape those flat regions:
- Stochasticity
- Momentum updates
- Adaptive learning rates
- ...

## Gradient Descent with Momentum

Momentum methods **remember the previous updates**
- Move faster along directions that were previously updated
- Slow down along directions where the gradient has suddenly changed

$$
m_t = \beta m_{t-1}+g_{t-1}
$$

$$
\theta_t = \theta_{t-1}-\eta_tm_t
$$

Here, $m_t$ is the exponentially weighted moving average (EMA) of past gradients

It dampens oscillations and smoothens out the gradient updates

### Nesterov Momentum

The standard momentum can cause oscillation,

**Nesterov Momentum**
1. Make a "look ahead" step when using momentum
2. Compute the gradient with predicted future position

$$
m_{t+1}=\beta m_t-\eta_t\nabla\mathcal{L}(\theta_t+\beta m_t)
$$

$$
\theta_{t+1}=\theta_t+m_{t+1}
$$

This technique improves convergence speed and stability

### AdaGrad

It adjusts the learning rate dynamically based on the historical gradients size

$$
\Delta\theta_t=-\eta_t\frac{1}{\sqrt{s_t+\epsilon}}g_t
$$

$$
s_t=\sum_{i=1}^{t}g_i^2
$$

**Pros**: less sensitive to the choice of the learning rate
**Cons**: $s_t$ grows over time, causing the learning rate to be very small in after time step

### RMSProp

It adjusts the learning rate with historical gradients size, using exponential moving average

$$
\Delta\theta_t=-\eta_t\frac{1}{\sqrt{s_t+\epsilon}}g_t
$$

$$
s_t=\beta s_{t-1}+(1-\beta)g_t^2
$$

This prevents the learning from shrinking too fast

### Adam

$$
\begin{aligned}
m_t&=\beta_1m_{t-1}+(1-\beta_1)g_t, \\
s_t&=\beta_2s_{t-1}+(1-\beta_2)g_t^2, \\
\hat m_t&=\frac{m_t}{1-\beta_1^t},\qquad \hat s_t=\frac{s_t}{1-\beta_2^t}, \\
\Delta\theta_t&=-\eta_t\frac{\hat m_t}{\sqrt{\hat s_t+\epsilon}}.
\end{aligned}
$$

A combination of RMSProp and Momentum

Why do we correct bias?
- If we initialize $m_0 = s_0 = 0$, the first estimate $m_1=\beta\cdot m_0 + (1-\beta)g_1 = (1-\beta)g_1$, the changes become smaller than originally intended $\|g_1\|$
- This ensures more accurate moment estimates especially in early stages of training

Popular optimizer for DNNs

# Learning Rate Schedules

A **learning rate schedule** changes the step size $\eta_t$ over iterations $t$

With constant learning rate, SGD keeps bouncing and oscillate around optimal point

So we schedule learning rate $\eta$:
- **Large $\eta$ early**: Make fast progress toward optimal
- **Small $\eta$ late**: reduce the noise around optimal

## Step Decay

$$
\eta_t=\eta_0\cdot\gamma^{\left\lfloor t/s \right\rfloor}
$$

- Here, $s$ is a step size

Use case: ResNet, $\eta_0 = 0.1$, $\gamma = 0.1$, $s = 30$

 We can decay the learning rate **adaptively** when the validation loss stops improving

## Various Learning Rate Schedules

Decay learning rate smoothly instead in discrete steps:
- **Exponential decay**: $\eta_t = \eta_0\cdot r^t$
- **Polynomial decay**: $\eta_t = \eta_0(1-t/T)^p$
	- Here, if $p = 1$ this is linear decay
- **Inverse Square Root Decay**: $\eta_t = \eta_0/\sqrt{t}$
	- No need to determine additional hyperparameter

**Cosine annealing**: decrease $\eta_t$ along a half of cosine curve

$$
\eta_t = \eta_{\min}+\frac{1}{2}(\eta_{\max}-\eta_{\min})\left(1+\cos\left(\frac{t}{T}\pi\right)\right)
$$

- **popular default** for modern deep networks
- It starts from $\eta_{\max}$ when $t=0$ and gradually decreases to $\eta_{\min}$ when $t = T$

## Warmup

Start with a small $\eta_t$ and increase it linearly

$$
\eta_t = \frac{t}{T_w}\eta_{\max}\quad\;\text{for}\;\;t\le T_w
$$

Why do we do this?
- At initialization, gradients can be very large and unstable
- Adam's $s_t$ is low at initial step -> learning rate becomes very large
- With a large batch and large $\eta$, early training can diverge

In practice, warmup is used with a decay schedule
- *e.g. warmup + cosine, linear, inverse square root, ...*

## Learning Rate and Batch Size

For general, the **Linear Scaling Rule** is applied: if the batch size is multiplied by $k$, multiply $\eta$ by $k$

For adaptive gradient method such as **RMSprop** or **Adam**, $\eta\propto\sqrt{k}$

## Gradient Clipping

We do **gradient clipping**: rescale the gradient if its norm exceeds a threshold c

$$
g\longleftarrow \min\left(1,\frac{c}{\|g\|}\right)g
$$

- If $\|g\|<c$, it stays
- If $\|g\|>c$, the gradient size is clipped into size $c$

## Weight Decay

With some gradient of parameter size loss, shrink parameters at every step by its size

$$
\begin{array}{l}\theta_{t+1} =(1-\eta\lambda)\theta_t-\eta g_t \\ \qquad = \theta_t - \eta(g_t+\lambda\theta_t) \end{array}
$$

It keeps the weights small

For SGD, weight decay is adding **L2 Panelty** to the loss

$$
\mathcal{L}(\theta)+\frac{\lambda}{2}\|\theta\|^2\Rightarrow\theta_{t+1}=\theta_{t}-\eta(g_t+\lambda\theta_t)
$$

In adaptive methods, gradient size flows into $s_t$ too, so the parameters with large gradients are decayed less -> inconsistent, weaker decay

With **AdamW**, decouple weight decay from adaptive gradient step:

**Adam with an $L_2$ penalty**

$$
\begin{aligned}
g_t&=\nabla\mathcal L(\theta_{t-1})+\lambda\theta_{t-1}, \\
m_t&=\beta_1m_{t-1}+(1-\beta_1)g_t, \\
s_t&=\beta_2s_{t-1}+(1-\beta_2)g_t^2, \\
\hat m_t&=\frac{m_t}{1-\beta_1^t},\qquad \hat s_t=\frac{s_t}{1-\beta_2^t}, \\
\theta_t&=\theta_{t-1}-\eta_t\frac{\hat m_t}{\sqrt{\hat s_t+\epsilon}}.
\end{aligned}
$$

**AdamW**

$$
\begin{aligned}
g_t&=\nabla\mathcal L(\theta_{t-1}), \\
m_t&=\beta_1m_{t-1}+(1-\beta_1)g_t, \\
s_t&=\beta_2s_{t-1}+(1-\beta_2)g_t^2, \\
\hat m_t&=\frac{m_t}{1-\beta_1^t},\qquad \hat s_t=\frac{s_t}{1-\beta_2^t}, \\
\theta_t&=\theta_{t-1}-\eta_t\left(\frac{\hat m_t}{\sqrt{\hat s_t+\epsilon}}+\lambda\theta_{t-1}\right).
\end{aligned}
$$

- It uses pure weight decay, not degraded by weight decay term with $s_t$
- One of the most popular optimizer for modern DNN

# Exponential Moving Average of Weights

For a target model parameter, keep a **moving average of the parameters** and use it for evaluation

$$
\bar{\theta_t}=\alpha\cdot\bar{\theta}_{t-1}+(1-\alpha)\cdot\theta_t
$$

Same idea as momentum on parameters

Smooths out short-term fluctuations and high-frequency noise

Reduces overfitting and improves generalization (like ensemble method -> reduces variance)

A common choice for the teacher in many distillation setups

This technique is widely used, in image generation and self-supervised learning
