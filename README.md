# Multimodal Representation Learning for Music Clustering  
### Using Variational Autoencoders and Conditional Latent Models

This repository contains the complete implementation, experiments, results, and report for a multimodal music clustering study using deep generative models.  
The project systematically investigates how **Variational Autoencoders (VAE)** and **Conditional VAEs (CVAE)** learn structured latent representations from **audio, lyrics, and genre metadata**, and how these representations improve clustering quality compared to classical baselines.

---

##  Project Overview

Music data is inherently multimodal, combining:
- **Audio signals** (spectral features)
- **Lyrics** (textual semantics)
- **Categorical metadata** (genre, language)

This project explores three progressively complex tasks:

| Task | Description |
|----|----|
| **Easy** | Language-based clustering using lyrics only |
| **Medium** | Multimodal clustering using audio + lyrics |
| **Hard** | Conditional multimodal clustering using audio + lyrics + genre |

Each task is evaluated using standard clustering metrics and visual analysis.

---

##  Repository Structure


> **Important:**  
> Image filenames are used **exactly as generated** and **must not be renamed**, as they are referenced directly in the LaTeX report.

---

## Models Implemented

### Deep Generative Models
- Variational Autoencoder (VAE)
- Multimodal VAE (Audio + Lyrics)
- Conditional VAE (Audio + Lyrics + Genre)

### Baseline Methods
- PCA + K-Means
- Autoencoder + K-Means
- Direct MFCC-based clustering

---

## Feature Engineering

### Audio
- MFCC extraction (fixed-length)
- Standardization and normalization

### Lyrics
- Text cleaning and normalization
- TF-IDF and embedding-based representations

### Labels
- Language labels (Easy Task)
- Genre labels (Medium & Hard Tasks)

---

## Evaluation Metrics

Clustering performance is evaluated using:

- **Silhouette Score**
- **Davies–Bouldin Index**
- **Normalized Mutual Information (NMI)**
- **Adjusted Rand Index (ARI)**
- **Cluster Purity**

Higher values are better for all metrics except Davies–Bouldin Index (lower is better).

---

## Visualizations

The following visual analyses are provided:

- t-SNE latent space projections
- Cluster vs. true label comparisons
- Genre and language distribution per cluster
- Reconstruction examples from latent space
- Tabular and bar-chart metric comparisons

All figures are saved in the `results/` directory and used directly in the report.

---

## Report

The final thesis/report is written using the **NeurIPS 2024 LaTeX template** and includes:

- Full methodology
- Dataset descriptions
- Quantitative and qualitative analysis
- Comparison with baselines
- Discussion and conclusions

### Compile Instructions (Overleaf / Local)
```latex
\usepackage[final]{neurips_2024}
