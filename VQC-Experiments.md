In this page, we will explore the experiments conducted.

### Initial comparison of feature maps

| Num samples  | 10000  |
|---|---|
| Num epochs  | 10  |
| Batch size  |  64 |

As a quick baseline, we compare the performance of the various feature maps. In each model, the encoding and variational layers are repeated twice.

![image](https://user-images.githubusercontent.com/19257435/125151675-e788d800-e115-11eb-9288-fcc980d19f85.png)

It was surprising to see that the first-order feature map performed the best, since harder-to-simulate circuits should give more power. This could be due to the small sample size or insufficient number of training epochs.