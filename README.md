# NLP Assignment 3: Transformer-Based Review Understanding with RAG

## Student Information
- **Name:** Eman Ali
- **Roll Number:** 23i-2564
- **Section:** DS-A
- **Course:** CS-4063 Natural Language Processing

## Execution Instructions

### 1. Setup
- Enable GPU: Runtime → Change runtime type → T4 GPU
- Mount Google Drive containing datasets

### 2. Dataset
Place the following `.gz` files in `/content/drive/MyDrive/NLP_Data/`:
- `beauty.json.gz`
- `home.json.gz`
- `sports.json.gz`

### 3. Run Notebook
Run all cells top to bottom in order.

### 4. Outputs
- Models saved in `models/` directory
- Results saved in `results/` directory

## System Components

| Part | Description |
|------|-------------|
| Part A | Encoder-only Transformer (sentiment + verbosity) |
| Part B | Retrieval module (cosine similarity) |
| Part C | Decoder-only Transformer + RAG pipeline |

## Results Summary

| Metric | Score |
|--------|-------|
| Sentiment Accuracy | 83.7% |
| Verbosity Accuracy | 97.2% |
| RAG Perplexity | 4.10 |
| Improvement vs Baseline | 22.8% |

## Dependencies
