# Complex Classifier

For linear model, we can only draw a linear decision boundary.

For the complex classifier, we can choose some methods:

## Feature Transformation

We use featured input $\phi(x)$ instead of $x$

For example, we can transform xy-coordinate feature into polar coordinate

$$
r=\sqrt{x^2+y^2},\qquad\theta=\operatorname{atan2}(y,x)
$$

![Concentric classes become linearly separable when radius is a feature](figures/04-polar-features.svg)

For example, we can do polynomial transformation of degree $k$

For $\mathbf x=(x_1,x_2)$ and degree $k=2$, the polynomial features are

$$
\phi(\mathbf x)=[1,x_1,x_2,x_1^2,x_1x_2,x_2^2].
$$

![A quadratic fit captures the trend while a degree-14 polynomial follows local variation](figures/04-polynomial-features.svg)

With $n$ inputs and degree at most $k$, there are $\binom{n+k}{k}$ terms, including the constant. For fixed $k$ the count grows as $O(n^k)$.

For example, we can give a model handcrafted feature extraction
- *e.g. In early computer vision, HOG (histogram of oriented gradients) or LBP (local binary pattens) are given*

For a parameterized feature extractor,

$$
f(\mathbf x;\theta)=\mathbf W\phi(\mathbf x;\theta_2)+\mathbf b,\qquad \theta=(\theta_1,\theta_2),\quad\theta_1=(\mathbf W,\mathbf b)
$$

- Here, we have to optimize $\theta_1$(Model parameters) and $\theta_2$ (feature extractor parameters) simultaneously

We can compose simple transformations to generate complex transformation

Neural networks are inspired by our brain
- Get a linear sum of previous inputs,
- Apply a nonlinear activation function

# Multilayer Perceptrons

A multilayer perceptron (MLP) is a cascade of multiple parallel perceptrons,
The $i^{\text{th}}$ layer performs:
1. A linear operation $a_i = W_iz_{i-1}+b_i$
2. A nonlinear activation function $z_i=\sigma_i(a_i)$

Here,
- $z_0 = x$ is the input signals
- $z_i$ is the output of the $i^{th}$ layer and $a_i$ is pre-activations
- $f(x;\theta)=a_L$ is the final output signals
- $\sigma_i$ is often the same across all the layers
- Depth is the number of layers
- Width is the number of neurons in each layer

![Fully connected network with three inputs, two hidden layers of width four and one output](figures/04-multilayer-perceptron.svg)

- Here, this MLP is **3-layer** and each hidden layer has **width 4**

In here, if activation functions are linear, the MLP becomes just a linear model:

For scalar linear activations $\sigma_i(z)=c_i z$ and zero biases, let $C=\prod_{i=1}^{L-1}c_i$.

$$
\begin{aligned}
f(\mathbf x;\theta)&=\mathbf W_L\sigma_{L-1}\big(\mathbf W_{L-1}\sigma_{L-2}(\cdots\sigma_1(\mathbf W_1\mathbf x)\cdots)\big) \\
&=C(\mathbf W_L\mathbf W_{L-1}\cdots\mathbf W_1)\mathbf x=\mathbf W^\prime\mathbf x.
\end{aligned}
$$

## Activation Functions

There are various types of nonlinear activation functions

**Sigmoid**

$$
\sigma(a)=\frac{1}{1+e^{-a}}
$$

- Bounded into 0 to 1

**Tanh**

$$
tanh(a)=\frac{e^{a}-e^{-a}}{e^{a}+e^{-a}}
$$

- Bounded into -1 to 1

**ReLU**

$$
ReLU(a)=\max\{0, a\}
$$

- Useful for gradient vanishing
- Modern architecture uses GeLU, SiLU, SwiGLU

For **Sigmoid** and **Tanh**,
- Bounded and differentiable in all range
- Commonly used for nomalizing outputs
- Limitation: **Vanishing Gradient Problem**
	- Both activation function sigmoid and tanh has less than 1 maximum gradient -> if layers are stacked, gradient is vanished

For **ReLU** (Rectivied Linear Unit),
- Computationally efficient
- Mitigates the vanishing gradient problem
- Empirically tends to converge faster than using tanh
- Limitation: 
	- **Dying ReLU Problem**
		- Once ReLU is not activated, its gradient becomes zero and the corresponding weights aren't updated, and it never updated again in the same input
	- Non-differentiable at zero

