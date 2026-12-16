# Generative Models

A **generative model** predicts $p_\theta(x)$
- the data $x\in\mathcal{X}$ can be anything: *e.g. images, texts, graphs, ...*
- If the context $c\in \mathcal{C}$ is given, the model $p_\theta(x|c)$ is conditional

An explicit form of $p_\theta(x)$ is not requirement of generative models
- sampling data from distribution $x\sim p_\theta(x)$
- unnormalized probability $p_\theta(x)\propto \exp(-E_\theta(x))$

### Difference between Generative Models

#### **Density**: does the model support pointwise evaluation of the probability density $p_\theta(x)$?

**Explicit Models**:
- Autoregressive models, normalizing flows, energy-based models
- Can compute $p_\theta(x)$ explicitly

**Implicit Models**:
- GANs
- No well-defined density

#### **Sampling**: does the model support generating new samples $x\sim p_\theta(x)$?

**Fast Sampling**:
- VAEs, GANs, and flows
- single forward

**Slow Sampling**:
- EBMs, ARM, and diffusion
- multiple iterations

#### **Training**: what kind of method is used for parameter estimation?

**Exact maximum likelihood estimation** (MLE)
- Autoregressive models, flows

**An approximation to the likelihood**
- VAEs, diffusion models - a lower bound
- EBMs - an approximation

**Min-Max Training**
- GANs

#### **Latents**: does model use latent vector to generate $x$?

**No latents**:
- Autoregressive models, EBMs

**Same Size Latent**:
- Diffusion, flow models

**Compressed Representation**
- VAEs, GANs

#### **Architecture**: what kind of neural network we use?

**Same-size input-output pairs**
- Diffusions, flows, ARMs
- For flows, restricting to **invertible** neural networks
- For ARMs, using **causal** (masked) neural networks

**No restriction**
- EBMs, VAEs, GANs

## Evaluating Generative Models

For evaluating, we have to consider:
- **sample quality**
- **sample diversity**
- **generalization**: generalize beyond the training data

Just using likelihood directly:
- applicable only if model supports exact likelihood computation
- likelihood is not related to sample quality

With using pretrained classifier $p_{disc}(y|x)$, we can evaluate quality, diversity
### Inception Score

For $N$ generated images $x_1,\dots, x_N$, let $p(y|x_i)$ be the classifier's probability for class $y$ on image $x_i$. Average those probabilities across images to get the marginal class distribution:

$$
\bar{p}(y)=\frac{1}{N}\sum_{i=1}^{N}{p(y|x_i)}
$$

Inception score is the mean KL divergence from each image's prediction to that marginal:

$$
\widehat{\mathrm{IS}}=\exp\left(\frac{1}{N}\sum_{i=1}^{N}\sum_{y=1}^{K}p(y|x_i)\log{\frac{p(y|x_i)}{\bar{p}(y)}}\right)
$$

With $\log{\mathrm{IS}}$,

$$
\log{\widehat{\mathrm{IS}}}=H(\bar{p})-\frac{1}{N}\sum_{i=1}^{N}H(p(\cdot|x_i))
$$

Here, $H(\bar{p})$ means **diversity across images**, $\frac{1}{N}\sum_{i=1}^{N}H(p(\cdot | x_i))$ means **average uncertainty per image** (means quality)
- So, first term must be large and second term must be small

IS score is better when it is higher

#### Limitation

IS does not measure overfitting or sample diversity outside of predefined classes
- One perfect example per class -> perfect IS

### FID score

Frechet Inception Score measures how closely a set of generated images matches a reference set of real images in the feature space.

**Lower is Better**

Pass each image through pretrained model and take the feature vector $z_i$ from its final pooling layer. For each set of $n$ images, compute the sample mean and covariance:

$$
\mu =\frac{1}{n}\sum_{i=1}^{n}z_i
$$

$$
\Sigma=\frac{1}{n-1}\sum_{i=1}^{n}(z_i-\mu)(z_i-\mu)^T
$$

