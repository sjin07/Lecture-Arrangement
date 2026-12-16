# Recurrent Neural Network

For sequential data processing, order of elements matters

MLP takes a fixed-size input vector
- the input length can vary
- different parameter across positions (*e.g. not in slot 4 different from in slot 3*)

CNN shares weights, but each output sees only a **fixed window**
- the output must see the entire sequence

## Vanila RNN

At each timestep $t$:
- **input**: the current input $x_t$ and the hidden state $h_{t-1}$ from the past
- **output**: the current output $\hat{y}_t$ and the new hidden state $h_t$

Allows to **temporal processing** with **sequences**

The weight is shared across positions, each calculated:

$$
h_t = f(Ux_t+Wh_{t-1})
$$

$$
y_t= g(Vh_t)
$$

Here, $f$ and $g$ is non-linear activation function (*e.g. tanh*) and $U$, $W$, $V$ are shared parameters across position

In character level generation, it can be autoregressive

![A recurrent cell passes on its state and feeds each generated token into the next step.](figures/10-autoregressive-generation.svg)

### Backpropagation Through Time (BPTT)

To train an RNN, unroll it over time: a feed-forward network with T layers

$$
y_t= g(Vh_t)
$$

$$
E(y,\hat{y})=\sum_t{E_t(y,\hat{y})}=-\sum_t{y_t\log{\hat{y}_t}}
$$

(With cross-entropy loss)

For each $t$-step loss, the gradient can be computed like this:

$$
\frac{\partial{L}}{\partial{W_h}}=\displaystyle\sum_{t=1}^T \delta_t h_{t-1}^{\top}
$$

$$
\frac{\partial{L}}{\partial{W_x}}=\displaystyle\sum_{t=1}^T \delta_t x_t^{\top}
$$

$$
\frac{\partial{L}}{\partial{W_y}}=\displaystyle\sum_{t=1}^T e_t h_t^{\top}
$$

For computing $W_x$, Let $D_k=\operatorname{diag}(1-h_k^{\odot 2})$

$$
J_k=\frac{\partial h_k}{\partial h_{k-1}}=D_kW_h.
$$

$$
\nabla_{h_t}\ell_s =
\underbrace{J_{t+1}^\top J_{t+2}^\top\cdots J_s^\top}_{s-t\text{ backward steps}}
\,W_y^\top e_s.
$$

Here, for the value of $\|J_k\|_2$, the gradient of $W_h$ explodes or vanishes

**Truncated BPTT**
- For full BPTT is expensive
- Split the sequence into chunks of $K$ steps
- **Forward**: just do same steps
- **Backward**: gradient flow for only each unit

### Information Flow Regularization

To enforce the size of gradient vector $\partial{E}/\partial{h_t}$ same across time, we apply regularization

$$
J_t=\frac{\partial h_t}{\partial h_{t-1}} =\operatorname{diag}(1-h_t^{\odot 2})W_h.
$$

$$
r_t=\frac{\|J_t^\top g_t\|_2}{\|g_t\|_2}.
$$

$$
\boxed{
\Omega=\sum_{t:\,\|g_t\|_2>0}(r_t-1)^2,
\qquad
L_{\mathrm{train}}=L_{\mathrm{task}}+\lambda\Omega
}
$$

### Initialization + ReLU activation

Initialize the recurrent weight as an **Identity Matrix**
- the error derivatives remain constant

Use **ReLU** activation function to flow the gradient directly

---

Even with these methods, RNN has long-term dependencies: front part of input is vanished of generating later part

## Long Short Term Memory

It manages **cell state** $c_t$ stoes memory, and **hidden state** $h_t$, the output of LSTM at the time step $t$

It uses three gate:
- **forget gate** $f_t$: decides how much to forget
- **Input gate** $i_t$: decides how much to add new information
- **Output gate** $o_t$: decides what model will output

$$
\begin{aligned}
f_t &= \sigma(W_fz_t+b_f) && \text{forget gate}\\
i_t &= \sigma(W_iz_t+b_i) && \text{input gate}\\
o_t &= \sigma(W_oz_t+b_o) && \text{output gate}\\
g_t &= \tanh(W_gz_t+b_g) && \text{candidate update}
\end{aligned}
$$

