# Unsupervised Learning — Clustering & Dimensionality Reduction

## Objective
Diagnose and repair a flawed K-Means workflow, then build a reproducible unsupervised learning pipeline for segmentation analysis and low-dimensional visualization of clustered behavioral data.

## Methodology
- Audited a broken K-Means pipeline and identified four specification errors: omitted feature standardization, incorrect API parameter usage, PCA applied before scaling, and missing random-state control.
- Rebuilt the workflow in the correct sequence: **StandardScaler → K-Means → PCA visualization**, ensuring that clustering was performed on properly normalized features.
- Applied the corrected pipeline to synthetic customer behavioral data to recover latent customer segments from differences in behavioral profiles.
- Evaluated candidate values of **K** using cluster-validation diagnostics, including within-cluster inertia and silhouette-based comparisons, while also assessing segment interpretability.
- Compared **PCA** and **UMAP** as dimensionality reduction methods to examine how alternative embeddings preserved cluster structure in two dimensions.
- Packaged the workflow into a reusable `clustering_utils.py` module with helper functions for running the clustering pipeline, evaluating candidate cluster counts, and visualizing PCA-based cluster assignments.

## Key Findings
- The repaired workflow produced stable and reproducible clustering results, correcting the distortions introduced by improper preprocessing and inconsistent model setup.
- Standardization materially improved segmentation quality, confirming that K-Means is highly sensitive to feature scale in multivariate behavioral data.
- The analysis supported an optimal cluster structure of **K = 4**, which aligned well with the synthetic customer profiles embedded in the dataset and produced the most interpretable segmentation outcome.
- **PCA** provided a transparent linear projection that captured the main sources of variation and was useful for economic interpretation of segment differences.
- **UMAP** generally delivered sharper visual separation across clusters, suggesting that it was better at revealing local nonlinear structure in the customer data.
- In practical terms, PCA was more interpretable for reporting and explanation, while UMAP was more effective for visualization when the objective was to highlight clearer boundaries between customer groups.
- The final modular pipeline improved reusability and reproducibility, making the workflow easier to extend to future segmentation and unsupervised learning applications.
