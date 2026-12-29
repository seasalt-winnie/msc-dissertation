# Stage 1 — Exploratory Label Generation

This stage combined automated LLM-based labeling with iterative human review. Following initial label generation, outputs were refined through rule-based corrections, an LLM review pass, and multiple rounds of manual verification against the original prompts. Notebooks 01–08 document the automated pipeline. Notebook 09 is one of the rule-based correction passes applied between rounds of manual review; the remaining rounds are summarized here.

## Notebooks

| Notebook | Description |
|---|---|
| `01_exploratory_coding.ipynb` | Generates initial exploratory labels for student prompts using a local LLM. |
| `02_combine_batch_outputs.ipynb` | Combines per-batch labeling outputs into a single dataset. |
| `03_rule_based_corrections_and_flags.ipynb` | Applies rule-based label corrections and flags rows needing further review. |
| `04_reviewed_student_centric.ipynb` | LLM-based review pass to re-frame labels around student communicative intent. |
| `05_rule_based_cleanup_1.ipynb` | Rule-based cleanup of labels flagged for review. |
| `06_rule_based_cleanup_2.ipynb` | Second rule-based cleanup pass addressing remaining edge cases. |
| `07_tail_recovery.ipynb` | Recovers labels for prompts truncated during earlier processing. |
| `08_finalize_labels.ipynb` | Slims the dataset to key columns and finalizes the label column. |
| `09_quasi_banned_cleanup.ipynb` | Rule-based correction pass applied after manual review. |