Let $r$ denote real images and $g$ denote generated images. FID approximates each feature distribution by a Gaussian and computes the **squared 2-Wasserstein distance** between the two Gaussians:

$$
\boxed{
\operatorname{FID} =
\|\mu_r-\mu_g\|_2^2 +
\operatorname{Tr}\!\left(
\Sigma_r+\Sigma_g
-2\left(\Sigma_r^{1/2}\Sigma_g\Sigma_r^{1/2}\right)^{1/2}
\right)
}
$$

It compares distributions in a **semantically meaningful** way

#### Limitations

FID has a high bias based on the number of samples used to compute the score

Difficult to use it to analyze error, there are several reasons FID score is bad:
- The model cannot generate high quality data
- The model only makes near the observed data rather than real distribution
- The model only captures a subset of the data

### Precision and Recall

**Precision**: how many generated samples are likely to be real data distribution?
- it means **quality**

**Recall**: how much of real data distribution is covered by the generative model?
- it means **diversity**

## Autoregressive Models

We can write joint distribution over $T$ variables:

$$
p(x)=p(x_{1:T})=p(x_1)p(x_2|x_1)p(x_3|x_2,x_1)\dots=\prod_{t=1}^{T}p(x_t|x_{1:t-1})
$$

There are few ways to model conditional distribution $p(x_t|x_{1:t-1})$
- Make the markov assumption: $p(x_t|x_{1:t-1})=p(x_t|x_{t-1})$
- Compress $x_{1:t-1}$ into $z_{t-1}$, and $p(x_t|x_{1:t-1})=p(x_t|z_{t-1})$
	- Recurrent Neural Networks
- Learn a direct mapping from $x_{1:t-1}$ to $x_t$
	- Causal Convolution
	- Causal Atention

**Example**: Large Language Model
- Decoder-only transformer architecture, trained **next token prediction**
- easily **scalable**

#### Pros and Cons

**Pros**
- Easy to compute and optimize the exact likelihood
- Scalable

**Cons**
- Generating samples is sequential, can be slow
- quadratic computational cost respect to the number of tokens

## Variational Autoencoder

### Autoencoder

**Autoencoder** is designed to learn the efficient representations of data with self-supervised learning
1. **Encoding**: express the image into low dimensional latent space
2. **Decoding**: Reconstructing the original input from this representation

To better reconstructing, **encoding** process must contain useful features of the original image

**Applications**
- dimensionality reduction
- image restoration

#### Undercomplete Autoencoder

To obtain useful features, encoding the original image into smaller dimension

A linear autoencoder is equivalent to PCA

#### Overcomplete Autoencoder

For overcomplete autoencoder, the represenatation $z$ can copy the input without learning representations -> **identity transformation**

With **regularizing**, we can avoid from this problem, to obtain:
- **sparsity** of the representation
- **smallness of derivative** of the representation (smooth moving)
- **robustness to noise** or to missing data

**Denoising Autoencoder**
- one way to learn overcomplete autoencoder with noise
- with **noisy input**, predicting **original output**

---

**Variational Autoencoder** allows to sample latent vector, and reconstruct to the image with decoder

We assume the data $x$ is generated from prior distribution, $z$ follows
- Here, the standard normal distribution $N(0, I)$

Fix the **prior** on random latent variable $z$

$$
p(\mathrm{z})=\mathcal{N}(\mathrm{z};\mathrm{0},\mathbb{I})
$$

Parameterize the **likelihood** for generation

$$
p_\theta(\mathrm{x}|\mathrm{z})=\mathcal{N}(\mathrm{x};g_\theta(\mathrm{z}),\mathbb{I})
$$

- With training

This results in generative distribution to optimize, as follows:

$$
p_\theta(\mathrm{x})=\int_z{p_\theta(\mathrm{x}|\mathrm{z})p(\mathrm{z})d\mathrm{z}}
$$

