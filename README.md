🎬 Movie Genre Classification
A Python-based machine learning project that predicts a movie’s genre from its plot or description using LinearSVC and TF-IDF vectorization.
Includes a clean and simple Tkinter GUI for smooth interaction.

✨ Features
🔥 Trains a LinearSVC model on movie plot descriptions
🧠 Converts text into numerical features using TF-IDF
🎯 Supports 25+ multi-class genre predictions
🖥️ Comes with a user-friendly Tkinter GUI
🎭 Shows predictions with matching genre emojis
💾 Saves & loads models/vectorizers using joblib

📂 Dataset
📁 Trained on the IMDB Genre Classification Dataset.
https://www.kaggle.com/datasets/hijest/genre-classification-dataset-imdb

⚙️ How It Works
📘 Data Parsing → Reads & processes training/test files
🧹 Data Cleaning → Lowercasing, removing symbols, stopwords
⚡ Feature Extraction → Combines title + description, vectorizes with TF-IDF
🤖 Model Training → Fits a LinearSVC classifier
🔍 Prediction & Evaluation → Predicts genres & checks accuracy
🪟 GUI → Enter a description → get instant predictions

📊 Accuracy
📈 Model: LinearSVC
🎯 Accuracy: ~58.33% on the test dataset

🔧 Possible Improvements
⚙️ Hyperparameter tuning (C, loss, penalty)
🤖 Trying deep learning models (LSTMs, BERT)
🔤 Using advanced embeddings (Word2Vec, GloVe)

🛠️ Requirements
🐍 Python 3.7+
📚 Libraries:

pandas

scikit-learn

joblib

tkinter

re

os
