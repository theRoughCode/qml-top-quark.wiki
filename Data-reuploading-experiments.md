In this page, we will explore the data reuploading experiments conducted.

### Initial comparison

| Num samples | 10000 |
|:------------|:------|
| Num epochs  | 10    |
| Batch size  | 64    |

As a quick baseline, we compare the performance with varying number of qubits and layers. In the multi-qubit models, CZ entangling is used between layers and the last qubit is measured and used as the readout qubit and fed into a single dense layer with a sigmoid activation. These models were chosen so that `D = 6`, where `D = Q * L`, `Q` is the number of qubits and `L` is the number of layers. As a result, each model has the same number of trainable parameters (20).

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

### Multi-qubit classifier
We now see if we can get any performance improvement from using more qubits. Again, we use `N = 3`. We also use the notation `(Q, L)` to denote the number of qubits `Q` and layers `L` used. By default, only the last qubit will be measured. We also experiment with measuring all qubits and feeding the output into a classical dense layer with sigmoid activation.

Following the results of the single-qubit experiments, we will be using the compressed + weighted architecture.

|      Experiment     | Trainable Params | Time (s) / epoch | Test AUC |
| :-----------------: | :--------------: | :--------------: | :------: |
|        (2, 3)       |        38        |    984 (P100)    |  0.8329  |
|        (3, 2)       |        38        |    987 (V100)    |  0.8292  |
| (2, 3), measure all |        39        |    1077 (P100)   |  0.8333  |
| (3, 2), measure all |        40        |    1139 (P100)   |  0.8299  |

