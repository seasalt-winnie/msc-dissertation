# Stage 3 — Semantic Clustering of Behavioral Labels

This stage groups the behavioral labels from Stage 2 into semantically coherent clusters. Labels are embedded using a sentence-transformer model, then clustered via UMAP dimensionality reduction followed by HDBSCAN. Several pipeline configurations and parameter combinations are compared, and per-cluster diagnostics (size, membership probability, coherence) are reported before exporting the final cluster assignments.

## Notebooks

| Notebook | Description |
|---|---|
| `01_behavioral_label_clustering.ipynb` | Embeds behavioral labels and clusters them using UMAP + HDBSCAN, producing cluster assignments and diagnostics. |
