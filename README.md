# Topic Modeling of ACL Anthology Abstracts (2021–2025)

Bachelor's thesis project — Saint Petersburg Polytechnic University (SPbPU), 2026.

**Topic:** Automatic topic modeling of computational linguistics research abstracts using classical and neural approaches.

---

## Overview

This project applies and compares four topic modeling methods to a corpus of scientific abstracts from the [ACL Anthology](https://aclanthology.org/) (2021–2025):

- **LDA** — Latent Dirichlet Allocation (via scikit-learn)
- **NMF** — Non-negative Matrix Factorization (via scikit-learn)
- **BERTopic** — neural topic modeling with SBERT encoder (`all-MiniLM-L6-v2`)
- **SciBERT-BERTopic** — BERTopic with a domain-specific scientific encoder (`allenai/scibert_scivocab_uncased`)

Models are evaluated using coherence metrics (C_v, U_mass, C_NPMI), silhouette coefficient, and mean intra-cluster cosine similarity.

---

## Repository Structure

```
├── acl_topic_modeling.ipynb   # main pipeline (single configurable notebook)
└── README.md
```

---

## How to Run

1. Open `acl_topic_modeling.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Mount your Google Drive when prompted
3. Set the corpus size at the top of the notebook:

```python
CORPUS_SIZE = 500   # 500 or 1000
```

- `500` → 100 abstracts per year (2021–2025)
- `1000` → 200 abstracts per year (2021–2025)

4. Run all cells (`Runtime → Run all`)

Outputs (plots, CSV files, model comparison summary) are saved automatically to your Google Drive:

```
MyDrive/colab/acl_topic_modeling_outputs_500/
MyDrive/colab/acl_topic_modeling_outputs_1000/
```

---

## Requirements

The notebook installs all dependencies automatically on first run. Key package versions used in this project:

| Package               | Version |
| --------------------- | ------- |
| bertopic              | 0.17.4  |
| sentence-transformers | 5.3.0   |
| scikit-learn          | 1.6.1   |
| gensim                | 4.4.0   |
| umap-learn            | 0.5.11  |
| nltk                  | 3.9.1   |
| numpy                 | 2.0.2   |
| pandas                | 2.2.2   |

> **Note:** The notebook was developed and tested on Google Colab (Python 3.12, GPU runtime recommended for encoding steps).

---

## Data Source

Abstracts are fetched automatically from the ACL Anthology BibTeX archive:

```
https://aclanthology.org/anthology+abstracts.bib.gz
```

No manual download required — the notebook handles this on startup.

---

## Author

Evelina Nikitina  
Saint Petersburg Polytechnic University  
Institute of Humanities  
2026