For **GELU** (gaussian error linear unit)
- Smooth and differentiable in all range
- Nonlinearity at all range
- Empirically, GELU is more effective in recent Transformer
- Limitation: Higher computation costs than ReLU, non-sparse activation patterns

### Non-Linear Activation Function: Space Warping

For linear transformation, the nonlinearlity of original space is remained in transformed space

$$
\mathbf h=\mathbf W\mathbf x
$$

![A linear map leaves these classes nonseparable](figures/04-linear-features.svg)

For non-linear activation function, it warp the feature space, to enable linear separation

$$
\mathbf h=\operatorname{ReLU}(\mathbf W\mathbf x)
$$

![Applying ReLU makes these points linearly separable](figures/04-relu-features.svg)

## Expressive Power of MLPs

If we add more neurons, it can learn more complex functions

### Universal Approximation Theorem

#### XOR problem

For XOR problem,
Let we fit the non-linear dataset:

| x1  | x2  | y   |
| --- | --- | --- |
| 0   | 0   | 0   |
| 0   | 1   | 1   |
| 1   | 0   | 1   |
| 1   | 1   | 0   |

We can design 2-layer MLP with hard threshold activation functions:

$$
\delta(a)=\mathbb{I}[a\ge 0]=\left\{ \begin{array}{lr} 0 & \text{if}\;\; a\lt 0 \\ 1 & \text{if}\;\; a\ge0 \end{array} \right.
$$

With two hidden neuron $h_1$ and $h_2$, we can choose:
- $h_1 = \delta(x_1 + x_2 - 0.5)$
- $h_2 = \delta(x_1+x_2-1.5)$
- $y = \delta(h_1-h_2-0.5)$

Each case it becomes:

| x1  | x2  | h1  | h2  | y   |
| --- | --- | --- | --- | --- |
| 0   | 0   | 0   | 0   | 0   |
| 0   | 1   | 1   | 0   | 1   |
| 1   | 0   | 1   | 0   | 1   |
| 1   | 1   | 1   | 1   | 0   |

#### Arbitrary Bit Operation

Back to the XOR problem,
- $h_1 = \delta(x_1 + x_2 - 0.5) = x_1\vee x_2$
- $h_2 = \delta(x_1+x_2-1.5) = x_1\wedge x_2$
- $y = \delta(h_1-h_2-0.5)=h_1\wedge(\neg h_2)=X_1\;\text{XOR}\;x_2$

For every **disjunction** of variables $h = x_1\vee x_2\vee \cdots \vee x_n$,

$$
h = \delta(x_1+x_2+\cdots+x_n-0.5)
$$

For every **conjunction** of variables $h=x_1\vee x_2\vee \cdots \vee x_n$,

$$
h = \delta(x_1 + x_2 + \cdots + x_n - (n - 0.5))
$$

For every **negation** of variables $h = \neg x$,

$$
h = 1 - x
$$

So, every truth table, we can make one arbitrary conjunction of variables such as:

$$
h_i = \neg x_1\wedge x_2 \wedge \neg x_3 \wedge \cdots \wedge \neg x_n
$$

We can wrap it into a linear projection:

$$
y = \sum_{i = 1}^{2^{n}}h_i\cdot y_i
$$

So, a n-bit operation can be exactly expressed with $2^{n}$ hidden units

#### Arbitrary Function: Universal Approximation Theorem

We can construct a histogram that approximates g with an error $\epsilon$

Let $b$ is the bin size, then $i$th bar located $c_i$ can be expressed as:

$$
g(c_i)\cdot(\delta(x - (c_i-b/2)) - \delta(x-(c_i+b/2)))
$$

So if there is $k$ bin to approximate less than error $\epsilon$ of function $g$, we need $2k$ hidden units

**For sigmoid**: if we scale up weights on input, we can approximate the hard threshold

$$
y=\sigma(x)\qquad\text{and}\qquad y=\sigma(5x)
$$

![Multiplying the input by five steepens the sigmoid around zero](figures/04-sigmoid-scaling.svg)

**For ReLU**: if we use<span class='blue'> four</span> **ReLU** units, we can construct a bump function
- Can approximate the target function

#### Limits of Universality

Universality is not necessarily good
- May need a very large network to represent a given function -> hard to optimize
- Overfitting to observed data distribution, can not generally good at true distribution

---

**Why do we use DNN?**
- Theoretically, it can represent any continuous function
	- By Universal Approximation Theorem
- Easy to compute, mostly linear operations
	- Admits parallel computation
- Very flexible in size, and very modular
	- Can design new operations and combine them
