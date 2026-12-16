# Graph Neural Network

Many real-world data types can be represented as graphs -> graph aware neural network

## Vanilla Graph Neural Network

A neural network architecture with a graph structure $G=(V,E)$

Each node and edge can contain **labels**: $l_v\in\{1,\dots,L_V\}$, $l_e\in\{1,\dots,L_E\}$

The node representation for node $v$ is $h_v^{(0)}=x_v$

It consist two steps: **propagation step**, **output layer**

### Propagation Step

It passes the information through neighbors

$$
\begin{aligned}
x_v^\star
&= f_w\!\left(
   \ell_v,\,
   (\ell_{vu})_{u\in\mathcal N(v)},\,
   (x_u^\star)_{u\in\mathcal N(v)},\,
   (\ell_u)_{u\in\mathcal N(v)}
   \right),\\
o_v &= g_w(x_v^\star,\ell_v).
\end{aligned}
$$

In here, neighbors mean:
- input to that node
- output from that node

At iteration $t$, it becomes

$$
x_v^{(t+1)} =\sum_{u\in\mathcal N(v)}
 h_w\!\left(\ell_v,\ell_{vu},x_u^{(t)},\ell_u\right).
$$

Normally, it uses **Aggregate** function and **Combine** function to update each state

$$
\begin{aligned}
m_{u\to v}^{(\ell)}
&=M_\ell\!\left(h_v^{(\ell)},h_u^{(\ell)},e_{uv}\right)
&&\text{form a message from }u\text{ to }v,\\
m_v^{(\ell)}
&=\operatorname{AGG}_{u\in\mathcal N(v)}m_{u\to v}^{(\ell)}
&&\text{combine incoming messages},\\
h_v^{(\ell+1)}
&=U_\ell\!\left(h_v^{(\ell)},m_v^{(\ell)}\right)
&&\text{update the node representation}.
\end{aligned}
$$

After $k$ iterations of aggregation, each node captures **structure information** in k-hops

### Output Layer

The output model can do several task: **node level**, **graph level**

For **node level taks**, apply a classifier to each final node representation
For **graph level tasks**, create a dummy super node or pooling all of the nodes

$$
\hat y_v=\operatorname{softmax}(W_{\text{node}}h_v^{(L)}+b_{\text{node}}),
\qquad
h_G=\frac{1}{|V|}\sum_{v\in V}h_v^{(L)}.
$$

## Gated Graph Neural Networks

GG-NNs use **GNN** with a fixed number of timesteps $T$ and use **BPTT**

The edge matrix $A$ determines how nodes communicate, consist outgoing edges and incoming edges

$$
h_v^{(0)}=\begin{bmatrix}x_v\\0\end{bmatrix},
\qquad
m_v^{(t)}=b+\sum_{(u,\ell,v)\in E} M_\ell h_u^{(t-1)}.
$$

Here $(u,\ell,v)$ is an edge of type $\ell$ from $u$ to $v$, and $M_\ell$ is a learned matrix shared by edges of that type.
### Propagation

With a single node and round, write $h=h_v^{(t-1)}$ and $m=m_v^{(t)}$. The update is:

$$
\begin{aligned}
z &= \sigma(W_zm+U_zh),\\
r &= \sigma(W_rm+U_rh),\\
\tilde h &= \tanh\!\bigl(W_hm+U_h(r\odot h)\bigr),\\
h_v^{(t)} &= (1-z)\odot h+z\odot\tilde h.
\end{aligned}
$$

### Output Layer

GG-NN supports **node selection** tasks by obtaining $a_v=[h_v^{(T)};x_v]$, a softmax across the nodes gives the probability of selecting each one:

$$
s_v=g(a_v),
\qquad
P(v\mid G,X)=\frac{\exp(s_v)}{\sum_{u\in V}\exp(s_u)}.
$$

A graph level uses **gated sum pooling**:

$$
h_G=\tanh\!\left(
  \sum_{v\in V}
  \underbrace{\sigma(i(a_v))}_{\text{gate}}
  \odot
  \underbrace{\tanh(j(a_v))}_{\text{node contribution}}
\right).
$$

## Graph Convolutional Networks

It uses same weights, each layer is computed with layer-wise propagation

With including the node information itself, it adds self-loops in the graph

