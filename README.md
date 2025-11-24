# Music Recommendation System (Hybrid)

## Overview

This project implements a **hybrid music recommendation system** combining:

- **Collaborative Filtering (ALS)**: Personalized recommendations based on user listening behavior.
- **Content-Based Filtering (Audio Features)**: Recommends songs similar in sound characteristics like danceability, energy, and tempo.
- **Content-Based Filtering (Tags/Genres)**: Recommends songs with similar genres or tags.
- **Popularity Fallback**: Ensures recommendations even for new users or songs.

The system is implemented in **Python**, using **pandas, NumPy, SciPy, scikit-learn, matplotlib**, and **implicit** (ALS).

---

## Dataset

We use a music dataset from [Kaggle: Million Song Dataset subset](https://www.kaggle.com/datasets/andradaolteanu/spotify-million-song-dataset):

- `interactions.csv` — User-song playcounts
- `songs.csv` — Song metadata, audio features, tags, and preview URLs

---

## Features

1. **Collaborative Filtering (ALS)**:
   - Sparse user-item matrix
   - ALS model trained on playcount
   - Personalized recommendations

2. **Content-Based Filtering**:
   - Audio features: danceability, energy, valence, tempo, etc.
   - Tag/genre similarity using cosine similarity
   - Normalized features and vectorization for performance

3. **Hybrid Recommender**:
   - Combines ALS, audio similarity, tag similarity, and popularity
   - Weighted voting system for final top-N recommendations

4. **Visualization**:
   - Radar charts for audio feature profiles
   - PCA scatter plots for feature space clustering

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/<your-username>/music-recommender.git
cd music-recommender
