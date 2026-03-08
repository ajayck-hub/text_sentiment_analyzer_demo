# Text Sentiment Analyzer

A Natural Language toolkit designed to determine whether a given phrase holds a positive or negative sentiment. It implements the Naive Bayes Classifier via the NLTK library logic on a dataset of curated Movie Reviews.

## Features
- **Feature Extraction Structure**: Identifies words mathematically parsing standard texts and removing basic `English stopwords`.
- **Pre-configured Dataset**: Connects directly to NLTK's inner movie review distribution matrix.
- **Naive Bayes Modeling**: Classifies multi-dimension sentiments and extracts the top 10 most informative categorical identifiers.
- **Instant Testing**: Accepts any form of custom sentences, processing and evaluating them without rebuilding datasets.

## Prerequisites
- Python 3.x
- `nltk`

## Usage
To evaluate test sentences, execute:

```bash
python text_sentiment.py
```

- When triggered for the first time, it downloads necessary `punkt` and `stopwords` corpus datasets from NLTK.
- The console will reflect its classifier's accuracy percentage on random shuffling inputs.
- It calculates customized outputs provided explicitly in its list, evaluating metrics like "I hated this movie. It was a waste of time and money."
