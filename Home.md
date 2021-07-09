# 4 Top Quark Classification

## Background
The Standard Model predicts the (rare) production of 4 top quarks from proton-proton interactions (pp → ttt-t-). The leading candidate in the search for the 4 top quark production comes from events with a single-lepton plus jets final state from proton-proton collisions at √s = 13 TeV. The leading background is the tt- + jets background. Supervised machine learning methods can be employed to classify events with the 4 top quark signal against the competing tt ̄ + jets background.

## Dataset
The dataset consists of Monte-Carlo simulated events with 76 inputs and a binary label (1 = signal, 0 = background). The dataset was analyzed classically in a previous work to rank the inputs based on their relative importance for classification. In our experiments, we will be using the 2017 (Nj >= 4) dataset.

### Preprocessing
In all experiments, the dataset is first preprocessed via the following steps:
1. Retrieve top N variables according to relative importance ranking
2. Standardize (remove mean and scale to unit variance) dataset
3. Normalize dataset to (-1, 1)

## Quantum Machine Learning
Recently, great strides have been made in the field of quantum computing and advances in quantum hardware have made it feasible to conduct small-scale experiments on NISQ-era devices. Due to the high dimensionality that the quantum Hilbert space provides, quantum computers could potentially offer exponential speedups over their classical counterparts. As a result, the field of quantum machine learning (QML) has been receiving a lot of interest as a potential avenue for achieving better performance than classical machine learning models. However, current NISQ-era quantum hardware have very few qubits and are susceptible to noise. In spite of this, it is still valuable to identify and characterize the performance of current QML models.

In this project, we seek to compare the performance of the following QML models on the 4 top quark dataset:
- Variational Quantum Classifier
- Data Reuploading
- VQC + Reuploading