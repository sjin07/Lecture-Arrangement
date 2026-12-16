We have to decrease Generalization Gap

$$
\mathcal L(\theta;p^\ast)-\mathcal L(\theta;\mathcal D_{\mathrm{train}})
$$

In practice, $p^\ast$ is estimated on a held-out **validation** set

We can diagnose the **learning curve**, in which the model is overfitting or underfitting
- **Overfitting**: training loss keeps decreasing, while validation loss increasing

# Regularization

**Regularization** is adding **constraints** on the solution beyond fitting the training data
- For many solutions fit the training data equally well -> constraints decide which one to pick
- Prevents overfitting: model can fit the noise
- Training error cannot decrease by adding constraints, but test error can

## Parameter Norm Panelties

Penalize the **magnitude** of the parameters with norm $\Omega$

$$
\widetilde{\mathcal L}(\theta)=\mathcal L(\theta)+\lambda\Omega(\theta)
$$

Here, $\lambda\ge 0$ controls the strength of the regularization
Different norms prefer different shapes of the parameter vector

It usually applied on **weights** only, not to biases

### L2 Regularization

For ridge regression,

$$
\begin{aligned}
\Omega(\theta)&=\frac12\lVert\theta\rVert_2^2, \\
\nabla\widetilde{\mathcal L}(\theta)&=g+\lambda\theta, \\
\theta_{t+1}&=(1-\eta\lambda)\theta_t-\eta g_t.
\end{aligned}
$$

Identical to **weight decay** for SGD

Each step shrinks each weight in proportion to its magnitude

### L1 Regularization

For LASSO, using a subgradient at zero,

$$
\begin{aligned}
\Omega(\theta)&=\lVert\theta\rVert_1=\sum_i|\theta_i|, \\
\nabla\widetilde{\mathcal L}(\theta)&=g+\lambda\operatorname{sign}(\theta).
\end{aligned}
$$

A constant gradient push toward 0, even for tiny weights

Small weights become **exactly 0** -> generates **sparse** solutions

#### Why L1 Regularization yield sparse solutions?

For $\lambda$, $B_1 = \left\|w^\ast\right\|_1$ and $B_2=\left\|w^\ast\right\|_2$ be $\mathcal{l}_1$ and $\mathcal{l}_2$ norm,
The regularized optimizations are equivalent to the followings:

For corresponding choices of the penalty and bounds $B_1,B_2$,

$$
\begin{aligned}
\min_{\mathbf w}\left[\mathcal L(\mathbf w)+\tfrac{\lambda}{2}\lVert\mathbf w\rVert_2^2\right]&\ \Longleftrightarrow\ \min_{\lVert\mathbf w\rVert_2^2\le B_2^2}\mathcal L(\mathbf w), \\
\min_{\mathbf w}\left[\mathcal L(\mathbf w)+\lambda\lVert\mathbf w\rVert_1\right]&\ \Longleftrightarrow\ \min_{\lVert\mathbf w\rVert_1\le B_1}\mathcal L(\mathbf w).
\end{aligned}
$$

For L2 norm, the optimization space becomes:

![A loss contour touches the circular constraint away from either axis](figures/07-euclidean-ball.svg)

- Here, for the solution of loss function, parameters usually on the positive side

For L1 norm, the optimization space becomes:

![A loss contour touches the diamond at a corner where the first weight is zero](figures/07-l1-ball.svg)

- Here, for the solution of loss function, the optimization bound meets at the sharp point of L1 regularization, so some parameters become 0

Also, L2 normalization decreases the speed when parameters get 0, but L1 normalization makes the gradient equally fast even the parameters get 0

### L0 Regularization

**L0 norm** is the number of **nonzero** parameters

This is the most direct way to get **sparse** solutions

But it is hard to optimize:
- The gradient is 0 almost everywhere
- Exact minimization is NP-hard problem

Here, L1 norm is the closest **convex** surrogate of L0, so L1 is used for sparsity

### L$\infty$ regularization

$$
\Omega(\theta)=\lVert\theta\rVert_\infty=\max_i|\theta_i|
$$

