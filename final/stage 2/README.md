# Stage 2 — Behavioral Label Abstraction

This stage abstracts the exploratory labels from Stage 1 into purely behavioral categories by removing topic‑specific content while preserving the underlying action. Labels were first processed through rule‑based stripping, using a set of "no‑change" prefixes and regex patterns that captured common structural forms. Any labels still containing topical content were then sent to a local LLM for abstraction. Notebook 01 documents this automated pipeline. Notebook 02 applies targeted corrections to the pipeline output and flags ambiguous cases for manual review.

## Notebooks

| Notebook | Description |
|---|---|
| `01_stripping_pipeline.ipynb` | Abstracts exploratory labels into behavioral labels. |
| `02_stripping_corrections.ipynb` | Corrects and flags ambiguous labels for review. |
