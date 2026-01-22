# 🎬 IMDb Sentiment Analysis — Classic ML Comparison

Comparative study of text classification models on the IMDb movie review dataset, achieving **84.5% accuracy** with an MLP classifier.

## Highlights

- **3 Classifiers Compared**: Naive Bayes, Logistic Regression, MLP
- **Best Result**: 84.5% accuracy (MLP + TF features)
- **Feature Engineering**: TF vs. TF-IDF comparison
- **Vocabulary Analysis**: Coverage study to determine optimal vocabulary size

## Results Summary

| Classifier | Features | Accuracy | TPR | FPR |
|------------|----------|----------|-----|-----|
| Naive Bayes | TF | 79.75% | 0.760 | 0.165 |
| Logistic Regression | TF | 82.75% | 0.845 | 0.190 |
| **MLP** | **TF** | **84.50%** | **0.855** | **0.165** |
| Naive Bayes | TF-IDF | 78.00% | 0.745 | 0.185 |
| Logistic Regression | TF-IDF | 81.50% | 0.815 | 0.185 |
| MLP | TF-IDF | 83.25% | 0.830 | 0.165 |

## Key Findings

- **TF features outperform TF-IDF** for sentiment classification on this dataset
- **MLP** captures complex non-linear patterns that linear models miss
- **Vocabulary size of ~5,000** balances informativeness and computational efficiency
- Rare words contribute little to generalization and may introduce noise

## Quick Start

```bash
# Install dependencies
pip install scikit-learn numpy pandas matplotlib jupyter

# Run the notebook
jupyter notebook Sentiment_Analysis.ipynb
```

## Project Structure

```
imdb-sentiment-analysis/
├── Sentiment_Analysis.ipynb   # Full analysis notebook
└── README.md
```

## Technologies

Python • scikit-learn • NumPy • Pandas • Matplotlib • Jupyter

## Author

**Mia Khan** — CS 6120 NLP, 2025

