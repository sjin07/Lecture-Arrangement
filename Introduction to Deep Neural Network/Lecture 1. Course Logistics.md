# AI, Machine Learning, and Deep Learning

**Artificial Intelligence** (AI): Modeling intelligence by machine

**Machine Learning** (ML): Learning from data, and generalization to unseen data

**Representation Learning** (or Feature Learning): Discovering representation from raw data

**Deep Learning**: Using deep neural networks (DNN)

# Why do we need to learn DNN?

Most recent AI applications are built on Deep Neural Networks
- *e.g. Robotics, Generative AI, AI agents*

DNN have become a general-purpose computational framework for AI

## Three Key Ingredients of Deep Learning

**(1) Data**: More data enables larger models to learn richer and generalizable patterns

**(2) Computing Resources**: GPUs and specialized hardware make large-scale training possible

**(3) Scalable Models**: the parameter can be scalable (can be computed in parallel)

## How Did Neural Networks Become Deep and Large?

Training deep neural network was historically difficult
- With vanishing/exploding gradients, unstable optimization, overfitting, high computational cost, ...

For History,
- **AlexNet** (2012): Deep learning becomes practical
	- Demonstrated DNN is effective on large-scale or real-world problems
- **BatchNorm & ResNet** (2015): Going much deeper
	- Normalization layers made training deep neural network faster and stable
	- Residual connections provides more efficient learning
- **Transformer** (2017)
	- Self-attention mechanism is highly parallelizable; enabled much more fast large-scale traning
- **GPT-3** (2020): Scaling up transformers
	- Scaling up showed strong capabilities
	- Demonstrated simply scaling models can improve performance
- **More architectural advances..** (2021 ~)

The focus has shifted toward **efficient scaling**
- For modern DNNs, **scalability** has become a key design
