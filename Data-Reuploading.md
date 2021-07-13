# Data Reuploading

The data reuploading architecture as introduced by [Perez-Salinas et. al](https://arxiv.org/abs/1907.02085) reuploads the input features multiple times throughout the circuit. Reuploading data seems to have an improvement and the authors prove that this reuploading architecture with a single qubit is a universal classifier.

![pennylane-reuploading](https://pennylane.ai/qml/_images/universal_layers.png)

## Encoding layer
The input features are bucketed into groups of 3 (and zero-padded if not a multiple of 3). Each group (`x = x_0, x_1, x_2`) is then encoded into single-qubit rotation gates (`U(x) = Rz(x_2) * R_y(x_1) * R_x(x_0)`).

## Variational layer
The variational layer is simply the same `U(x)` as above but given a trainable `θ` as input.

The above layers are repeated `l` times (e.g. `U(θ) * U(x) * ... * U(θ) * U*(x)`).

## Compressed version
The authors of the paper also introduce a compressed version in which the encoding and variational layers can be done in a single step: `U(x, θ) = U(x + θ)`. Additionally, they suggest adding weights to each input feature which would function similarly to weights in a classical neural network: `U(x, θ) = U(w * x + θ)`.

## Multiple qubits
Extending the single-qubit data reuploading classifier to the multi-qubit case is not obvious. The authors of the paper suggest duplicating the layout across each qubit with the possibility of entanglement.

The experiments can be found in [[Data reuploading experiments]].
