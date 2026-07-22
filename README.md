# TMDB Movie Recommendation System

This project is a movie recommendation web app that combines a Streamlit frontend with a FastAPI backend. It searches movies through the TMDB API, displays movie details, and provides recommendations using TF-IDF similarity on a local movie dataset.

## Features

- Search movies by title using TMDB
- View movie posters and details
- Explore recommended movies based on similarity
- Modern web UI built with Streamlit
- API backend built with FastAPI

## Project Structure

- app.py - Streamlit frontend UI
- main.py - FastAPI backend and recommendation logic
- requirements.txt - Python dependencies
- df.pkl, indices.pkl, tfidf.pkl, tfidf_matrix.pkl - Local recommendation model data
- .env - Environment variables (not committed)

## Requirements

- Python 3.10+
- TMDB API key

## Setup

1. Create and activate a virtual environment (optional but recommended):

   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Create a .env file in the project root with your TMDB API key:

   ```env
   TMDB_API_KEY=your_tmdb_api_key_here
   ```

## Running the App

### Start the backend API

```bash
uvicorn main:app --reload
```

The API will be available at:

- http://127.0.0.1:8000
- Swagger docs: http://127.0.0.1:8000/docs

### Start the Streamlit frontend

In a separate terminal:

```bash
streamlit run app.py
```

Then open the local Streamlit URL shown in the terminal.

## Notes

- The app depends on the local pickle files for recommendation generation.
- If you do not have a valid TMDB API key, the app will not run correctly.
- If the backend cannot connect to TMDB, the search and details features may fail.

## License

This project is for educational and personal use.
