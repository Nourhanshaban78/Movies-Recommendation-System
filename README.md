# 🎬 Movie Recommendation System

## 📌 Project Overview

This project is a **Movie Recommendation System** built using Python and Machine Learning techniques. It recommends movies based on textual similarities between movie descriptions and features.

The system analyzes movie-related text, converts it into numerical representations, and calculates similarity scores to identify movies that are most similar to a selected movie.

## 🛠️ Technologies & Libraries

- **Python** – Main programming language.
- **Pandas** – Data manipulation and data analysis.
- **NumPy** – Numerical computations and array operations.
- **Scikit-learn** – Machine learning and text feature extraction.

## ⚙️ How It Works

The recommendation system follows these steps:

### 1. Data Processing and Sorting
- Loaded and explored the movie dataset using Pandas.
- Prepared the textual data for feature extraction.
- Sorted the movies in descending order based on the selected sorting criterion.

### 2. Text Feature Extraction – CountVectorizer

Since machine learning models work with numerical data rather than raw text, I used **CountVectorizer** from `sklearn.feature_extraction.text` to convert textual information into numerical vectors.

CountVectorizer:
- Tokenizes the text into individual words.
- Builds a vocabulary from the available text.
- Converts each movie's text into a numerical vector based on word frequency.

### 3. Cosine Similarity

I used **Cosine Similarity** to measure the similarity between movie vectors.

It calculates the cosine of the angle between two vectors. A higher similarity score indicates that two movies have more similar textual features.

This allows the system to identify movies with similar descriptions or content.

### 4. Recommendation Function

Finally, I implemented a function called `recommendation()`.

The function:
1. Takes a movie title as input.
2. Finds the selected movie in the dataset.
3. Calculates or retrieves its similarity scores with other movies.
4. Sorts the similarity scores in descending order.
5. Returns the most similar movies as recommendations.

## 🧠 Machine Learning Concepts Applied

- Text Feature Extraction
- Natural Language Processing (NLP) basics
- Bag of Words (BoW)
- CountVectorizer
- Vector Representation
- Cosine Similarity
- Content-Based Recommendation Systems

## 🎯 Project Goal

The main goal of this project was to understand how recommendation systems work and how machine learning techniques can be applied to textual data to discover similarities between movies.

## 🚀 What I Learned

Through this project, I gained practical experience in:
- Converting textual data into numerical representations.
- Applying text feature extraction techniques.
- Measuring similarity between data points using cosine similarity.
- Building a content-based movie recommendation function.
- Using Python libraries for data processing and machine learning.

---
