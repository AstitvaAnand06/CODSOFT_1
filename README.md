🎬 Movie Genre Classification
A Python-based machine learning project that predicts the genre of a movie from its plot or description using a Linear Support Vector Classifier (LinearSVC) along with TF-IDF vectorization.
The project also includes a simple Tkinter GUI for smooth interaction.

✨ Features

Trains a LinearSVC model on movie plot descriptions to classify genres.

Uses TF-IDF vectorization to transform text into numerical features.

Handles multi-class genre prediction across 25+ genres.

Offers a Tkinter GUI for user-friendly usage.

Shows predictions with matching genre emojis 🎭.

Saves and loads the trained model and vectorizer through joblib.

📂 Dataset
The model is trained on the IMDB Genre Classification dataset.
https://www.kaggle.com/datasets/hijest/genre-classification-dataset-imdb

⚙️ How It Works

Data Parsing → Reads and processes training and test files.

Data Cleaning → Normalizes text (lowercasing, removing symbols, stopwords).

Feature Extraction → Merges titles & descriptions, then vectorizes using TF-IDF.

Model Training → Fits a LinearSVC classifier on the extracted text features.

Prediction & Evaluation → Predicts genres and checks performance.

GUI → Enter a movie description → instantly receive genre predictions.

📊 Accuracy
Model: Linear Support Vector Classifier (LinearSVC)
Accuracy: ~58.33% on the test set.

🔧 Possible Improvements

Hyperparameter tuning (C, loss, penalty).

Testing deep learning models (LSTMs, BERT).

Using advanced embeddings (Word2Vec, GloVe).

🛠️ Requirements
Python 3.7+
Libraries:

pandas

scikit-learn

joblib

tkinter (built into Python)

re

os