![image](https://user-images.githubusercontent.com/19257435/125512381-8c2f0c79-de2d-48ae-b9e0-68e98a9cca9e.png)

We see that all of the experiments provided similar performance. However, there is a _slight_ improvement with the experiments that measured all its qubits when compared to the single-qubit readout. From these experiments, we see that increasing the number of qubits has no performance gain. However, there is also no performance loss. Thus, in the NISQ era where shallow-depth circuits are preferred, it might be preferable to use a higher number of qubits in exchange for a shallower circuit.

### 6 variables
We've seen a similar plateau in performance as in [[VQC Experiments]] with `N = 3` input variables. We saw in those experiments that increasing the number of input variables offered a jump in performance. We verify below that increasing the number of input variables with data reuploading offers a performance gain as well.

#### Single qubit

|           Experiment           | Trainable Params | Time (s) / epoch | Test AUC |
| :----------------------------: | :--------------: | :--------------: | :------: |
|      (1, 6)     Compressed     |        38        |    1740 (V100)   |  0.8415  |
| (1, 6)   Compressed + weighted |        74        |    1823 (V100)   |  0.8665  |
| (1, 3)   Compressed + weighted |        38        |    1573 (P100)   |  0.8657  |

![image](https://user-images.githubusercontent.com/19257435/125514115-d88b58df-e7be-4567-b44d-8ea80429773c.png)

Similar to the `N = 3` case, the weighted case offered better performance by `~0.02`.

![image](https://user-images.githubusercontent.com/19257435/125514159-1fbfd273-a8e1-4d15-8249-70bd4e9dadee.png)

Using half the number of layers (and hence almost half the number of parameters) gives almost similar results. This confirms that the weighted inputs offers greater performance than the non-weighted inputs.

#### Multiple qubits
We now experiment with multiple qubits. Following the results of previous experiments, we will use the following architecture:
- weighted + compressed
- tanh activation
- measure all qubits and feed into dense layer

| Experiment | Trainable Params | Time (s) / epoch | Test AUC |
| :--------: | :--------------: | :--------------: | :------: |
|   (2, 3)   |        75        |    2464 (V100)   |  0.8673  |
|   (3, 2)   |        76        |    1898 (V100)   |  0.8668  |
|   (6, 1)   |        79        |    2015 (P100)   |  0.8679  |

![image](https://user-images.githubusercontent.com/19257435/125533995-77f10581-7992-46d2-802c-6fd79c95fd70.png)

Again, we see that increasing the number of qubits while keeping `D = Q * L` the same offers similar performance.

If we double the number of parameters, we get the following results:

| Experiment | Trainable Params | Time (s) / epoch | Test AUC |
| :--------: | :--------------: | :--------------: | :------: |
|   (3, 4)   |        76        |    3071 (P100)   |  0.8677  |
|   (6, 2)   |        79        |    3860 (V100)   |  0.8663  |

![image](https://user-images.githubusercontent.com/19257435/127195980-f95ce911-36f0-4992-8f2d-d76d797bf3fd.png)

In this experiment, we see that doubling the number of parameters yielded no improvement.

### 9 variables

Unless otherwise stated, the following parameters are used:

| Num samples                   | Full dataset         |
| :---------------------------- | :------------------- |
| Num epochs                    | 10                   |
| Batch size                    | 64                   |
| Learning rate                 | 0.001                |
| Loss                          | Binary cross-entropy |
| Final classical (dense) layer | Yes                  |
| Compressed layers             | Yes                  |
| Weighted inputs               | Yes                  |
| Tanh activation               | Yes                  |

| Experiment | Trainable Params | Time (s) / epoch | Test AUC |
| :--------: | :--------------: | :--------------: | :------: |
| (1, 6)     | 110              | 2573 (P100)      | 0.8787   |
| (2, 3)     | 111              | 2375 (V100)      | 0.8789   |
| (3, 2)     | 112              | 2425 (P100)      | 0.8787   |
| (6, 1)     | 115              | 2728 (P100)      | 0.8815   |
| (1, 3)     | 56               | 1376 (P100)      | 0.8778   |
| (3, 4)     | 220              | 4533 (P100)      | 0.8779   |
| (6, 2)     | 223              | 4412 (P100)      | 0.8817   |

#### `D = 6`

Comparing the models with `D = 6`, we see the following results:

![image](https://user-images.githubusercontent.com/19257435/129780422-a6876cb4-4624-4171-8032-2a4293937154.png)

The performance are similar, but we do see a small increase in performance as we increase the number of qubits.

#### Halving number of parameters
Let's see how the performance changes as we vary the number of layers. For the 1 qubit case, if we halve the number of layers (and the number of trainable parameters), we get similar results with the `L = 6` case having a marginal improvement:

![image](https://user-images.githubusercontent.com/19257435/129782278-678d4510-9480-48b1-bda3-94849e0ffdb0.png)

#### Doubling the number of parameters
If we double the number of trainable parameters, we get the following:

![image](https://user-images.githubusercontent.com/19257435/129785729-ebd52b08-a44d-4090-b886-5cb390edb4a5.png)

Doubling the parameters offers similar performance, with the `(6, 2)` case outperforming _slightly_, although, this could be a statistical difference.

#### Re-ordering inputs
In this experiment, we try re-ordering the inputs such that we assign the next-highest input variable to the next encoding group (i.e. the first group will have variables 1, 4, 7, the second group will have 2, 5, 8, and the third rotation will have 3, 6, 9). This spreads out the "importance" of each encoding group.

| Experiment | Trainable Params | Time (s) / epoch | Test AUC |
| :--------: | :--------------: | :--------------: | :------: |
| (1, 3)     | 56               | 1131 (P100)      | 0.8781   |
| (6, 2)     | 223              | 4502 (P100)      | 0.8809   |

![image](https://user-images.githubusercontent.com/19257435/130293680-d8a56378-b5da-4039-a5b1-27ecd70c4f6d.png)

We see that re-ordering the inputs seems to provide slightly better performance.

#### Zero-initialization
We try initializing the weights to 0 instead of randomly to see if we get any improvement.

| Experiment | Trainable Params | Time (s) / epoch | Test AUC |
| :--------: | :--------------: | :--------------: | :------: |
| (1, 3)     | 56               | 1128 (P100)      | 0.8779   |
| (6, 2)     | 223              | 4285 (T4)        | 0.8787   |

![image](https://user-images.githubusercontent.com/19257435/130578360-cdb4f3ff-5238-4b8a-a1c9-2a89fe30ac85.png)

We see a slight improvement in performance in both cases. Next, we should see if combining this zero initialization with the re-ordered variables provides even better performance:

| Experiment | Trainable Params | Time (s) / epoch | Test AUC |
| :--------: | :--------------: | :--------------: | :------: |
| (1, 3)     | 56               | 1071 (T4)        | 0.8782   |
| (6, 2)     | 223              | 4344 (T4)        | 0.8807   |

![image](https://user-images.githubusercontent.com/19257435/130588295-bcc2afd7-b24e-43ff-ae56-9e4111fc517c.png)

We see that combining them gives similar performance and doesn't offer improvements.