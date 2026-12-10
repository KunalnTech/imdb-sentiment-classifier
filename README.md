# Week 1: IMDB Sentiment Classifier

**Dataset:** IMDB Dataset of 50K Movie Reviews (Kaggle), 25,000 positive and 25,000 negative reviews.

**Method:** Lowercase the text and remove HTML tags and punctuation, split 80/20 (`random_state=42`), turn text into features with `CountVectorizer(max_features=10000)` fitted on the training set only, then train `LogisticRegression(max_iter=1000)`.

**Test accuracy:** 87.57%

**Files:** `week1_sentiment_classifier.ipynb`

**Limitation:** Bag-of-words ignores word order, so negation such as "not bad at all" can be misclassified.
