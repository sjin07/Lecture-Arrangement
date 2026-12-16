# Image Classification with MLPs

MLP suffers from optimization issues, difficult to train deep networks effectively.

We can train the model for image classification, with MLPs:
- Flattening the image
- Use non-linear activation
- Softmax for the last output

Here, every hidden unit is connected to every pixel

**Problems**
- Too many parameters: fully connected layer consumes a lot of parameters, can not scale up
- No spatial structure: pixels are treated all same
- No translation invariance: a shifted object gives a very different input vector

# Convolution Neural Network

## Key Idea: Matching Patterns

Match small local patterns:
- (1) break the template into small pieces: called filters
- (2) record the response at every position with that filter (convolution operation)

**strictly, the computation used for CNN is cross-correlation, no difference in practice since $w$ is learned**

---

**Convolution is a linear map with special weight matrix**
- each row has only $K$ nonzero entries, using same K weights

## Layer of Convolutional Neural Network

**Zero Padding** P: add P rows and columns of zeros around input
- Preserving the size of input

**Stride** S: move the filter S pixels at a time
- Downsamping effect

With input size $H$, filter size $K$, padding $P$, stride $S$, the output size is:

$$
H' = \left\lfloor\frac{H+2P-K}{S}\right\rfloor+1
$$

(same with width $W'$ too)

The size of filter is: $C_{in}\times K\times K$, each layer has $C_{out}$ filters
- $C_{out}\times C_{in}\times K\times K$ weights, $C_{out}$ bias

With minibatch,

$$
N\times C_{in}\times H\times W\quad\longrightarrow\quad N\times C_{out}\times H'\times W'
$$

## Parameters and Computation Cost

**Number of Parameters**

$$
\boxed{P=(K_h\times K_w\times C_{in}+1)\times C_{out}}
$$

**Number of Multiply-Accumulate Operations**

$$
\boxed{\text{MACs}=H_{out}W_{out}C_{out}K_hK_wC_{in}}
$$

## 1 $\times$ 1 Convolution

If kernel size is 1, each output mixes the channels at one position

Also called **pointwise convolution**

Cheapest way to change the number of channels

## Depthwise Convolution

Each channel is filtered by its own $K\times K$ filter

C channels in -> C channels out; $CK^2$ weights

Only **spatial** filtering

## Depthwise Separable Convolution

Replace a standard conv with depthwise + pointwise
- *e.g. 3 by 3 depthwise conv -> BN, ReLU -> pointwise conv -> BN, ReLU*

Standard conv takes $C_{out}\cdot C_{in}\cdot K^2$ parameters

Depthwise + Pointwise conv takes $C_{in}\cdot K^2 + C_{out}\cdot C_{in}$ parameters
- Depthwise: $C_{in}\cdot K^2$
- Pointwise: $C_{out}\cdot C_{in}$
- About $K^2$ times fewer weights and computation, when $C_{out}\gg K^2$

## Receptive Field

The **receptive field** is the input region determines the output region

$L$ stacked $K\times K$ conv layers: $1 + L(K-1)$ receptive field for each output

Stacked $3\times 3$ layer and bigger layer has same receptive field; $3\times 3$ layer provides less weights and multiple layer gives nonlinearity (ReLU)

## Pooling Layers

Pooling make the representations smaller and more manageable

**Max pooling**: output the largest value in each window
- the gradient is routed only to the input had **highest value**

**Average Pooling**: output the mean value in each window
- eacch input gets $1/K^2$ of upstream gradient

**Global Average Pooling** (GAP): average each channel over all $H\times W$ positions

### The Advantages of Pooling

Pooling acts on each channel separately, with **no parameters**

With downsampling of pooling,
- less computation and memory in later layers
- larger receptive field
- **compresses** information: each window is summarized into one value, provide more **abstract** features

Alternative: **strided convolution**
- it is learned downsampling, common in modern CNNs

---

**Convolutional Neural Network** makes the feature more abstract over layers: edges -> parts -> objects -> ...

## Example Architectures

**LeNet**
- A scale and bias in average pooling layer
- Each filter sees only some channel
- tanh activations and average pooling

**AlexNet**
- deep 8 layers

**VGG**
- Deeper layer
- stacked $3\times 3$ convs: less parameters, large receptive field
- paramters mostly in three FC layers at last
- design rules: size decreases, channels increase -> make every stage has same computation
	- Memory mostly in early layers, parameters mostly in late layers
- Batch norm lets VGG train faster with a larger learning rate

**ResNets**
- add skip connection, and let the extra layers to learn the residual of error
	- smooth forward propagation, smooth backward propagation
- all $3\times 3$ conv, spatial size / 2 = # filters $\times$ 2
- match channel and size with pointwise conv + stride, ReLU after addition

**Bottleneck Design**
- reduce channel with pointwise conv, doing conv layer, restore channel with pointwise conv
- reducing parameter size largely

**Preactivation Design**
- Give ReLU before add the skip connection; preserve skip connection signal well
