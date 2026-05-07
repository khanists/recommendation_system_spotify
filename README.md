# SpotYourVibe 🎵  
AI-Powered Music Recommendation System

## 📌 Project Overview
SpotYourVibe is a music recommendation system built using machine learning techniques to provide personalized song recommendations based on user listening behavior.

This application combines multiple recommendation approaches:
- Collaborative Filtering using ALS (Alternating Least Squares)
- Content-Based Filtering (CBF)
- Popularity-Based Recommendation for cold-start users

The app is developed with Streamlit and integrates Spotify and iTunes APIs to enhance the user experience with album artwork and audio feature analysis.

---

## 🎯 Objectives
- Provide personalized music recommendations
- Handle cold-start users using hybrid recommendation techniques
- Analyze user audio preferences based on Spotify audio features

---

## ⚙️ Features
- 🎧 Personalized song recommendations
- 🤖 ALS collaborative filtering model
- 🎼 Content-based recommendation using audio features
- 🔥 Popularity-based recommendation fallback
- 🖼 Album artwork integration
- 📊 Audio profile visualization
- 🎨 Interactive and responsive UI

---

## 🧠 Recommendation Methods

### 1. Collaborative Filtering (ALS)
Used for users with at least 5 song interactions.

The model utilizes:
- implicit feedback
- user-item interaction matrix
- Alternating Least Squares (ALS)

Library:
- `implicit`

---

### 2. Content-Based Filtering (CBF)
Used for users with limited interaction history.

Recommendation is generated using:
- cosine similarity
- Spotify audio features

Audio features used:
- danceability
- energy
- acousticness
- valence
- speechiness
- instrumentalness

---

### 3. Popularity-Based Recommendation
Used for completely new users with no interaction history.

Recommendations are generated based on:
- unique listener counts
- song popularity ranking

---

## 🛠 Technologies Used

### Programming Language
- Python

### Libraries & Frameworks
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- SciPy
- implicit
- Spotipy
- Requests

### APIs
- Spotify API
- iTunes Search API

---

## 📂 Project Structure

```bash
project/
│
├── app.py
├── recommendation_model/
│   ├── als_model.npz
│   ├── artifacts.pkl
│   ├── train_matrix.npz
│   ├── df_cold.csv
│   └── user_interaction_count.csv
│
└── .streamlit/
    └── secrets.toml
link streamlit : https://recommendationssystemspotify-01.streamlit.app/
