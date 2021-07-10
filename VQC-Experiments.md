In this page, we will explore the experiments conducted.

### Initial comparison of feature maps

| Num samples | 10000 |
|:------------|:------|
| Num epochs  | 10    |
| Batch size  | 64    |

As a quick baseline, we compare the performance of the various feature maps. In each model, the encoding and variational layers are repeated twice.

![image](https://user-images.githubusercontent.com/19257435/125151675-e788d800-e115-11eb-9288-fcc980d19f85.png)

It was surprising to see that the first-order feature map performed the best, since harder-to-simulate circuits should give more power. This could be due to the small sample size or insufficient number of training epochs.

### First-order feature map (3 variables)
| Num samples   | Full dataset |
|:--------------|:-------------|
| Num epochs    | 10           |
| Batch size    | 64           |
| Learning rate | 0.001        |


We conduct a series of experiments using the [[first-order feature map|Variational-Quantum-Classifier#1-first-order-pauli-z]] and only 3 input variables. 
Here, `ec` and `ac` stand for "encoding copies" and "ansatz copies", respectively. Unless otherwise stated, the following parameters are used:

| ec                            | 2                    |
|:------------------------------|:---------------------|
| ac                            | 2                    |
| Loss                          | Binary cross-entropy |
| Final classical (dense) layer | Yes                  |



|        Experiment        | Trainable Params | Time (s) / epoch | Test AUC |
| :----------------------: | :--------------: | :--------------: | :------: |
|                          |        23        |       1904       |   0.829  |
|         MSE loss         |        23        |                  |  0.8227  |
| No final classical layer |        21        |       1532       |  0.8223  |

#### Vary number of copies
We ran experiments to see how the performance changes as we vary the number of encoding/ansatz copies.

|   Experiment   | Trainable Params | Time (s) / epoch | Test AUC |
| :------------: | :--------------: | :--------------: | :------: |
| ec = 1, ac = 2 |        23        |       1323       |  0.8303  |
| ec = 1, ac = 1 |        17        |        935       |  0.8222  |

![image](https://user-images.githubusercontent.com/19257435/125152540-1f464e80-e11b-11eb-85d5-16ced85ba4ab.png)

We see that they have similar performance. It seems that the number of encoding copies does not affect performance, but the number of ansatz copies might (although it could just be due to the smaller number of trainable parameters).