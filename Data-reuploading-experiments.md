In this page, we will explore the data reuploading experiments conducted.

### Initial comparison of feature maps

| Num samples | 10000 |
|:------------|:------|
| Num epochs  | 10    |
| Batch size  | 64    |

As a quick baseline, we compare the performance with varying number of qubits and layers. In the multi-qubit models, CZ entangling is used between layers and the last qubit is measured and used as the readout qubit and fed into a single dense layer with a sigmoid activation. These models were chosen so that each model had the same number of trainable parameters (20).

![image](https://user-images.githubusercontent.com/19257435/125495034-b25eaf24-8aa9-4518-a938-34c4b83201a5.png)

In this preliminary experiment, we see that the single qubit case outperforms the multi-qubit case. This could just be a result of the small sample size and low number of training epochs.

### Single qubit classifier
| Num samples                   | Full dataset         |
| :---------------------------- | :------------------- |
| Num input features (N)        | 3                    |
| Num epochs                    | 10                   |
| Batch size                    | 64                   |
| Learning rate                 | 0.001                |
| Loss                          | Binary cross-entropy |
| Final classical (dense) layer | Yes                  |


We conduct a series of experiments using the single-qubit classifier, where `L` is the number of layers used (by default, `L=6`).

#### Compression
We test the performance of compressing the encoding and variational layers, and the addition of weights to the input features. We also test adding a tanh  activation function to the result of the compression + weights to bound the value between (-1, 1).


|                    Experiment                    | Trainable Params | Time (s) / epoch | Test AUC |
| :----------------------------------------------: | :--------------: | :--------------: | :------: |
|                                                  |        20        |       1723       |   0.829  |
|                    Compressed                    |        20        |    980 (V100)    |   0.829  |
|               Compressed + weighted              |        38        |    891 (V100)    |  0.8295  |
|          `L = 3`, compressed + weighted          |        20        |    540 (V100)    |  0.8285  |
| `L = 3`, compressed + weighted + tanh activation |        20        |    595 (P100)    |  0.8321  |

![image](https://user-images.githubusercontent.com/19257435/125504972-f932cf1c-4c85-4648-bacd-60fc1431c894.png)

We see that the compressed version has similar performance to the uncompressed version, but with a much faster training time. Adding the weights achieves even better performance.

![image](https://user-images.githubusercontent.com/19257435/125505725-c7d141a0-8616-45ec-8093-bd6ff3cd78c7.png)

Adding the tanh activation function has similar performance but we should leave it in to help us bound the output values.

#### Preceding dense layer
Adding weights and bias to the input features is similar to adding a classical dense layer before passing the outputs to the quantum circuit. The main difference is that, in a dense layer, all inputs are factored in to each output, shown by the larger number of trainable parameters.

| Experiment | Trainable Params | Time (s) / epoch | Test AUC |
| :--------: | :--------------: | :--------------: | :------: |
|   `L = 6`  |        74        |    1056 (P100)   |  0.8337  |
|   `L = 3`  |        28        |    611 (P100)    |  0.8304  |

![image](https://user-images.githubusercontent.com/19257435/125510528-c10c47c5-e737-4c37-bbba-c1028baa56d3.png)

Even though the dense layer has more trainable parameters and has potentially more power because they consider all inputs, it has a similar performance to the compressed + weighted version. A possible explanation is that ~0.83 is the best performance we can get from 3 input variables.