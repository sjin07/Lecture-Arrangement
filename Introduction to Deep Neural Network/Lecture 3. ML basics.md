# Machine Learning Basics With Image Classification

This task is **supervised learning**

## Supervised Learning

Learn a function $f_\theta$ that predicts a target $\mathrm{y}$ given an input $\mathrm{x}$
- With $\mathrm{x}\in \mathcal{X}$ where $\mathcal{X}$ is the input space
- With $\mathrm{y}\in \mathcal{Y}$ where $\mathcal{Y}$ is the target space
- $p^{\ast}(\mathrm{x},\mathrm{y})$ is **True** distribution on $\mathcal{X}\times \mathcal{Y}$
- $\mathcal{l}(\mathrm{y}, \hat{\mathrm{y}})$ is the loss function

With objective:

$$
\mathcal{L}(\theta;p^{\ast})=\mathbb{E}_{p^{\ast}(\mathrm{x},\mathrm{y})}[\mathcal{l}(\mathrm{y},f_{\theta}(\mathrm{x}))]
$$

With optimization

$$
\theta^{\ast}=\arg\underset{\theta}{\min}\mathcal{L}(\theta;p^{\ast})
$$

Since we don't know the true distribution, we use Empirical Loss

$$
\mathcal{L}(\theta;\mathcal{D}_{\text{train}})=\frac{1}{N}\sum_{i=1}^{N}\mathcal{l}(\mathrm{y}^{(i)},f_\theta(\mathrm{x}^{(i)}))
$$

$$
\theta^{\ast}=\arg\underset{\theta}{\min}\mathcal{L}(\theta;\mathcal{D}_{\text{train}})
$$

## Task

For **image classification**, we generates the output **label**
- *for example, cat: 10.0%, bird: 0.9%, dog: 85%, ...*

We call this **categorical distribution**

### Softmax Function

We can map logits (score of each label) into probability-like function with:

$$
p(y=c|\mathrm{x};\theta)=\text{softmax}_c(f(\mathrm{x};\theta))=\frac{\exp(f_c(\mathrm{x};\theta))}{\sum_{c'\in\mathcal{Y}}\exp(f_{c'}(\mathrm{x};\theta))}
$$

### Input Preprocessing

#### Flatten

For linear regression, we must flatten the image into one layer:

For CIFAR10 images: $\mathrm{x}\in\mathbb{R}^{3\times 32\times 32}$
We flatten it into $\mathrm{x}\in\mathbb{R}^{3072}$

#### Standardize

To prevent bigger number gets larger weights on logits, we standardize those:
Convert pixel values from \[0, 255\] to \[0, 1\] by dividing 255 for each entries

## Model

We use linear model:

$$
\begin{aligned}
f_\theta(\mathbf{x}) &= \mathbf{W}\mathbf{x}+\mathbf{b}\in\mathbb{R}^{C},\qquad \theta=\{\mathbf{W},\mathbf{b}\}, \\
\mathbf{W}&\in\mathbb{R}^{C\times D},\quad \mathbf{x}\in\mathbb{R}^{D},\quad \mathbf{b}\in\mathbb{R}^{C}.
\end{aligned}
$$

Each of the $C$ logits is the dot product of one row of $\mathbf{W}$ with the input $\mathbf{x}$, plus the corresponding bias.

For prediction,

$$
\hat y=\underset{c}{\operatorname{arg\,max}}\ f_c(\mathbf{x};\theta)
$$

A row of weight matrix can be considered as a visual template
- Kind of similarity between template and input

We can map the visual templates into image again, after training

![Ten schematic class templates for a linear image classifier](figures/03-class-templates.svg)

Each class uses one row of $\mathbf W\in\mathbb R^{10\times3072}$. The sketches illustrate the reshape and do not show fitted weights.

- For this linear model, a single template cannot capture multiple modes of data
	- *e.g. horse template must have two heads to express all horse images*

In geometric, each template can be thought as hyperplanes in high-dimensional space

![Three linear score boundaries with perpendicular directions of increasing score](figures/03-linear-score-boundaries.svg)

For class $c$, the zero-score hyperplane is $\mathbf w_c^\top\mathbf x+b_c=0$. Moving along $\mathbf w_c$ increases its score. The axes can represent pixel values such as $(15,8,0)$ and $(11,11,0)$.

![Three intersecting class score planes over two input features](figures/03-affine-score-planes.svg)

The predicted class is the one with the highest score at the input point.

So for linear classifier, there is hard tasks that requires non-linear decision boundary

![Three examples in which a single linear decision boundary cannot separate the two classes](figures/03-nonlinear-classes.svg)

