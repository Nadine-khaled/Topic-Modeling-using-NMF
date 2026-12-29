# BBC Article Topic Modeling and Recommendation System

This project uses **Non-Negative Matrix Factorization (NMF)** with the [BBC Full Text Document Classification](https://www.kaggle.com/datasets/alfathterry/bbc-full-text-document-classification) dataset to discover topics and recommend similar news articles.

The notebook [`recommendation-system-topic-modeling-using-nmf.ipynb`](recommendation-system-topic-modeling-using-nmf.ipynb):

- Preprocesses article text and creates a TF-IDF representation
- Extracts 15 latent topics with NMF
- Calculates cosine similarity between articles
- Recommends articles with the closest topic profiles
- Visualizes average topic distributions across categories
- Lists the top words for each topic

## Dataset

The notebook reads `bbc_data.csv` from:

```text
/kaggle/input/datasets/alfathterry/bbc-full-text-document-classification/bbc_data.csv
```

The dataset contains BBC news articles and category labels.

## Requirements

- Python 3
- pandas
- NumPy
- scikit-learn
- Matplotlib
- seaborn

Install the dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

## Usage

### Kaggle

1. Open the notebook in Kaggle.
2. Add the [BBC Full Text Document Classification](https://www.kaggle.com/datasets/alfathterry/bbc-full-text-document-classification) dataset.
3. Run all cells in order.

### Local

Download `bbc_data.csv` from Kaggle, update its path in the notebook if needed, and run:

```bash
jupyter notebook recommendation-system-topic-modeling-using-nmf.ipynb
```

## Method

### Text preprocessing and TF-IDF

The text in the `data` column is converted into a sparse TF-IDF matrix. Common English stop words are removed, and the vocabulary is limited to 5,000 features.

### Topic modeling

NMF decomposes the TF-IDF matrix into topic-to-word and article-to-topic matrices. The 15 selected components represent each article by 15 topic weights.

### Article similarity

Cosine similarity compares the 15-value topic vectors. For a requested article, the recommendation function excludes that article and returns the strongest matches.

### Visualization

A heatmap shows average NMF topic weights by article category, making it easier to compare discovered topics with categories such as sport, technology, business, politics, and entertainment.

## Author

**Nadine Khaled**

- [GitHub](https://github.com/Nadine-khaled)
- [LinkedIn](https://www.linkedin.com/in/nadine-khaled-6abb68253/)
