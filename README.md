# Moroccan Traffic Law — Arabic RAG Q&A System

## Overview
A complete Retrieval-Augmented Generation (RAG) system
for answering legal questions about the Moroccan Traffic Code (Law 52.05)
in Arabic, with a Gradio web interface.

## Pipeline
1. Data loading — 328 articles + 465 chunks (CSV)
2. Embeddings — paraphrase-multilingual-MiniLM-L12-v2
3. FAISS indexing — cosine similarity (384 dimensions)
4. Retrieval — Top-3 semantic search
5. Out-of-domain detection — threshold = 0.55
6. Generation — Qwen2.5-0.5B vs Qwen2.5-1.5B benchmarking
7. Web interface — Gradio

## Results
| Metric | Score |
|--------|-------|
| Recall@3 | 1.00 |
| Precision@3 | 0.33 |
| OOD Detection | ✅ |

## Models Benchmarked
| Model | Size | Quality |
|-------|------|---------|
| Qwen2.5-0.5B | ~1GB | Fast, basic |
| Qwen2.5-1.5B | ~3GB | Better Arabic |

## Dataset
- `code_route_articles_clean.csv` — 328 articles (9 columns)
- `code_route_chunks_for_rag.csv` — 465 chunks (12 columns)

## Tech Stack
Python · FAISS · Sentence-Transformers · Transformers
Qwen2.5 · Gradio · Pandas · PyTorch

## Usage
```bash
pip install sentence-transformers faiss-cpu transformers gradio pandas
jupyter notebook "devoir finale 2.ipynb"
```

## Author
Imad ELMIRI — Master IASD, FST Tanger 2025/2026