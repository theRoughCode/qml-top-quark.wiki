In this page, we will explore the data reuploading experiments conducted.

### Initial comparison of feature maps

| Num samples | 10000 |
|:------------|:------|
| Num epochs  | 10    |
| Batch size  | 64    |

As a quick baseline, we compare the performance with varying number of qubits and layers. In the multi-qubit models, CZ entangling is used between layers and the last qubit is measured and used as the readout qubit and fed into a single dense layer with a sigmoid activation. These models were chosen so that each model had the same number of trainable parameters (20).

![image](https://user-images.githubusercontent.com/19257435/125495034-b25eaf24-8aa9-4518-a938-34c4b83201a5.png)

In this preliminary experiment, we see that the single qubit case outperforms the multi-qubit case. This could just be a result of the small sample size and low number of training epochs.