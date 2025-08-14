Title

# Fake News Detection using LSTM and NLP

Project Overview

This project implements a deep learning-based approach for classifying news articles as Fake or Real using Long Short-Term Memory (LSTM) networks. The solution includes data preprocessing, exploratory data analysis (EDA), model training, and a research paper documenting the methodology and results. Achieved 99.15% test accuracy on the Kaggle Fake and Real News Dataset.

Features

Data cleaning and preprocessing (stopword removal, lemmatization, punctuation removal)

Exploratory Data Analysis (EDA) with word clouds, frequency plots, and class distribution

LSTM-based deep learning model for binary text classification

Evaluation metrics: Accuracy, Precision, Recall, F1-Score, Confusion Matrix, ROC Curve

Research paper documenting methodology, experiments, and results

Tech Stack

Python, TensorFlow/Keras, Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn, NLTK

Jupyter/Google Colab for development

Kaggle dataset for Fake News Detection

Dataset

Kaggle "Fake and Real News Dataset"
Dataset Link

Results
Metric	Score
Accuracy	99.15%
Precision	99.20%
Recall	99.10%
F1-Score	99.15%
Repository Structure

(Include the file structure as shown above.)

How to Run
# Clone repository
git clone https://github.com/Saf-52/fake-news-detection-lstm.git
cd fake-news-detection-lstm

# Install dependencies
pip install -r requirements.txt

# Run EDA notebook
jupyter notebook notebooks/01_data_visualization.ipynb

# Run model training
jupyter notebook notebooks/02_model_training.ipynb

Research Paper

See /paper/Fake_News_Detection_Paper.pdf for full methodology and results.
