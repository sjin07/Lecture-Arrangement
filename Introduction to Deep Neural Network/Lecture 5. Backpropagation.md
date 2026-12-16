# Gradient Computation

For minimizing the **empirical risk**

$$
\mathcal L(\theta)=\frac{1}{n}\sum_{i=1}^n\ell\big(y^{(i)},f(\mathbf x^{(i)};\theta)\big)
$$

We have to compute $\nabla_{\theta}\mathcal{L}(\theta)$, for partial derivative for each parameters

$$
\nabla_{\mathbf W_\ell}\mathcal L(\theta),\qquad\nabla_{\mathbf b_\ell}\mathcal L(\theta),\qquad \ell=1,2,\dots,L
$$

For infeasible methods,

**Numerical Method**: find the derivative with small coefficient $\epsilon$

$$
\frac{\partial\mathcal L(\theta)}{\partial\theta_1}=\lim_{\epsilon\to0}\frac{\mathcal L(\theta+\epsilon\mathbf e_1)-\mathcal L(\theta)}{\epsilon}
$$

- **Pros**
	- It is easy to implement
- **Cons**
	- It is only approximate (we can't send $\epsilon\to 0$ due to finite precision)
	- It is very slow (at least $d+1$ forward processing for $\theta\in \mathbb{R}^{d}$)

**Analytic Method**
- **Pros**
	- Exact and Fast
- **Cons**
	- It needs careful implementation for complicated functions
		- Requires lots of matrix calculus
		- Not feasible for complex models
		- May not have a closed form solution for some models

So, we calculate those with **backpropagation**
- derivative of elementary operations are easy to find, we can use **chain rule** to combine those

For backpropagation, some elementary operations need the original value to calculate gradient
- We proceed forward pass to compute all intermediate outputs, store them on memory
- And we proceed backward pass to compute all intermediate gradients

## Computation Graph

For doing backpropagation, **directed acyclic graph** (DAG) is called a **computation graph**
- We can construct the graph just in time by tracing the execution of the function on an input argument
- If we know the computation graph before evaluation, some parts can be optimized for efficient computation

The computation graphs for neural networks require a lot of memory
- **Rule of thumb**: additional memory is about twice of the model size
- **Gradient checkpointing** also requires memory

Gradients of some activations are cheaper to compute / store
- *e.g. ReLU has 0 or 1 gradient -> each to store and compute*

### Backpropagation to High Order Derivative

We can backprop for any computation graph of a scalar output!
- So we can compute the high-order derivatives

Consider an objective $L(\theta)$... a computation graph with $\theta\to \dots\to L\in R$
We can compute the gradient $\nabla_{\theta}L(\theta)$... $\theta\to\dots\to L\to\dots\to\nabla_{\theta}L\in R^{d}$

If we're interested in the norm of gradient

$$
\theta\to\dots\to L\to\cdots \to\nabla_\theta L\to\left\|\nabla_\theta L\right\|_{2}^{2}\in R
$$

- We can backprop to compute $\nabla_{\theta}\left\|\nabla_\theta L\right\|_{2}^{2}$

If we're interested in Hessian $H$:

$$
\theta\to\cdots\to L\to\cdots\to\nabla_\theta L\to\nabla_\theta L\cdot v\in R
$$

Where $v\in R^{d}$,
- We can compute Hessian-vector multiplication $Hv = \nabla_\theta(\nabla_\theta L\cdot v)$

![Differentiating the gradient–vector dot product gives a Hessian–vector product](figures/05-hessian-vector-product.svg)

For a vector $\mathbf v\in\mathbb R^{D_0}$ independent of $\mathbf x_0$,

$$
\begin{aligned}
H&=\nabla_{\mathbf x_0}^2 L\in\mathbb R^{D_0\times D_0}, \\
H\mathbf v&=\nabla_{\mathbf x_0}\!\left[(\nabla_{\mathbf x_0}L)^\top\mathbf v\right].
\end{aligned}
$$
