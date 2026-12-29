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

### 1. Text preprocessing and TF-IDF

The notebook begins with the article text in the `data` column. It converts each article into a numerical representation using **TF-IDF** (Term Frequency-Inverse Document Frequency).

- **Term frequency** measures how often a word appears in a single article.
- **Inverse document frequency** reduces the importance of words that occur frequently throughout many articles.
- Common English stop words are removed because words such as "the", "and", and "of" do not usually indicate a meaningful topic.
- The vocabulary is limited to the top 5,000 features.

The result is a sparse matrix where each row represents an article and each column represents a word. A large TF-IDF value means that a word is especially informative for that article.

### 2. Topic modeling with NMF

**Non-Negative Matrix Factorization (NMF)** decomposes the TF-IDF matrix into two smaller non-negative matrices:

- A topic-to-word matrix showing the words associated with each topic
- An article-to-topic matrix showing how strongly each article belongs to each topic

The notebook selects 15 components, so each article is represented by 15 topic weights instead of thousands of word features. These weights describe the article's latent thematic profile. For example, articles about football and tennis may receive high weights in sports-related topics, while articles about companies and markets may receive high weights in business-related topics.

The top words for each NMF component can be inspected to interpret the meaning of each latent topic.

### 3. Article similarity

After NMF, each article is represented by a 15-value topic vector. The notebook uses **cosine similarity** to compare these vectors.

Cosine similarity measures the angle between two vectors rather than their raw distance. A score close to 1 means that two articles have very similar topic profiles, while a score close to 0 means that their topics are less similar.

The similarity calculation creates a matrix containing a similarity score for every pair of articles. For a requested article, the recommendation function sorts this row by similarity score in descending order, removes the original article itself, and returns the strongest matches.

### 4. Topic distribution visualization

The average NMF topic weights are grouped by the original article labels and displayed as a heatmap.

- Each row represents an article category.
- Each column represents one latent NMF topic.
- Each color and numeric value represents the average topic weight for that category.

The heatmap makes it easier to see whether discovered topics align with real categories such as sport, technology, business, politics, or entertainment.

## Author

**Nadine Khaled**

- [GitHub](https://github.com/Nadine-khaled)
- [LinkedIn](https://www.linkedin.com/in/nadine-khaled-6abb68253/)
