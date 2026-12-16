# Generative Adversarial Networks

Generative Adversarial Network allows us to **draw samples from** $p(x)$, instead of explicitly model $p(x)$

Introduce a latent variable $z$ with sample prior $p(z)$, with $x=G(z)$, we wants $p_G = p_{data}$

Training two network:
- **Generator Network** $x = G(z)$, generating realistic image to deceive discriminator
- **Discriminator Network** $D$, distinguish real image into real, fake (generated) image into fake

## Training Objective

$$
\begin{aligned}&\min_G\max_D\left(E_{x\sim p_{data}}[\log D(x)]+E_{z\sim p(z)}[\log(1-D(G(z)))]\right)\\=&\min_G\max_DV(G,D)\end{aligned}
$$

- Jointly training $G$ and $D$ with **minimax game**

Here,
- **Discriminator**:
	- $\max_D(E_{x\sim p_{data}}[\log D(x)])$ : $D(x)=1$ for real data $x$
	- $\max_D(E_{z\sim p(z)}[\log(1-D(G(z)))])$: $D(G(z))=0$ for fake data $G(z)$
- **Generator**:
	- $\min_G(E_{z\sim p(z)}[\log (1-D(G(z)))])$: $D(G(z))=1$ for fake data $G(z)$

### Training Process

For $t$ in $1,\dots, T$:
1. **Update** $D$: $D = D + \alpha_D\frac{\partial{V}}{\partial{D}}$ (*e.g. training 5 times*)
2. **Update** $G$: $G=G+\alpha_G\frac{\partial{V}}{\partial{G}}$ (*e.g. training 1 time*)

#### Training Detail

Train $G$ to minimize $-\log D(G(z))$ instead of $\log(1-D(G(z)))$
- At the beginning of training, generator is bad -> $\log(1-D(G(z)))$ almost 0, gradient is also 0
- Using $-\log D(G(z))$, $G$ gets strong gradient at start of training

![The non-saturating loss gives a stronger generator gradient when the discriminator assigns a small probability.](figures/14-generator-gradients.svg)

### Equilibrium of GAN Training Object

The minimax game achieves **global minimum** when $p_G = p_{data}$

$$
\begin{aligned}
\min_G\max_D V(G, D)&= \min_G\max_D\left(E_{x\sim p_{data}}\left[\log D(x)\right]+E_{z\sim p(z)}\left[\log\left(1-D\left(G(z)\right)\right)\right]\right)
\\
&= \min_G\int_X\max_D\left(p_{data}(x)\log D(x)+p_G(x)\log(1-D(x))\right)dx
\end{aligned}
$$

With inner term $\max_D\left(p_{data}(x)\log D(x)+p_G(x)\log(1-D(x))\right)$, the optimal discriminator is:

$$
D_{G}^{\ast}(x)=\frac{p_{data}(x)}{p_{data}(x)+p_G(x)}
$$

To insert that $D_{G}^{*}$ into the formula,

$$
\begin{aligned}
\min_G\max_D V(G, D)&= \min_G(2\cdot JSD(p_{data},p_G)-\log 4)
\end{aligned}
$$

With minimizing jenson-shannon divergence, the optimal generator is:

$$
p_G(x) = p_{data}(x)
$$

Jenson-Shannon Divergence is smoother, symmetric version of KL divergence

$$
JSD(P,Q) = \frac{1}{2}\int_xp(x)\frac{p(x)}{\frac{1}{2}(p(x)+q(x))}dx+\frac{1}{2}\int_xq(x)\frac{q(x)}{\frac{1}{2}(p(x)+q(x))}dx
$$

## Difficulty in Training GANS

VAE is a proper bayesian model with clear objective and cost function
- **stable** to train
- posterior approximation is often **oversimplified**

GAN can learn
- the approximation is **complex**
- training is **unstable**

With training GANs,
- **Non-convergence**: the cost is osciliating without reaching an equilibrium
- **Lack of Meaningful Loss Metric**: JSD is not good estimator of quality. Same loss, different quality
- **Mode Collapse**: model generates only few modes of distribution

