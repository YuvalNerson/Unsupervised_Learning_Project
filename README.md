# Unsupervised Learning on FashionMNIST

A team project comparing dimensionality-reduction and clustering pipelines on seven FashionMNIST clothing categories. Labels are withheld from model training and used only to evaluate how well the resulting clusters align with the known categories.

## Project workflow

- Reduce image representations with Truncated SVD, autoencoders, and variational autoencoders.
- Cluster the resulting representations with K-Means, Gaussian Mixture Models (GMM), and DBSCAN.
- Compare latent bottleneck sizes (`d=2` and `d=32`) using reconstruction quality and cluster metrics.
- Inspect latent-space structure and interpolations between samples.

## Results

Selected results from the six evaluated pipelines are shown below. Accuracy is computed after matching cluster IDs to category labels with the Hungarian algorithm; ARI and NMI provide label-permutation-invariant clustering metrics.

| Pipeline | ARI | NMI | Silhouette | Matched accuracy |
|---|---:|---:|---:|---:|
| **AE + GMM** | **0.5149** | **0.6235** | 0.3622 | **0.6961** |
| SVD + K-Means | 0.4483 | 0.5786 | 0.2611 | 0.5919 |
| AE + K-Means | 0.4026 | 0.5559 | **0.4355** | 0.6269 |

The AE + GMM pipeline achieved the strongest ARI, NMI, and matched accuracy among these rows; AE + K-Means had the highest silhouette score.

## Notebook

- [Project notebook](./Unsupervised_Learning_Project_Group_10.ipynb) — implementation, experiments, visualizations, and evaluation.

## Tech stack

- **PyTorch** for autoencoders and neural-network components.
- **scikit-learn** for SVD, clustering, and evaluation metrics.
- **Matplotlib** and **t-SNE** for visual analysis.

## Team

- Yuval Nerson
- Shani Nadav
- Noa Klein

This was completed as a team project.
