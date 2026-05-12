# Movie Recommendation System

## Synent Technologies Internship - Task 9

---

# Project Overview

This project builds a Movie Recommendation System using content-based filtering and cosine similarity.

The objective of this project is to recommend movies similar to a selected movie based on:

- Genres
- Keywords
- Movie overview

The project demonstrates practical Artificial Intelligence (AI), Natural Language Processing (NLP), and recommendation system development skills.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

# Dataset Information

Dataset Used:
TMDB 5000 Movies Dataset

The dataset contains:

- Movie titles
- Genres
- Keywords
- Movie overviews
- Additional movie metadata

---

# Features and Analysis Performed

## Data Cleaning

- Selected important columns
- Checked missing values
- Removed duplicate records

## Feature Engineering

- Combined movie genres, keywords, and overview text

## NLP Processing

- Text preprocessing
- Text vectorization using CountVectorizer

## Recommendation System

- Cosine similarity calculation
- Similarity matrix generation
- Movie recommendation function

## Recommendation Testing

- Recommended movies for:
  - Avatar
  - Batman Begins
  - Titanic

## Search Functionality

- Movie search using partial text matching

## Recommendation Analysis

- Similarity analysis
- Feature vector analysis

---

# Visualizations and Outputs Included

- Similarity matrix analysis
- Feature vector analysis
- Movie recommendation outputs
- Search results

---

# Recommendation Technique Used

## Content-Based Filtering

Content-based filtering recommends movies based on similarities between movie features.

In this project:

- Movie genres
- Keywords
- Overview descriptions

were used to identify similar movies.

---

# NLP Technique Used

## CountVectorizer

CountVectorizer converts textual movie information into numerical feature vectors.

This allows Machine Learning algorithms to calculate similarity between movies.

---

# Similarity Technique Used

## Cosine Similarity

Cosine similarity measures how similar two movies are based on their feature vectors.

Higher cosine similarity values indicate more similar movies.

---

# Key Insights

1. Recommendation systems improve user experience.

2. Content-based filtering recommends movies with similar features.

3. Cosine similarity helps measure movie similarity effectively.

4. NLP techniques help process movie descriptions and metadata.

5. Recommendation systems are widely used in streaming platforms.

6. Personalized recommendations improve user engagement.

---

# Files Included

```text
Task-9-Movie-Recommendation-System/
│
├── task9.ipynb
├── tmdb_5000_movies.csv
├── README.md
```

---

# How to Run the Project

## Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Open Jupyter Notebook

```bash
jupyter notebook
```

## Run the Notebook

Open:

```text
task9.ipynb
```

Run all cells sequentially.

---

# Example Recommendation

Example:

```python
recommend_movies("Avatar")
```

The system recommends similar movies based on content similarity.

---

# Conclusion

This project successfully implemented a Movie Recommendation System using content-based filtering and cosine similarity.

The project demonstrated practical skills in:

- Artificial Intelligence
- Recommendation systems
- NLP
- Feature engineering
- Similarity analysis

---

# Author

Motati Madhu Sudhan Reddy

Synent Technologies Data Science Internship