## Wasserstein-GAN (WGAN)

WGAN uses Wasserstein Distance, or **Earth Mover's (EM) distance**
- moving the piles of dirt from current distribution to target distribution at **minimum cost**

When two distributions are located:

$$
\forall(x,y)\in P, x= 0,y\sim U(0,1)
$$

$$
\forall(x,y)\in Q, x=\theta,0\le\theta\le 1,y\sim U(0, 1)
$$

When $\theta\neq 0$,

$$
D_{KL}(P\|Q)=+\infty
$$

$$
D_{KL}(Q\|P)=+\infty
$$

$$
D_{JS}(P,Q)=\frac{1}{2}\left(\sum_{x=0,y\sim U(0,1)}1\cdot\log{\frac{1}{1/2}}+\sum_{x=\theta,y\sim U(0,1)}1\cdot\log{\frac{1}{1/2}}\right)=\log{2}
$$

- With Jenson-Shannon Divergence, always constant $\log{2}$ no matter how large $\theta$ is

$$
W(P,Q)=\mid\theta\mid
$$

**WGAN** can learn multi-modal distributions, without mode collapse

## Summary

Adversarial training between generator & discriminator -> generator learns to produce realistic data
No explicit likelihood -> no need to define or optimize a likelihood function

**Pros**
- Generate sharp, high-quality images
- No explicit model density -> more flexibility in generation
- Achieves SOTA results in image synthesis

**Cons**
- Unstable training dynamics (*e.g. mode collapse, vanishing gradients*)
- No direct way to reverse $G$ (*e.g $x\to z$ is impossible*)
- Lacks principled likelihood estimation -> harder to evaluate quantitatively

# Normalizing Flows

Constructing **complex** distribution $p(x)$ from **simple** base distribution $p(u)$ with multi-step **invertible** transformation $f$

Let real data $x = f(u)$, where $u\sim p(u)$, the density $p(x)$ can be computed using change-of-variables:

$$
p_x(x)=p_u(g(x))|\det{J}_g(x)|=p_u(u)|\det{J_f(u)}|^{-1}
$$

- $g(x)=f^{-1}(x)=u$

## Training Transformation $f$

Maximizing the likelihood of $p_x(x)$

$$
\log p_\theta(x_i) =
\log p_U\!\left(g_\theta(x_i)\right) +
\log\left|\det J_{g_\theta}(x_i)\right|.
$$

With layered transformation,

$$
\ell(x;\theta_1,\ldots,\theta_K) =
-\log p_U(z_0)
-\sum_{k=1}^{K}\log\left|\det J_{g_k}(z_k)\right|.
$$

#### Linear Transformation

For linear transformation: $x = f(u)=Au + b$,
- $\mid\det{J_f}\mid = \det{A}$
- The inverse is: $u=f^{-1}(x)=A^{-1}(x-b)$

It takes $O(D^3)$, if $A$ is diagonal or triangular, calculating it takes $O(D^2)$

### Coupling Flows

![One part of the input passes through unchanged and sets the parameters of an invertible map on the other part.](figures/14-coupling-layer.svg)

