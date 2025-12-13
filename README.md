# cross-lingual-similarity-en-fa
A small project exploring English–Persian sentence similarity using multilingual embeddings


# Cross-lingual Sentence Similarity (English–Persian)

This project explores semantic similarity between English and Persian (Farsi) sentences using multilingual sentence embeddings. The goal is to examine how well pretrained multilingual language models capture meaning across languages, even when one of them is low-resource.

The project is intentionally small and focused, and is designed as a reproducible exploratory study rather than a large-scale benchmark.

---

## Motivation

Cross-lingual semantic similarity is a key component of many NLP tasks such as machine translation evaluation, information retrieval, and hate or misinformation detection across languages. For low-resource languages like Persian, transfer learning via multilingual models is often the most practical approach.

This project serves as a hands-on investigation into:
- How multilingual embeddings behave across languages
- How similarity thresholds affect classification decisions
- Where and why errors occur

---

## Data

The dataset consists of a small manually curated set of English–Persian sentence pairs with binary labels:

- `equivalent`: sentences convey the same meaning
- `not_equivalent`: sentences do not convey the same meaning

The dataset is stored in `data.csv` with the following columns:
- `english_sentence`
- `persian_sentence`
- `label`

---

## Methodology

- A pretrained multilingual sentence embedding model from the `sentence-transformers` library is used.
- English and Persian sentences are embedded into a shared vector space.
- Cosine similarity is computed between paired sentence embeddings.
- A similarity threshold is applied to classify sentence pairs as equivalent or not.
- Performance is analyzed using basic classification metrics and error analysis.

---

## Error Analysis

The project includes a simple error analysis step, examining:
- False positives (non-equivalent sentences predicted as equivalent)
- False negatives (equivalent sentences predicted as non-equivalent)

By adjusting the similarity threshold, the trade-off between precision and recall can be observed and interpreted.

---

## Files

- `similarity_analysis.ipynb` — Jupyter notebook containing all experiments and analysis
- `data.csv` — English–Persian sentence pairs with labels
- `README.md` — Project description

---

## Tools & Libraries

- Python
- sentence-transformers
- scikit-learn
- pandas
- matplotlib

---

## Notes

This project was developed as a learning and exploration exercise and can be extended in several directions, including:
- Larger or more diverse datasets
- Other language pairs
- Fine-tuning multilingual models
- Application to downstream tasks such as hate speech detection

---

## Author

Saghar Majd Asil
