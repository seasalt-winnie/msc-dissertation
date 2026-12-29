# Analysis Code for a Dissertation on Learner–AI Chatbot Interaction

This repository documents the analysis workflow of a dissertation on learner–AI chatbot interaction. The dissertation treats learners' prompts to ChatGPT as observable traces of system use and moves from individual prompts to interaction patterns, trajectories, and recurring sequential structures. It is shared to make the methods transparent.

The workflow follows an abductive orientation that combines computational procedures with researcher-led interpretation. Prompts were first given exploratory labels close to the learner's behavior, which were abstracted and clustered. The researcher then moved iteratively between the clusters and the underlying data to develop the patterns, which were finally coded onto every prompt.

## Workflow

The analysis runs in seven stages. Each stage has its own folder with a README and notebooks, and each stage's input is the previous stage's output.

| Stage | Name | What it does |
|---|---|---|
| 1 | Exploratory Label Generation | LLM-assisted labeling of each prompt, followed by rule-based and manual correction. |
| 2 | Behavioral Label Abstraction | Removes topic-specific content so each label describes the learner's action. |
| 3 | Semantic Clustering | Embeds and clusters the behavioral labels. |
| 4 | Interaction Pattern Development | Proposes candidate names for the clusters; the final patterns were developed by the researcher. |
| 5 | Prompt-Level Pattern Coding | Manual coding of every prompt; no notebooks. |
| 6 | Interaction Trajectory Analysis | Builds each participant's ordered pattern sequence per module and summarizes pattern distribution and diversity. |
| 7 | Sequential Interaction Structure Analysis | Identifies recurring sequential structures and examines how they vary across contexts. |

## Figures

`chapter3_figures.ipynb` and `chapter4_figures.ipynb` produce the dissertation's figures (3.1–3.2 and 4.1–4.4) from the Stage 6 trajectory file.

## Data and manual steps

The participant-level data, which includes learners' prompts, is not shared. The notebooks are provided to make the methods transparent.

Researcher judgment enters at several points: manual review of labels in Stages 1 and 2, pattern development in Stage 4, manual coding in Stage 5, and the coherence review of candidate structures in Stage 7.

## Tools

The notebooks use Python with pandas, numpy, matplotlib, seaborn, openpyxl, statsmodels, scikit-learn, sentence-transformers, umap-learn, hdbscan, tqdm, and requests. The LLM steps used local models served through Ollama; the models are listed in Appendix A of the dissertation.
