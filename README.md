# BBC Article Topic Modeling and Recommendation System

This project applies **Non-Negative Matrix Factorization (NMF)** to the BBC Full-Text Document Classification dataset to discover latent topics in news articles and build a content-based recommendation system.

The notebook:

- Loads and explores the BBC article dataset
- Preprocesses article text and creates a TF-IDF representation
- Uses NMF to extract 15 latent topics
- Calculates cosine similarity between articles in the NMF feature space
- Recommends the most similar articles for a selected article
- Visualizes average topic distributions across article categories
- Displays the top words associated with each discovered topic

## Dataset

Dataset: [BBC Full Text Document Classification](https://www.kaggle.com/datasets/alfathterry/bbc-full-text-document-classification)

The notebook reads `bbc_data.csv` from Kaggle at:

```text
/kaggle/input/datasets/alfathterry/bbc-full-text-document-classification/bbc_data.csv
```

The dataset contains BBC news articles with category labels.

## Notebook

- [`recommendation-system-topic-modeling-using-nmf.ipynb`](recommendation-system-topic-modeling-using-nmf.ipynb)

## Requirements

- Python 3
- pandas
- NumPy
- scikit-learn
- Matplotlib
- seaborn

Install the Python dependencies with:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

## Usage

### Run on Kaggle

1. Open the notebook in Kaggle.
2. Add the [BBC Full Text Document Classification](https://www.kaggle.com/datasets/alfathterry/bbc-full-text-document-classification) dataset to the notebook.
3. Run all cells in order.

### Run locally

1. Download `bbc_data.csv` from Kaggle.
2. Update the CSV path in the notebook if it differs from the Kaggle input path.
3. Start Jupyter Notebook or JupyterLab and open the notebook.

```bash
jupyter notebook recommendation-system-topic-modeling-using-nmf.ipynb
```

## Method

1. **Text preprocessing:** The articles are converted into a TF-IDF matrix, removing common English stop words and limiting the vocabulary to 5,000 features.
2. **Topic modeling:** NMF reduces the TF-IDF matrix to 15 latent components.
3. **Recommendation:** Cosine similarity measures how closely articles share their NMF topic representations.
4. **Visualization:** A heatmap shows how strongly each article category corresponds to the discovered topics.

   
## Author

**Nadine Khaled**

- [GitHub](https://github.com/Nadine-khaled)
- [LinkedIn](https://www.linkedin.com/in/nadine-khaled-6abb68253/)

