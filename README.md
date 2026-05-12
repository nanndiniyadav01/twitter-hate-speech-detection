# Twitter Hate Speech Detection using NLP and Transformers

A Natural Language Processing (NLP) project focused on detecting hateful, racist, and sexist tweets using both classical machine learning techniques and transformer-based deep learning models.

---

## Project Overview

This project explores multiple NLP approaches for hate speech detection on Twitter data.

The workflow includes:
- Text preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Feature engineering using Bag-of-Words and TF-IDF
- Machine Learning model comparison
- Hyperparameter tuning
- Transformer-based classification using DistilBERT

The project compares traditional ML techniques with modern transformer architectures to analyze performance differences in hate speech classification.

---

## Features

- Tweet preprocessing and normalization
- Stopword removal and text cleaning
- WordCloud visualization
- Hashtag frequency analysis
- Bag-of-Words and TF-IDF vectorization
- Multiple ML model comparison
- Hyperparameter tuning using GridSearchCV
- Threshold optimization for imbalanced datasets
- Transformer-based NLP using DistilBERT
- Performance evaluation using F1-score, Precision, Recall, and Accuracy

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- XGBoost
- HuggingFace Transformers
- PyTorch

---

## Models Implemented

### Classical Machine Learning Models
- Naive Bayes
- Logistic Regression
- Random Forest
- XGBoost
- Support Vector Machine (SVM)

### Transformer-Based Model
- DistilBERT

---

## Model Performance

| Model | F1 Score |
|------|------|
| Naive Bayes | 0.58 |
| Logistic Regression | 0.67 |
| Random Forest | 0.65 |
| XGBoost | 0.58 |
| SVM | **0.69** |
| DistilBERT | 0.61 |

---

## Dataset

The dataset contains tweets categorized as:
- Normal tweets
- Racist/Sexist tweets

Dataset used:
Twitter Hate Speech Detection Dataset

---

## Visualizations Included

- Word Clouds
- Hashtag Frequency Analysis
- Model Comparison Graphs
- Confusion Matrices
- Tweet Distribution Analysis

---

## Key Insights

- SVM combined with TF-IDF achieved the best performance on this dataset.
- Classical NLP approaches remained highly competitive for short-text classification tasks.
- DistilBERT demonstrated contextual understanding but was limited by lightweight fine-tuning and computational constraints.
- Hyperparameter tuning and threshold optimization significantly improved classification performance.

---

## Future Improvements

- Deploy using Streamlit or Flask
- Train larger transformer models (BERT/RoBERTa)
- Real-time Twitter API integration
- Multi-class hate speech classification
- Improved handling of imbalanced datasets

---

## Conclusion

This project demonstrates practical implementation of both classical and modern NLP techniques for hate speech detection. It highlights the importance of preprocessing, feature engineering, model selection, and evaluation in NLP pipelines while comparing the strengths of traditional machine learning and transformer-based deep learning approaches.

---

## Author

### Nandini Yadav

GitHub: https://github.com/nanndiniyadav01