The blue regions represent $x_1x_2>0$, $1\leq\lVert\mathbf{x}\rVert_2\leq2$, and three disjoint modes, respectively. The remaining points belong to class 2.

## Loss

A loss function measures how well the current model is performing

$$
\begin{aligned}
\mathcal{D}_{\mathrm{train}}&=\{(\mathbf{x}^{(i)},y^{(i)})\mid i=1,\ldots,N\}, \\
\underbrace{\mathcal{L}(\theta;\mathcal{D}_{\mathrm{train}})}_{\text{average loss}}&=\frac{1}{N}\sum_{i=1}^N\underbrace{\ell\!\left(y^{(i)}, f_\theta(\mathbf{x}^{(i)})\right)}_{\text{loss for example }i}.
\end{aligned}
$$

We check the model performance as the size of loss;
- low loss is good, high loss is worse

The negative loss may be referred to as a **reward**, **utility**, **profit**, **fitness**

### Cross Entropy Loss

The softmax function converts logits produced by linear classifier into categorical distribution, cross entropy compare the similarity between two distribution: True and Predicted

For a one-hot target,

$$
\begin{aligned}
\ell(p_{\mathrm{data}},p_\theta)&=-\sum_c p_{\mathrm{data}}(y=c\mid\mathbf{x}^{(i)})\log p_\theta(y=c\mid\mathbf{x}^{(i)}) \\
&=-\log p_\theta(y=y^{(i)}\mid\mathbf{x}^{(i)}).
\end{aligned}
$$

Here, minimizing cross-entropy loss is equivalent to minimizing KL divergence, since $H(p) = 0$

$$
D_{\mathrm{KL}}(p\parallel q)=H_{\mathrm{CE}}(p,q)-H(p)
$$

**What is the min / max possible cross-entropy loss?**
- Min is 0 ($p=p_\theta$)
- Max is infinity (When $p(y=c|x^{(i)}=1)$ but $p_\theta(y=c|x^{(i)})=0$)

**If all scores are small random values, what is the loss?**
- $-log(1/C) = log(C)$
- So at the beginning of training, a model produces every logits into same value, so the loss is roughly $log(C)$

## Optimization

To find the $\theta^{\ast}$,

$$
\theta^\ast=\underset{\theta}{\operatorname{arg\,min}}\ \mathcal L(\theta;\mathcal D_{\mathrm{train}})
$$

**Solver** is an algorithm that can find an **optimum** of the loss function

To find the optimal parameters,
- Closed-Form (analytic) solution of $\theta^{\ast}$ is not generally available
- Finding global optima is computationally intractable

So we use **Gradient Descent** algorithm

Consider an **iterative optimization**,

$$
\theta_{t+1}=\theta_t+\eta_t\mathbf d_t
$$

We want to find the loss of parameter keeps decreasing

$$
\begin{aligned}
\theta_0\to\theta_1\to\theta_2&\to\cdots\to\theta_T \\
\mathcal L(\theta_0)>\mathcal L(\theta_1)>\mathcal L(\theta_2)&>\cdots>\mathcal L(\theta_T)
\end{aligned}
$$

The first-order taylor approximation is follows:

$$
\mathcal L(\theta_{t+1})\approx \mathcal L(\theta_t)+\eta_t\mathbf d_t^\top\left.\nabla_\theta\mathcal L(\theta)\right|_{\theta=\theta_t}
$$

For flowing into negative gradient with

$$
\mathbf d_t=-\mathbf g(\theta_t)
$$

We can get a simple gradient descent algorithm

$$
\theta_{t+1}=\theta_t-\eta_t\nabla_\theta\mathcal L(\theta_t)
$$

## Step Size

The step size $\eta$ is important too:
- If it is too low, it slowly converges
- If it is too large, the loss can diverges

![Gradient descent on a quadratic with a small, moderate and excessively large learning rate](figures/03-learning-rates.svg)

There are various ways to schedule $\eta_t$
- Step decay, cosine annealing,
- Linear warmup, restart, ...

### Stochastic GD (SGD)

For general approach,

$$
\begin{aligned}
\mathcal L(\theta)&=\frac{1}{N}\sum_{i=1}^N\ell\big(f_\theta(\mathbf x^{(i)}),y^{(i)}\big), \\
\nabla_\theta\mathcal L(\theta)&=\frac{1}{N}\sum_{i=1}^N\nabla_\theta\ell\big(f_\theta(\mathbf x^{(i)}),y^{(i)}\big)
\end{aligned}
$$

- We fit the model like averaging the loss and gradient from each and all instances

For stochastic gradient descent, we choose some batches and calculate loss and update parameter with that

