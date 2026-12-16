In truncated backpropagation through time, detaching the hidden state at a chunk boundary does not reset the value to zero for the next chunk, it just detach the gradient doesn't flow onto downstream gradient

In energy based model, the partition function drops out of the gradient of the log density with respect to the input

For inductive setup, learned shared functions that aggregate features from sampled neighborhoods are required. Using specific node ID or graph ID can't applied on inductive setting, due to graph is changing.

Classifier-free guidance uses conditional and unconditional predictions from one denoiser and combines them during sampling

In standard RNN, the hidden-to-hidden weight matrix is shared across timesteps

For a fixed energy-based model, points with lower energy have higher density
