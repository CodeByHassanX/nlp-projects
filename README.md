# Natural language processing

## [Fake news detection](fake-news-detection/)

This project uses TF-IDF features and logistic regression to classify news text. It illustrates how preprocessing choices at training time affect inference. A prediction reflects patterns in training data and cannot verify an article’s claims.

1. Review the [training notebook](fake-news-detection/notebooks/fake_news_detection.ipynb) for preprocessing and evaluation.
2. Follow the [project setup](fake-news-detection/README.md) to prepare the model and dependencies.
3. Compare the [API](fake-news-detection/backend/main.py) with the [React client](fake-news-detection/frontend/src/App.jsx) to see how text and predictions travel between them.
