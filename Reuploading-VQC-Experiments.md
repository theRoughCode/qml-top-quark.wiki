In this page, we will explore the [[Reuploading VQC]] experiments conducted.

### First-order feature map
| Num samples   | Full dataset |
|:--------------|:-------------|
| Num epochs    | 10           |
| Batch size    | 64           |
| Learning rate | 0.001        |

We conduct a series of experiments using the [[first-order feature map|Variational-Quantum-Classifier#1-first-order-pauli-z]]. 
Unless otherwise stated, the following parameters are used:

| Number of input variables (N) | 3                    |
| :---------------------------- | :------------------- |
| Encoding copies (ec)          | 1                    |
| Ansatz copies (ac)            | 1                    |
| Layers (L)                    | 2                    |
| Loss                          | Binary cross-entropy |
| Final classical (dense) layer | Yes                  |
| Measurement                   | All qubits           |



|        Experiment       | Trainable Params |     Time (s) / epoch     | Test AUC |
| :---------------------: | :--------------: | :----------------------: | :------: |
|                         |        22        |        1567 (P100)       |  0.8297  |
|      Single readout     |        23        |           2021           |  0.8396  |
| `L = 3`, single readout |        29        | 2740 (P100), 2408 (V100) |  0.8277  |
|         Weighted        |        52        |        3152 (P100)       |  0.8336  |

![image](https://user-images.githubusercontent.com/19257435/125846314-273826cf-a008-4bc4-b44a-131a5632818d.png)

Similar to the experiments in previous architectures, we see that measuring all qubits gives us similar (but _slightly_ better) performance with lesser trainable parameters.

![image](https://user-images.githubusercontent.com/19257435/125846525-5c647326-3128-4bf6-ac91-ece3ebeea9f1.png)

There is no difference between the weighted vs non-weighted version, even though the weighted version has almost double the number of parameters. This could be due to a limit with `N = 3` input variables. We should repeat the experiment with `N = 6` to verify.

![image](https://user-images.githubusercontent.com/19257435/125848972-5e495024-0e79-4a1d-947c-249d0d6126f2.png)

In this plot, we compare the effect the number of layers has on performance. The notation used to describe each experiment is `(L, ec, ac)`. We see that increasing the number of layers did not help. Again, this could change if we increase the number of input features `N`.

### Second-order feature map
| Num samples   | Full dataset |
|:--------------|:-------------|
| Num epochs    | 10           |
| Batch size    | 64           |
| Learning rate | 0.001        |

We conduct a series of experiments using the [[second-order feature map|Variational-Quantum-Classifier#2-second-order-pauli-z-product]]. 
Unless otherwise stated, the following parameters are used:

| Number of input variables (N) | 3                    |
| :---------------------------- | :------------------- |
| Encoding copies (ec)          | 1                    |
| Ansatz copies (ac)            | 1                    |
| Layers (L)                    | 2                    |
| Loss                          | Binary cross-entropy |
| Final classical (dense) layer | Yes                  |
| Weighted                      | Yes                  |
| Measurement                   | All qubits           |



|        Experiment       | Trainable Params |     Time (s) / epoch     | Test AUC |
| :---------------------: | :--------------: | :----------------------: | :------: |
|                         |        42        |        1810 (P100)       |  0.8317  |

![image](https://user-images.githubusercontent.com/19257435/128791219-aaf644fd-dec8-453c-8899-f9beff74b63e.png)

We see that the choice of encoding makes no difference in the performance (similar to the VQC case). We will see if we get an improvement when we move to `N = 6` and `N = 9`.