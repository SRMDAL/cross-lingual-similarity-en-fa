# English–Persian Sentence Similarity

This project explores whether a pretrained multilingual sentence embedding model can identify pairs of English and Persian sentences that have similar meanings.

I used sentence embeddings and cosine similarity to compare sentence pairs, then tested different similarity thresholds to see how they affect the classification results. I also looked at incorrectly classified pairs to better understand where the approach might fail.

This is a small exploratory project using a manually created dataset, rather than a benchmark or a trained model.

## Dataset

The dataset contains 30 English–Persian sentence pairs:

- 20 pairs labelled as equivalent (`1`)
- 10 pairs labelled as not equivalent (`0`)

Each pair contains an English sentence, its Persian counterpart, and a label indicating whether the two sentences convey the same meaning.

The dataset is stored in `en_fa_semantic_pairs.csv`.

## Method

The project uses the pretrained `paraphrase-multilingual-MiniLM-L12-v2` model from the `sentence-transformers` library.

The main steps are:

1. Load the sentence pairs and their labels.
2. Generate sentence embeddings for the English and Persian sentences.
3. Calculate cosine similarity between the embeddings of each pair.
4. Apply different similarity thresholds to classify the pairs.
5. Calculate precision, recall and F1-score for each threshold.
6. Examine false positives and false negatives at a threshold of 0.5.

## Results and Error Analysis

The threshold comparison showed how changing the similarity threshold affected the classification results on this dataset.

At a threshold of 0.5, the model classified 27 out of 30 pairs correctly. There were three false positives and no false negatives.

At higher thresholds, the results changed. For example, thresholds of 0.65 and 0.70 produced no classification errors on these 30 pairs.

These results should be interpreted with caution. The dataset is small, and the same sentence pairs were used for threshold comparisons and evaluation. Therefore, the results do not show how well the model would perform on new, unseen sentence pairs.

The error analysis also provided examples of cases where a high cosine similarity score did not necessarily mean that two sentences had the same meaning.

## Repository Contents

- `sentence_similarity_analysis.ipynb` — Updated notebook containing the experiments, threshold comparison and error analysis.
- `Semantic_Similarity_EN_FA (2).ipynb` — Earlier version of the notebook, retained to show the initial exploration.
- `en_fa_semantic_pairs.csv` — Manually curated English–Persian sentence pairs.
- `README.md` — Project description and information about the methodology.
- 
## Libraries

- Python
- sentence-transformers
- pandas
- NumPy
- scikit-learn
- Matplotlib

## Limitations and Possible Improvements

This project is limited by the small size of its manually curated dataset. The threshold comparisons are exploratory and should not be treated as evidence of general performance.

Possible next steps include expanding the dataset, using a separate test set, and examining the model's behaviour on a wider range of sentence pairs.
- `original_exploration.ipynb` — Earlier version of the analysis, retained for reference.
## Author

Saghar Majd Asil