$$
\begin{aligned}
\mathcal L_{\mathcal B}(\theta)&=\frac{1}{|\mathcal B|}\sum_{(\mathbf x,y)\in\mathcal B}\ell\big(f_\theta(\mathbf x),y\big), \\
\nabla_\theta\mathcal L_{\mathcal B}(\theta)&=\frac{1}{|\mathcal B|}\sum_{(\mathbf x,y)\in\mathcal B}\nabla_\theta\ell\big(f_\theta(\mathbf x),y\big)
\end{aligned}
$$

Here, $\mathcal{B}$ is a set of randomly chosen examples (*e.g. mini-batch*) to use at iteration $t$

In general, $|\mathcal{B}|\ll N$, so SGD is much faster than GD for each iteration

The GD is an expectation of SGD: $\nabla\mathcal{L}(\theta)=\mathbb{E}_{\mathcal{B}}[\nabla\mathcal{L}_{\mathcal{B}}(\theta)]$

SGD often results a better solution than GD
- the noise of SGD sometimes allow us to escape local optima

## Learning

**Training** (parameter optimization): estimating the best $\theta^{\ast}$ that explains data

$$
\begin{aligned}
\theta^\ast&=\underset{\theta}{\operatorname{arg\,min}}\ \mathcal L_{\mathrm{emp}}(\theta) \\
&=\underset{\theta}{\operatorname{arg\,min}}\ \frac{1}{N}\sum_{i=1}^N\ell\big(y^{(i)},f_\theta(\mathbf x^{(i)})\big)
\end{aligned}
$$

We find theta with Gradient Descent algorithm

**Model Selection** (hyperparameter optimization): choosing the best model

**Testing Phase**: predicting labels of new test data points -> evaluate the model

$$
\mathcal L_{\mathrm{test}}(\theta^\ast)=\frac{1}{|\mathcal D_{\mathrm{test}}|}\sum_{(\mathbf x,y)\in\mathcal D_{\mathrm{test}}}\ell\big(y,f_{\theta^\ast}(\mathbf x)\big)
$$

- We assume that training dataset and test dataset are independently sampled from true distribution

Our ultimate goal is to predict **unseen** data (or maximizing performance at the test phase)

We simulate unseen data by dividing whole dataset into training & validation datasets

**Overfitting**: model performs well on training, but worse at the test phase

**Underfitting**: model performs poorly on the training dataset

For overfitting, the generalization error gets bigger

**Occam's razor**: if some models result almost identical, choose <span class='blue'>"simplest"</span> one

**No Free Lunch Theorem**: no ML algorithm is universally any better than any other
- For example, a ML model can exceptionally well on specific task but may not on the other tasks
- We must design our ML algorithms to perform on a specific task

## Regularization

**Regularization** introduces auxiliary constants during training

$$
\min_\theta\left[\mathcal L_{\mathrm{emp}}(\theta)+\lambda\Omega(\theta)\right]
$$

- For some regularizer $\Omega$, regularization parameter $\lambda$
- It is the way to prevent overfitting

For example, ridge regression pays L2 panelty for parameters

$$
\min_\theta\left[\frac{1}{N}\lVert\mathbf y-\mathbf X\theta\rVert_2^2+\lambda\lVert\theta\rVert_2^2\right]
$$

The training error increases but the model is less complicated, which can be better for <span class='red'>generalization error</span>

## Model Selection

For model $\mathcal{M}_1, \mathcal{M}_2, \mathcal{M}_3, \dots, \mathcal{M}_P$, we can choose the model for our problem with validation dataset

$$
\operatorname{Perf}(f)=\frac{1}{|\mathcal D_{\mathrm{val}}|}\sum_{(\mathbf x,y)\in\mathcal D_{\mathrm{val}}}\ell\big(y,f(\mathbf x)\big)
$$

- In general, training dataset doesn't overlap with validation dataset

### Early Stopping with Validation Set

The validation set is randomly chosen from the training set, and it is not used for model training.

We choose if validation error increases, stop the model training early

### Cross-Validation

For evaluate the model performance, we can proceed **cross-validation** (K-fold)

**Cross-validation** (k-fold)
- The data $D$ is randomly partitioned into $k$ mutually exclusive subsets
1. (k - 1) groups are used for training a model, and the remained group is used for evaluating the model
2. Repeat for every $k$th subset
3. Average the performance from the k runs

Cross-Validation can be used to estimate the hyperparameter

---

We should not use the validation error as a model performance
- Because hyperparameters are fitted to validation datasets

So we have to:
- Find the best model via training & validation
- Evaluate the model with using the test set once at the last