Each cell state $c_t$ and hidden state $h_t$ is updated with:

$$
\begin{aligned} c_t &= \underbrace{f_t\odot c_{t-1}}_{\text{retained memory}} + \underbrace{i_t\odot g_t}_{\text{new write}}\\[4pt] h_t &= \underbrace{o_t\odot\tanh(c_t)}_{\text{exposed memory}} \end{aligned}
$$

For LSTM, the additive update acts like a residual connection

$$
\begin{aligned} \text{Residual block:}\qquad y &= \underbrace{x}_{\text{identity shortcut}} + \underbrace{F(x)}_{\text{learned update}} \\[4pt] \text{LSTM cell:}\qquad c_t &= \underbrace{f_t\odot c_{t-1}}_{\text{gated shortcut}} + \underbrace{i_t\odot g_t}_{\text{learned update}} \end{aligned}
$$

## Gated Recurrent Unit

Gated Recurrent Unit is a variant of LSTM, it uses only **hidden state**
- uses less parameters than LSTM

It uses **reset gate** $r_t$ and **update gate** $z_t$

$$
\begin{aligned}
r_t &= \sigma(W_r x_t + U_r h_{t-1} + b_r),\\
z_t &= \sigma(W_z x_t + U_z h_{t-1} + b_z).
\end{aligned}
$$

Compute **candidate hidden state** $\tilde h_t$

$$
\tilde h_t = \tanh\!\left(W_h x_t + U_h(r_t \odot h_{t-1}) + b_h\right).
$$

Blend the old state and candidate

$$
h_t = z_t \odot h_{t-1} + (1-z_t)\odot \tilde h_t.
$$

Here, if $z_t$ near 1 keeps the old value, $z_t$ near 0 adopts the candidate

## RNN variants and applications

### Bidirectional RNNs

It uses forward RNN and backward RNN, concatenate the output of both RNN and generate outputs

Needs the **whole input** in advance -> fine for classification or tagging, but not for online generation

### Stacked RNNs

The hidden states of one layer are the inputs of the next layer

![The lower GRU sends its hidden state upward and both layers carry their own state to the next step.](figures/10-stacked-recurrent-layers.svg)

### Seq2Seq: Encoder-Decoder Framework

Map an arbitrary length input into fixed size **context vector**, predicts the sequence with decoder, followed by that **context vector** as hidden state

![The encoder summarizes the input in a context vector that initializes the recurrent decoder.](figures/10-encoder-decoder.svg)

To compress the all information of input sequence into **fixed length vector**, the performance drops where length of input sequence increases

### Attention-Based RNNs

To treat a longer input sequence, use **attention mechanism**

For every output, it directly utilize entire input states, generate the decoder output with weighted-combination of hidden states in encoder

For each output step $t$, previous decoder state $s_{t-1}$ acts as a **query**

$$
\begin{aligned}
e_{ti} &= v_a^\top \tanh(W_s s_{t-1}+W_h h_i),\\[4pt]
\alpha_{ti} &= \frac{\exp(e_{ti})}{\sum_{j=1}^{N}\exp(e_{tj})},\\[4pt]
c_t &= \sum_{i=1}^{N}\alpha_{ti}h_i.
\end{aligned}
$$

It is more robust to the length of the input sequences

Allows to **interpret** and **visualize** with the attention map

**Attention for Speech Recognition**
- Capable of handling long sequences

**Attention for Image Annotation**
- Focus on only relevant parts
- the author suggests **hard** and **soft** attention

**Attention for Visual Recognition**
- adaptively selects a sequence of regions from a given image, to perform classsification

---

**Summary**

| Model     | Key Idea                                  | Solves                                            |
| --------- | ----------------------------------------- | ------------------------------------------------- |
| RNN       | hidden state, weights shared across time  | variable-length sequences                         |
| LSTM, GRU | gates, additive memory                    | vanishing gradients                               |
| Seq2seq   | encoder and decoder framework             | different input and output lengths (many to many) |
| attention | weighted sum of all encoder hidden states | fixed-size input representation bottleneck        |

**Remaining Limitations**
- sequential computation: $h_t$ needs $h_{t-1}$, can't be paralleled
- distant words still interact only through many steps
