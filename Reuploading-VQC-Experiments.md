In this page, we will explore the [[Reuploading VQC]] experiments conducted.

### First-order feature map
| Num samples   | Full dataset |
|:--------------|:-------------|
| Num epochs    | 10           |
| Batch size    | 64           |
| Learning rate | 0.001        |

We conduct a series of experiments using the [[first-order feature map|Variational-Quantum-Classifier#1-first-order-pauli-z]]. 
Here, `ec` and `ac` stand for "encoding copies" and "ansatz copies", respectively. Unless otherwise stated, the following parameters are used:

| Number of input variables (N) | 3                    |
| :---------------------------- | :------------------- |
| Encoding copies (ec)          | 1                    |
| Ansatz copies (ac)            | 1                    |
| Layers (L)                    | 2                    |
| Loss                          | Binary cross-entropy |
| Final classical (dense) layer | Yes                  |
| Measurement                   | All qubits           |



|   Experiment   | Trainable Params |     Time (s) / epoch     | Test AUC |
| :------------: | :--------------: | :----------------------: | :------: |
|                |        22        |        1567 (P100)       |  0.8297  |
| Single readout |        23        |           2021           |  0.8396  |
|     `L = 3`    |        29        | 2740 (P100), 2408 (V100) |  0.8277  |
|    Weighted    |        52        |        3152 (P100)       |  0.8336  |