Directly optimizing $p_\theta(x)$ is intractable, so it introduces **auxiliary distribution** (encoder) to predict $\mu$, $\Sigma$ that each image input follows

$$
q_\phi(\mathrm{z}|\mathrm{x})=\mathcal{N}(\mathrm{z};f_{\phi,\mu}(\mathrm{x}),f_{\phi,\mu}(\mathrm{x}))
$$

With **probabilistic encoder** and **probabilistic decoder**, maximizing likelihood of $\mathrm{x}$

$$
\begin{aligned}
\log{p_\theta(x)} & =\mathbb{E}_{z\sim q_\phi(z|x)}\left[\log p_\theta(x)\right] \\
&=\mathbb{E}_{z\sim q_\phi(z|x)}\left[\log\frac{p_\theta(x|z)p_\theta(z)}{p_\theta(z|x)}\right] \\
&=\mathbb{E}_{z\sim q_\phi(z|x)}\left[\log\frac{p_\theta(x|z)p_\theta(z)q_\phi(z|x)}{p_\theta(z|x)q_\phi(z|x)}\right] \\
&=\mathbb{E}_{z\sim q_\phi(z|x)}\left[\log p_\theta(x|z)\right]-\mathbb{E}_{z\sim q_\phi(z|x)}\left[\log\frac{q_\phi(z|x)}{p_\theta(z)}\right]+\mathbb{E}_{z\sim q_\phi(z|x)}\left[\log\frac{q_\phi(z|x)}{p_\theta(z|x)}\right] \\
&=\mathbb{E}_{z\sim q_\phi(z|x)}\left[\log p_\theta(x|z)\right]-D_{\mathrm{KL}}(q_\phi(z|x)\|p_\theta(z))+D_{\mathrm{KL}}(q_\phi(z|x)\|p_\theta(z|x)) \\
&\ge \mathbb{E}_{z\sim q_\phi(z|x)}\left[\log p_\theta(x|z)\right]-D_{\mathrm{KL}}(q_\phi(z|x)\|p_\theta(z))
\end{aligned}
$$

Here,
- $\mathbb{E}_{z\sim q_\phi(z|x)}\left[\log p_\theta(x|z)\right]$ means reconstruction loss
- $D_{\mathrm{KL}}(q_\phi(z|x)\|p_\theta(z))$ means KL divergence between encoder prediction and prior distribution
- The last term is called Evidence Lower BOund (ELBO)

**Reparameteriazation Trick**
- To sample the latent from $\mathcal{N}(\mu,\Sigma)$, it is stochastic, and the gradient can't flow into $\mu$ and $\Sigma$ that encoder predicted
- Make the latent with sampling independent normal distribution $\epsilon\sim\mathcal{N}(\mathrm{0},\mathbb{I})$ -> multiplying $\mu$ and $\Sigma$
- Make the encoder output's effect more explicit

$\beta$**-VAE**

$$
\mathcal{L}_\beta=\mathbb{E}_{z\sim q_\phi(z|x)}[\log p_\theta(x|z)]-\beta D_{\mathrm{KL}}(q_\phi(z|x)\|p_\theta(z))
$$

- Give parameter $\beta$ to give coefficient on regularization loss, to make representations more **disentangled**
- $\beta = 0$: standard autoencoder
- $\beta < 1$: focus on reconstruction more -> less blurry reconstruction
- $\beta = 1$: standard VAE
- $\beta > 1$: learn more compressed latent representation, the components of $z$ become mutually independent

**Hierarchical VAEs**
- VAEs with **hierarchical** structure
- low-res latents capture global structure, while high-res latents fill up details
- Image look more realistic

**VQ-VAE**
- VAEs with **discrete** latent vairables
- Use a codebook of embedding vectors $\{e_k:k=1,\dots,K,e_k\in \mathbb{R}^{D}\}$
- Set the latent vector to the index of the **nearest** codebook entry
- beneficial for compact representation