- Only the largest weight is panalized
- Small weights are left untouched & large weights get the gradient of its magnitude
- Rarely used in deep learning

## Norm Penalties vs. Constraints

Norm penalty gives the part of norm gradient on the loss function, this is called **implicit constraint**

**Explicit constraints**: take a gradient step, and **project** the parameter onto the constraint region

$$
\theta\leftarrow\Pi_{\{u\,:\,\Omega(u)\le k\}}\!\left(\theta-\eta\nabla\mathcal L(\theta)\right)
$$

- **Pros**
	- We can make the parameter norm bounded into $k$ directly
	- No shrinking when the weights are already small
	- Stable with large learning rates
- **Cons**
	- Extra projection step (L2 norm or L$\infty$ has closed form but no to others)
	- A hard limit: the parameter only exists on the boundary

## Early Stopping

Why is it regularizing?
- Parameters move gradually from $\theta_0$ to optimal, stopping early to get $\theta^\ast$
- This has similar effect to **L2 regularization**

## Data Augmentation

More data is the best regularizer, collecting it is expensive

**Data augmentation**: create new training examples with transformations that **preserve the label**
- Injects prior knowledge (*e.g. color changed can't make a dog image into a cat image*)
- Applied randomly on fly, model trained with variety

Data augmentation with **mixing**: modify the labels as well
- **Cutout**: erase a random patch (label unchanged)
- **Mixup**: mix two images with weights, change label with each weight
- **CutMix**: paste a patch from another image, mix the labels by area of each image

Requires **domain knowledge**
- *e.g. Rotating a character may change its semantic*

## Dropout

**Dropout**: randomly drop units during training
- Each step, each unit is dropped with probability $p$
- New random mask for every step
- At test time, all units are used

There exists **train/test mismatch**: $\mathbb{E}[\tilde{h}_j]=(1-p)h_j$ in training, $h_j$ in test
1. Multiply by $(1-p)$ of output at test time
2. Inverted dropout scales at training time, dividing each output unit with $(1-p)$

Three views why dropout works
1. **Ensemble**: Each mask defines a sub-network, they makes ensemble
2. **Co-adaptation**: specific units can't dominate the results
3. **Noise**: noise on hidden units, act like regularization in feature space

Usually it applied after the activation, $p=0.5$ for hidden, $p=0.2$ for inputs

It doesn't need when model underfits

Some variants:
- **Spatial dropout**: drop entire feature maps in CNNs
- **DropConnect**: drop individual weights instead of units
- **Stochastic depth**: drop the block and use residual only

---

Regularization adds constrains on the soution
- **Explicit**: norm penalties, data augmentation, dropout
- **Implicit**: SGD noise, early stopping
- **Built into the model**: the architecture removes functions the model does not need
	- *e.g. we exploit spatial invariance in CNN*

# Weight Initialization

For **initializing weights**
- **All same**: the symmetry is never broken, every weight combination stays same
- **Too small**: gradient vanishing
- **Too large**: exploding or saturation

To keep the variance of activations same across layers, we apply several ideas:

$$
\operatorname{Var}\big(\mathbf h^{(1)}\big)\approx\operatorname{Var}\big(\mathbf h^{(2)}\big)\approx\cdots\approx\operatorname{Var}\big(\mathbf h^{(L)}\big)
$$

## Xavier (Glorot) Initialization

Task: **Derivation**

It balances the forward and backward passes of regarding only weights transformation

$$
\operatorname{Var}(w)=\frac{2}{n_{\mathrm{in}}+n_{\mathrm{out}}}
$$

We can choose Xavier normal and Xavier uniform

$$
\begin{aligned}
\text{Xavier normal}\quad &w\sim\mathcal N\!\left(0,\frac{2}{n_{\mathrm{in}}+n_{\mathrm{out}}}\right), \\
\text{Xavier uniform}\quad &w\sim\mathcal U\!\left(-\sqrt{\frac{6}{n_{\mathrm{in}}+n_{\mathrm{out}}}},\sqrt{\frac{6}{n_{\mathrm{in}}+n_{\mathrm{out}}}}\right).
\end{aligned}
$$

This assumes activations are roughly linear around 0 (tanh, sigmoid)
- This is not true for ReLU

## He (Kaiming) Initialition

Initialization methods for ReLU networks

Task: Derivation of $Var(w)=\frac{2}{n_{\text{in}}}$

$$
\begin{aligned}
\text{He normal}\quad &w\sim\mathcal N\!\left(0,\frac{2}{n_{\mathrm{in}}}\right), \\
\text{He uniform}\quad &w\sim\mathcal U\!\left(-\sqrt{\frac{6}{n_{\mathrm{in}}}},\sqrt{\frac{6}{n_{\mathrm{in}}}}\right).
\end{aligned}
$$

---

With activation **gain**, we can write the each initialization with:

$$
\begin{aligned}
\text{Xavier}\qquad\operatorname{Var}(w)&=\mathrm{gain}^2\cdot\frac{2}{n_{\mathrm{in}}+n_{\mathrm{out}}}, \\
\text{He}\qquad\operatorname{Var}(w)&=\mathrm{gain}^2\cdot\frac{1}{n_{\mathrm{in}}}.
\end{aligned}
$$

Here, $n_{\text{out}}$ can replace $n_{\text{in}}$ to preserve the variance of **gradients** instead

# Normalization

All layers are updated at the same time
- Small weight updates in earlier layers accumulates, the distribution of the inputs to later layers shifts
- So, later layers may not fit to the same data

This called **internal covariate shift**

So we **normalize the activations** of each layer, at every step

## Batch Normalization

For each feature, we normalize over the mini-batch

$$
\begin{aligned}
\mu_{\mathcal B}&=\frac{1}{m}\sum_{i=1}^m x_i,\qquad &\sigma_{\mathcal B}^2&=\frac{1}{m}\sum_{i=1}^m(x_i-\mu_{\mathcal B})^2, \\
\hat x_i&=\frac{x_i-\mu_{\mathcal B}}{\sqrt{\sigma_{\mathcal B}^2+\epsilon}},&y_i&=\gamma\hat x_i+\beta.
\end{aligned}
$$

Here, Batch Normalization usually between the linear layer and the activation
- It controls the input range of the activation
- The bias of the linear layer becomes redundant ($\beta$ plays its role)

At test time, we keep **running averages** of the batch statistics, use it.

$$
\begin{aligned}
\hat\mu&\leftarrow(1-\alpha)\hat\mu+\alpha\mu_{\mathcal B}, \\
\hat\sigma^2&\leftarrow(1-\alpha)\hat\sigma^2+\alpha\sigma_{\mathcal B}^2.
\end{aligned}
$$

For batch norm,
- **Pros**
	- Much higher learning rate -> faster convergence
	- Less sensitive to initialization
	- Mild regularization from the noise of the batch statistics
- **Caveats**
	- Small batches -> noisy statistics, worse performance
	- Behaves differently in training and test
	- Each output depends on the **other examples**

## Layer Normalization

It normalize over the **features** of each example

$$
\begin{aligned}
\mu&=\frac{1}{d}\sum_{j=1}^d x_j,\qquad \sigma^2=\frac{1}{d}\sum_{j=1}^d(x_j-\mu)^2, \\
y_j&=\gamma_j\frac{x_j-\mu}{\sqrt{\sigma^2+\epsilon}}+\beta_j.
\end{aligned}
$$

- It independent of the batch, same computation at training and testing
- In various sequence length or batch size, it can be applied in the same way (*e.g. transformer, RNN*)

## RMSNorm

Layer Norm without the mean subtraction

$$
y_j=\gamma_j\frac{x_j}{\operatorname{RMS}(\mathbf x)},\qquad\operatorname{RMS}(\mathbf x)=\sqrt{\frac{1}{d}\sum_{j=1}^d x_j^2+\epsilon}
$$

- Simpler and Faster, with similar accuracy

Empirically re-centering (subtract with $\mu$) has much little effect than re-scaling (divide by $\sigma$), we only do rescaling
