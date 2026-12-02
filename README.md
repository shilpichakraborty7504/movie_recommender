# Movie Recommender System

A content-based movie recommender built with Streamlit. Pick a movie and get 5 similar movies, each with its poster fetched from the TMDB API.

## Features
- Searchable dropdown of movies
- Top 5 similar movie recommendations
- Posters fetched live from TMDB (cached for speed)
- Placeholder image when a poster is unavailable

## How it works
1. Movie data is processed with scikit-learn to build a similarity matrix (`similarity.pkl`).
2. When you pick a movie, the app finds the 5 most similar ones.
3. For each result, the app calls the TMDB API to get the poster.

## Project structure
```
movie-recommender/
├── app.py             # Streamlit app
├── movie.pkl          # Movie data
├── similarity.pkl     # Similarity matrix
├── requirements.txt   # Python dependencies
└── README.md
```

## Setup

1. Clone the repo:
   ```
   git clone https://github.com/https://github.com/shilpichakraborty7504/movie_recommender.git/movie-recommender.git
   cd movie-recommender
   ```
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Get a free API key from [TMDB](https://www.themoviedb.org/settings/api).
4. Create `.streamlit/secrets.toml` and add your key:
   ```
   TMDB_API_KEY = "your_api_key_here"
   ```
5. Run the app:
   ```
   streamlit run app.py
   ```

## Tech stack
- Python
- Streamlit
- Pandas, NumPy
- scikit-learn
- TMDB API

## Credits
Movie data and posters provided by [The Movie Database (TMDB)](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.
