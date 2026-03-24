# FashionMNIST Unsupervised Learning Pipeline 👗🤖

This repository contains a complete unsupervised learning pipeline implemented on a subset of the **FashionMNIST** dataset. The project explores the synergy between dimensionality reduction and clustering techniques to uncover latent patterns in fashion imagery.

## 📊 Project Overview
The goal was to build and evaluate multiple pipelines to group 7 distinct clothing categories (Trouser, Pullover, Sandal, Shirt, Sneaker, Bag, and Ankle boot) without using their labels during the training phase.

### 🛠️ Key Components
* **Dimensionality Reduction:** Comparison between linear (Truncated SVD) and non-linear methods (Autoencoders & Variational Autoencoders).
* **Clustering Algorithms:** Implementation of K-Means, Gaussian Mixture Models (GMM), and DBSCAN.
* **Latent Space Analysis:** In-depth study of bottleneck sizes ($d=2$ vs. $d=32$) and their impact on data reconstruction and semantic continuity.

## 🏆 Final Results
The project evaluated 6 different pipelines across multiple metrics, including Adjusted Rand Index (ARI), Normalized Mutual Information (NMI), and Silhouette Score.

| Pipeline | ARI | NMI | Silhouette | Accuracy |
| :--- | :--- | :--- | :--- | :--- |
| **AE + GMM** | **0.5149** | **0.6235** | 0.3622 | **0.6961** |
| **SVD + K-Means** | 0.4483 | 0.5786 | 0.2611 | 0.5919 |
| **AE + K-Means** | 0.4026 | 0.5559 | **0.4355** | 0.6269 |

> **Key Finding:** The **Autoencoder + GMM** combination emerged as the most effective pipeline, achieving the highest classification accuracy and label alignment.

## 🔍 Visual Insights
* **Bottleneck Impact:** Increasing the latent dimension from $d=2$ to $d=32$ significantly improved reconstruction fidelity, moving from blurry silhouettes to sharp, detailed images.
* **Semantic Continuity:** Linear interpolation in the $d=32$ latent space demonstrated smooth and realistic transitions between different clothing items.

## 💻 Tech Stack
* **Frameworks:** PyTorch (Neural Networks), Scikit-learn (Clustering & SVD).
* **Visualization:** Matplotlib, t-SNE.
* **Optimization:** Hungarian Algorithm for optimal label matching.

## 👥 Contributors
* Yuval Nerson
* Shani Nadav
* Noa Klein
