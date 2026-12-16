RNN read a sequence one step at a time
- can't be computed in parallel
- distant words interact only through $O(N)$ steps

# Attention Mechanism

Attention looks up a memory of **(key, value)** pair with **query**

It usually uses **scaled dot-product attention**: which compute the similarity of query and key with scaled dot-product

$$
s_{ij}=\frac{q_i\cdot k_j}{\sqrt{d_k}}.
$$

Attention weights are softmax of attention scores

$$
a_{ij}=\frac{\exp(s_{ij})}{\sum_{\ell=1}^{n}\exp(s_{i\ell})}.
$$

Calculate the output with weighted-sum of values

$$
z_i=\sum_{j=1}^{n}a_{ij}v_j.
$$

#### Why do we scale?

Suppose the entries of **q** and **k** are independent, with zero mean, unit variance

$$
\operatorname{Var}(q^\top k) =\operatorname{Var}\!\left(\sum_{r=1}^{d_k}q_r k_r\right) =d_k.
$$

Here, large $d_k$ becomes large variance -> more likely to softmax be one-hot

Dividing by $\sqrt{d_k}$ brings the variance back to 1

$$
\operatorname{Var}\!\left(\frac{q^\top k}{\sqrt{d_k}}\right) =\frac{1}{d_k}\operatorname{Var}(q^\top k) =1.
$$

## Self Attention

The queries, keys, values come from same sequence, output a new vector for the each word with the context

**Token Embeddings**
- The input of words become to latent vector, with learnable embedding table

Each token $x_i$ plays three roles: query, key, value

$$
Q=XW_Q,\qquad K=XW_K,\qquad V=XW_V
$$

Query of each token calculates the attention score with other keys, and calculated the weighted-sum of values

$$
\underbrace{s_{ij}=\frac{q_i\cdot k_j}{\sqrt{d_k}}}_{\text{score}}
\qquad
\underbrace{a_{ij}=\frac{e^{s_{ij}}}{\sum_{\ell=1}^{n}e^{s_{i\ell}}}}_{\text{weight}}
\qquad
\underbrace{z_i=\sum_{j=1}^{n}a_{ij}v_j}_{\text{output}}
$$

In matrix form:

$$
Z=\operatorname{softmax}_{\mathrm{row}}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V.
$$

In comparison,

| Layer          | Cost per Layer | Sequential Steps | Longest path between positions |
| -------------- | -------------- | ---------------- | ------------------------------ |
| Self-attention | $O(N^2d)$      | $O(1)$           | $O(1)$                         |
| Recurrent      | $O(Nd^2)$      | $O(N)$           | $O(N)$                         |
| Convolutional  | $O(kNd^2)$     | $O(1)$           | $O(N/k)$                       |

#### Permutation Equivariance

It is permutation equivariant: $\mathrm{SA}(P(X)) = P(\mathrm{SA}(X))$

RNN knows the order from its recurrence, but self-attention must be inserted

#### Positional Encoding

To solve permutation equivariance, add a **position vector** $p$ to the embedding at position $t$

The original transformer uses **sinusoidal positional encoding**
- low dimensions change fast, high dimensions change slow
- Each position gets a unique pattern

### Multi-Head Attention

Multi attention heads in parallel, each can give different meaning of the word

Head $h$ is scaled dot-product attention with its own projections

$$
Q_r=XW_r^Q,\qquad K_r=XW_r^K,\qquad V_r=XW_r^V,
\qquad
H_r=\operatorname{Attention}(Q_r,K_r,V_r).
$$

Concatenate the heads, and mix them with one more matrix

$$
\operatorname{MultiHead}(X) =
\operatorname{Concat}(H_1,\ldots,H_h)\,W^O.
$$

The output has the same shape as the input, as the single-head attention: $N\times d$

## Transformer

An encoder-decoder framework with **attention only**

**Encoder**: read the source sentence
**Decoder**: generates the target sequence

### Encoder Block

Each has several blocks, such as 6 identical attention blocks

Every sub-layer has residual + LayerNorm

$$
R(X,Z)=\operatorname{LayerNorm}(X+Z),\qquad
\operatorname{FFN}(X)=\operatorname{ReLU}(XW_1+b_1)W_2+b_2.
$$

Here, the input and output has same size: $N\times d$ -> we can stack the blocks

**Feed-Forward Network**
- 2-Layered MLP applied to each **token separately** -> processes each token

### Decoder Block

Generates the output one token at a time

Three sub-layers, each followed with Add & LayerNorm

For training, it uses **masked self-attention**
- Whole target sequence is fed at once
- set the future attention score to $-\infty$

**Cross-Attention**: use decoder input as query, referencing key and value from encoder final output

**Three Kinds of Attention**

| Types                  | Queries From | Keys, Values From | Each Position Sees           |
| ---------------------- | ------------ | ----------------- | ---------------------------- |
| Encoder self-attention | source       | source            | all source tokens            |
| Masked slef-attention  | target       | target            | earlier target tokens, itelf |
| Cross-attention        | target       | encoder output    | all source tokens            |

It autoregressively inputs the sequence has been generated into decoder

**Three Types of Transformer Models**
- **Encoder-Only**: understand an input (*e.g. classification*)
- **Decoder-Only**: generate text (*e.g. next token prediction*)
- **Encoder-Decoder**: map a sequence to another (*e.g. translation*)

## Vision Transformer

Vision transformer only uses transformer, rather than CNN layers

The transformer **encoder** on a sequence of image patches

A shared linear projection maps each patch into $D$-dimensional token.

Prepend a learned class token $e_{\text{cls}}$, and add a learned position vector to each row:

$$
Z_0 =
\begin{bmatrix}
e_{\text{cls}}\\
X_{\text{patch}}W_E
\end{bmatrix} + E_{\text{pos}}
\quad\in\mathbb{R}^{(N+1)\times D}.
$$

It uses **pre-norm**, uses GeLU

$$
\begin{aligned}
R_\ell &= Z_{\ell-1} + \operatorname{MSA}\!\left(\operatorname{LN}(Z_{\ell-1})\right),\\
Z_\ell &= R_\ell + \operatorname{MLP}\!\left(\operatorname{LN}(R_\ell)\right).
\end{aligned}
$$

$$
\operatorname{MLP}(u)=
\operatorname{GELU}(uW_1+b_1)W_2+b_2.
$$

With using classification head, it uses a linear head with softmax function

#### Comparison with Legacy Model

**Compared with CNNs**
- For training imageNet,
- Training dataset is small -> CNN was better
- Training dataset is big -> ViT was better

**CNN uses Inductive bias**

| Types                    | CNN      | ViT                                  |
| ------------------------ | -------- | ------------------------------------ |
| Locality                 | built in | learned                              |
| Trnaslation Equivariance | built in | only in the patch embedding and MLPs |
| 2D structure             | built in | learned from position embeddings     |
| Data Needed              | less     | more                                 |

ViT let fewer assumptions -> more flexible, but requiring more data
With strong augmentation and regularization, ViT trains on ImageNet-1K alone

ViT learns
- patch embedding filters look like the first conv filters of CNN
- positional embeddings get similar nearby patches
- some heads look far already at the first layers, which CNN can't
