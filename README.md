# Movie Recommender System

A content-based movie recommendation engine that suggests movies similar to a given movie title using TF-IDF vectorization and cosine similarity.

## Project Overview

This project implements a recommendation system using the TMDB 5000 Movies dataset. It analyzes movie metadata including genres, keywords, cast, crew, and plot overviews to find and recommend similar movies to users.

## Dataset

The project uses two CSV files from The Movie Database (TMDB):
- **tmdb_5000_movies.csv** - Contains movie information (id, title, overview, genres, keywords, etc.)
- **tmdb_5000_credits.csv** - Contains cast and crew information for each movie

## How It Works

### 1. Data Loading & Merging
- Loads movies and credits data from CSV files
- Merges datasets on movie title to combine all relevant information

### 2. Feature Extraction
- **Genres** - Movie genres parsed from JSON format
- **Keywords** - Plot keywords extracted from JSON
- **Cast** - Top 5 cast members
- **Crew** - Directors extracted from crew data
- **Overview** - Text summary of the plot

### 3. Tag Creation & Weighting
Features are combined into a single "tags" field with different weights:
- Overview: 2x weight
- Genres: 3x weight
- Keywords: 2x weight
- Cast: 3x weight
- Crew: 4x weight

### 4. Text Processing
- Text stemming using Porter Stemmer for normalization
- Removes extra spaces from text

### 5. Vectorization
- TF-IDF (Term Frequency-Inverse Document Frequency) vectorization
- Max 5000 features extracted
- English stop words removed
- Unigrams and bigrams (1-2 word combinations) included

### 6. Similarity Calculation
- Calculates cosine similarity between all movies
- Creates similarity matrix for fast recommendation lookup

### 7. Recommendation
- Given a movie title, finds and returns the 5 most similar movies based on the similarity score

## Files in This Project

- **project.ipynb** - Main Jupyter notebook with the complete pipeline
- **tmdb_5000_movies.csv** - Movies dataset
- **tmdb_5000_credits.csv** - Credits dataset
- **movie_list.pkl** - Pickled list of processed movies
- **similarity.pkl** - Pickled similarity matrix

## Requirements

```
numpy
pandas
scikit-learn
nltk
```

## Usage

To get recommendations for a movie:

```python
recommend('Movie Title')
```

Example:
```python
recommend('Batman')
```

This will output the 5 most similar movies to Batman.

## Key Technologies

- **Python 3** - Programming language
- **Pandas** - Data manipulation and analysis
- **scikit-learn** - Machine learning library for TF-IDF and similarity calculations
- **NLTK** - Natural Language Toolkit for text stemming
- **Jupyter Notebook** - Interactive development environment

## Algorithm

The system uses a **content-based filtering** approach:
1. Extracts content features from each movie
2. Vectorizes text using TF-IDF
3. Computes similarity scores between movies
4. Returns movies with highest similarity scores

This approach doesn't require user ratings and works well for new movies in the dataset.

## Future Enhancements

- Incorporate collaborative filtering with user ratings
- Add user preference learning
- Build a web interface for the recommender
- Implement hybrid recommendation approaches
- Add movie popularity and rating scores as features