$$
\tilde A=A+I,\qquad
\tilde D_{ii}=\sum_j\tilde A_{ij},\qquad
S=\tilde D^{-1/2}\tilde A\tilde D^{-1/2}.
$$

For further normalizing of degrees, it multiplies inverse function of diagonal degree matrix

$$
\boxed{H^{(\ell+1)}=\sigma\!\left(SH^{(\ell)}W^{(\ell)}\right)},
\qquad H^{(0)}=X.
$$

#### Semi-Supervised Learning with GCNs

Labeling one node per community and training GCN, it can linearly separate the communities in embedding

**Over-Smoothing**
- If the model depth too large, features of all nodes converge into the same value

## GraphSAGE

In GNN, two main ideas are used for learning:
- **transductive learning**: train, test split within one graph; predicting masked nodes
- **inductive learning**: split train, test within a set of graphs; predicting full graph

Prior of GraphSAGE were primarily focus on transductive setting -> GraphSAGE uses **inductive** supervised learning

\* GNN algorithms mostly can apply both learning methods

GraphSAGE builds a node embedding by sampling its neighbors, with learned transformations

GraphSAGE uniformly samples a fixed size set of $K$-hop neighbors

At forward pass, it utilizes **aggregate functions**:

$$
\begin{aligned}
\mathbf m_v^{(k)}
&= \operatorname{AGG}_k\!\left(\{\mathbf h_u^{(k-1)}:u\in S_k(v)\}\right),\\
\mathbf r_v^{(k)}
&= \phi\!\left(W_k[\mathbf h_v^{(k-1)}\Vert\mathbf m_v^{(k)}]\right).
\end{aligned}
$$

It uses several aggretate functions:
**Mean Aggregation**

$$
\begin{aligned}
\mathbf m_v^{(k)}
&= \frac{1}{|S_k(v)|}\sum_{u\in S_k(v)}\mathbf h_u^{(k-1)},\\
\mathbf r_v^{(k)}
&= \phi\!\left(
W_{k,\mathrm{self}}\mathbf h_v^{(k-1)} + W_{k,\mathrm{nbr}}\mathbf m_v^{(k)}
\right).
\end{aligned}
$$

**LSTM aggregation**
- based on **LSTM** architecture, with **random permutation** of node's neighbor to make it permutation invariant

**Pooling Aggregation**
- each neighbor's vector is independently fed through a fully-connected neural network and **max-pooling** is applied

It can predict the graph label using the aggregated information

## Graph Attention Networks

**GAT** computes the embedding of each node with **self-attentions**
- The operation is **efficient** due to **parallelizable**
- It can be applied to graph nodes having **different degrees**
- Model is directly applicable to **inductive learning** problem

GAT learns both **convolutional weights** and **attention coefficients**

$$
z_i=Wh_i,\qquad
e_{ij}=\operatorname{LeakyReLU}\!\left(a^\top[z_i\Vert z_j]\right).
$$

$$
\alpha_{ij}=
\frac{\exp(e_{ij})}
{\sum_{r\in\mathcal N_i}\exp(e_{ir})},
\qquad
\sum_{j\in\mathcal N_i}\alpha_{ij}=1.
$$

$$
h_i'=\sigma\!\left(\sum_{j\in\mathcal N_i}\alpha_{ij}z_j\right).
$$

- Here, $a$ is a single-layer feedforward neural network

In practice, multi-head attention is used

### Comparison with Other Models

**GAT vs GCN**
- GAT allow to assign **different importance** of neighborhood
- Analyzing attention weights gives us **interpretability**

**GAT vs GraphSAGE**
- GraphSAGE needs to sample, and LSTM aggregator is not **order-invariant**
- GAT does not suffer from these issues

GAT outperformed the baselines both transductive and inductive settings

---

Self-attention is a GNN on the complete graph
- GAT has the same idea with attention over only the neighbors

## Other Architectures

**Graphomer: Distance-Aware Attention**
- bias the attention with graph structure

**TokenGT: Nodes and Edges as Tokens**
- make every node and every edge as a token

---

**Key Ideas of GNN**
- Aggregate the neighbors, and combine with the node itself
- Same weights for every node, $K$ layers cover the $K$-hop neighborhood
- Equivariant layers + invariant readout: the node order does not matter in aggregate function

No architecture always wins for this GNN
