# FashionMNIST Unsupervised Learning Pipeline 👗🤖

This repository contains a complete unsupervised learning pipeline implemented on a subset of the **FashionMNIST** dataset. [cite_start]The project explores the synergy between dimensionality reduction and clustering techniques to uncover latent patterns in fashion imagery. [cite: 1, 4, 13]

## 📊 Project Overview
[cite_start]The goal was to build and evaluate multiple pipelines to group 7 distinct clothing categories (Trouser, Pullover, Sandal, Shirt, Sneaker, Bag, and Ankle boot) without using their labels during the training phase. [cite: 4, 22, 94]

### 🛠️ Key Components
* [cite_start]**Dimensionality Reduction:** Comparison between linear (Truncated SVD) and non-linear methods (Autoencoders & Variational Autoencoders). [cite: 238, 239, 240, 684]
* [cite_start]**Clustering Algorithms:** Implementation of K-Means, Gaussian Mixture Models (GMM), and DBSCAN. [cite: 242, 243]
* [cite_start]**Latent Space Analysis:** In-depth study of bottleneck sizes ($d=2$ vs. $d=32$) and their impact on data reconstruction and semantic continuity. [cite: 1235, 1236, 1301, 1493]

## 🏆 Final Results
[cite_start]The project evaluated 6 different pipelines across multiple metrics, including Adjusted Rand Index (ARI), Normalized Mutual Information (NMI), and Silhouette Score. [cite: 246, 247, 248, 249, 256]

| Pipeline | ARI | NMI | Silhouette | Accuracy |
| :--- | :--- | :--- | :--- | :--- |
| **AE + GMM** | **0.5149** | **0.6235** | 0.3622 | **0.6961** |
| **SVD + K-Means** | 0.4483 | 0.5786 | 0.2611 | 0.5919 |
| **AE + K-Means** | 0.4026 | 0.5559 | **0.4355** | 0.6269 |

> [cite_start]**Key Finding:** The **Autoencoder + GMM** combination emerged as the most effective pipeline, achieving the highest classification accuracy and label alignment. 

## 🔍 Visual Insights
* [cite_start]**Bottleneck Impact:** Increasing the latent dimension from $d=2$ to $d=32$ significantly improved reconstruction fidelity, moving from blurry silhouettes to sharp, detailed images. [cite: 1333, 1334]
* [cite_start]**Semantic Continuity:** Linear interpolation in the $d=32$ latent space demonstrated smooth and realistic transitions between different clothing items. [cite: 1518, 1524]

## 💻 Tech Stack
* [cite_start]**Frameworks:** PyTorch (Neural Networks), Scikit-learn (Clustering & SVD). [cite: 26, 32, 35, 369]
* [cite_start]**Visualization:** Matplotlib, t-SNE. [cite: 25, 377]
* [cite_start]**Optimization:** Hungarian Algorithm for optimal label matching. [cite: 934, 947]

## 👥 Contributors
* Yuval Nerson
* Shani Nadav
* Noa Klein