*Reference — [Coupling flow architecture on ResearchGate](https://www.researchgate.net/figure/Coupling-architecture-On-the-left-is-a-single-layer-of-coupling-flow-described-in_fig1_335419587)*

**Procedure**
- Split the input $u\in R^{D}$ into two subspaces: $(u^{A},u^{B})\in R^{d}\times R^{D-d}$
- A bijection function $\hat{f}(\cdot;\theta):R^d\to R^d$ parameterized by $\theta$
- Define the function $x=f(u)$ as follows:

$$
x^{A}=\hat{f}(u^{A};\theta(u^{B})),x^{B}=u^{B}
$$

Here, the function is invertible

$$
u^{A}=\hat{f}^{-1}(x^{A};\theta(x^{B})),u^{B}=x^{B}
$$

The jacobian of full function $f$ is block triangular:

$$
J(f)=\begin{bmatrix}\partial{x^A}/\partial{u^{A}} & \partial{x^A}/\partial{u^B} \\ \partial{x^B}/\partial{u^A} & \partial{x^B}/\partial{u^B}\end{bmatrix}=\begin{bmatrix}J(\hat{f}) & \partial{x^A}/\partial{u^B} \\ 0 & I\end{bmatrix}
$$

Thus, $\det{J(f)}=\det{J(\hat{f})}$

#### NICE

Additive Coupling Layers
- Let split $u$ into $(a, b)$, split $x$ into $(u, v)$

Forward mapping:

$$
u=a,\qquad v=b+t(a).
$$

Inverse mapping:

$$
a=u,\qquad b=v-t(u).
$$

Here, $t$ is a neural network parameterized by $\theta$

Jacobian of forward mapping:

$$
J_{\text{NICE}}=
\begin{pmatrix}
I&0\\
J_t(a)&I
\end{pmatrix},
\qquad
\det J_{\text{NICE}}=1.
$$

Here, $\det{J}=1$. $f$ is **volume preserving**

#### Real-NVP

Non-volume preserving extension of NICE

Split the input same as NICE

Forward mapping:

$$
u=a,\qquad v=b\odot e^{s(a)}+t(a).
$$

Inverse mapping:

$$
a=u,\qquad b=(v-t(u))\odot e^{-s(u)}.
$$

Jacobian of forward mapping:

$$
J_{\text{Real NVP}}=
\begin{pmatrix}
I&0\\
\displaystyle\frac{\partial v}{\partial a}&
\operatorname{diag}(e^{s(a)})
\end{pmatrix},
\qquad
\log|\det J_{\text{Real NVP}}|=\sum_j s_j(a).
$$

Here, $f$ is **Non-volume preserving**

### Autoregressive Flows

Using the parameterized function with all previous input

$$
\begin{aligned}
\text{Forward }(z\to x):\qquad
x_i &= \mu_i(x_{<i})+\sigma_i(x_{<i})z_i,\\[4pt]
\text{Backward }(x\to z):\qquad
z_i &= \frac{x_i-\mu_i(x_{<i})}{\sigma_i(x_{<i})}.
\end{aligned}
$$

The function is scalar, bijection

### Residual Flows

With using residual block, with **normalized weight matrices** by an estimate of their **spectral norms** during training

$$
f_\theta(u)=u+g_\theta(u).
$$

The residual network $g_\theta$ is constrained to be a contraction. For some $0\le c<1$,

$$
\|g_\theta(u)-g_\theta(v)\|\le c\|u-v\|.
$$

- With this condition, $g(u)$ is invertible

**Pros**: Any architecture can be used
**Cons**: exact likelihood and analytic inverse are unavailable to compute

## Summary

**Pros**
- **exact likelihood** can be computed
- **invertible and bijective** mapping between data and latent space
- **efficient sampling**
- **stable training**

**Cons**
- **invertibility constraints** limit architecture flexibility
- **jacobian determinant** needs to be tractable, this restricts expressiveness
- **often requires many layers** to model complex distributions
- **less effective for high-dimensional data** compared to diffusion or energy based model

# Energy-Based Models

Energy-based model can be written as:

$$
p_\theta(x)=\frac{\exp(-\mathcal{E}_\theta(x))}{Z_\theta}
$$

Here, $Z_\theta$ is **partition function**, constant with $x$

**Pros**: the energy function can be any kind of function
**Cons**: computation of the likelihood and drawing samples from the model are generally intractable

## Training EBMs

**Maximum Likelihood Estimation** to maximize the likelihood of probability of $x$

$$
l(\theta)=\mathbb{E}_{x\sim p_D}\left[\log{p_\theta(x)}\right]
$$

Maximum-likelihood training minimizes the average negative log-likelihood:

$$
\mathcal L(\theta) =
-\mathbb E_{x\sim p_{\mathrm{data}}}[\log p_\theta(x)] =
\mathbb E_{x\sim p_{\mathrm{data}}}[E_\theta(x)]
+\log Z_\theta.
$$

Differentiating the partition function gives
$\nabla_\theta\log Z_\theta=-\mathbb E_{x\sim p_\theta}[\nabla_\theta E_\theta(x)]$, so

$$
\boxed{
\nabla_\theta\mathcal L =
\mathbb E_{x\sim p_{\mathrm{data}}}[\nabla_\theta E_\theta(x)] -
\mathbb E_{x\sim p_\theta}[\nabla_\theta E_\theta(x)].
}
$$

Let $x_1,\ldots,x_N$ be the real data points and $\tilde x_1,\ldots,\tilde x_M$ be samples generated by the current model $p_\theta$. Replace each expectation with its sample average.

$$
\boxed{
\nabla_\theta \mathcal L(\theta)
\;\approx\;
\frac{1}{N}\sum_{i=1}^{N}\nabla_\theta E_\theta(x_i) -
\frac{1}{M}\sum_{j=1}^{M}\nabla_\theta E_\theta(\tilde x_j)
}
$$

## Sampling from EBMs

Using **Langevin MCMC sampling**

Because $Z_\theta$ is constant with respect to $x$, the gradient of the log-density is simply

$$
\nabla_x\log p_\theta(x)=-\nabla_x E_\theta(x).
$$

Starting from an initial point $x_0$, often random noise, repeat

$$
x_{k+1} =
x_k-\epsilon\,\nabla_x E_\theta(x_k)
+\sqrt{2\epsilon}\,\xi_k,
\qquad
\xi_k\sim\mathcal N(0,I)
\quad\text{independently}.
$$

### Contrastive Divergence

MCMC sampling is expensive, using replay buffer and data augentation during MCMC sampling
- Sample another image from the middle of MCMC sampling

# Score Matching

For a density $p(x)$ on $\mathbb R^d$, its score is

$$
s_p(x)=\nabla_x\log p(x).
$$

- if two score functions match, the model has same distribution
- unlike EBMs, does not depend on normalizing constant $Z_\theta$

## Denoising Score Matching

Add Gaussian noise to each sample, $Y=X+\sigma\varepsilon$, with $\varepsilon\sim\mathcal N(0,I)$ independent of $X$. The conditional score is known:

$$
\nabla_y\log p(y\mid x)=-\frac{y-x}{\sigma^2}.
$$

So you can train by regression against the noise you generated:

$$
\mathcal L_{\mathrm{DSM}}(\theta) =\frac12\mathbb E_{X,\varepsilon}
\left[\left\|s_\theta(Y,\sigma)+\frac{\varepsilon}{\sigma}\right\|^2\right].
$$

The optimal squared-error prediction is the conditional mean of the target. If $p_\sigma$ is the density of the noisy samples, then

$$
s^*(y,\sigma) =\mathbb E\!\left[-\frac{\varepsilon}{\sigma}\,\middle|\,Y=y\right] =\nabla_y\log p_\sigma(y).
$$

# Diffusion Models

DSM learns to denoise data at one noise level, diffusion models learn to denoise at many noise levels

## Diffusion Model Processes

**Diffusion (forward) process**: markov chain gradually adds noise until original signal is destroyed

**Sampling (backward) process**: Markov chain with learned gaussian denoising transition starting from standard gaussian noise

**DDPM**
- use fixed constants for $\beta_t$
- DDPM iteratively denoise the data from previous step
- Denoising step is deterministic

## Variation on Sampling Process

### Progressive Distillation

Distill a trained sampler into a model, with fewer sampling steps

In every progressive distillation iteration, halving the sampling steps

![Distilling pairs of denoising updates reduces a four-step sampler to two steps and then one.](figures/14-progressive-distillation.svg)

### Classifier Guidance

Train a classifier $p_{\phi}(y\mid x_t, t)$ on noisy images $x_t$

Use gradients $\nabla_{x_t}\log{p_\phi(y\mid x_t, t)}$ to guide the diffusion sampling process
- gradients on class direction

### Classifier-free Guidance

Use conditional distributions using a single diffusion model

## Several Architectures on Diffusion Model

**U-Net**: conv and deconv layers

**Latent Diffusion Models**: use diffusion process inside of latent space

**Diffusion Transformer**: use diffusion blocks with transformer instead of CNN
