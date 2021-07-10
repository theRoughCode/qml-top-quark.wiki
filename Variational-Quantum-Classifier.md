# Variational Quantum Classifier

The variational quantum classifier (VQC) is a class of QML models that encode the classical data into the qubits via an encoding layer, applies tunable gates via a variational layer, and finally measures the qubits to get a result.

## Encoding layer
We use the following encoding layers (from [this paper](https://arxiv.org/abs/1804.11326)):
### 1. First-order Pauli Z
This encodes the input features into the angle of the Z gates. This is a trivial feature map that is easy to simulate classically.

![First-order Pauli Z](https://user-images.githubusercontent.com/19257435/125150806-92969300-e110-11eb-81db-9dc22f36e569.png)

### 2. Second-order Pauli Z (Product)
This encodes the input features once as in the first-order case, and then introduces higher-order features by multiplying features into the angles of an RZZ gate (decomposed into CNOT, Z, CNOT).

![Second-order Pauli Z](https://user-images.githubusercontent.com/19257435/125151138-fa4ddd80-e112-11eb-90d9-b64620ffe250.png)


