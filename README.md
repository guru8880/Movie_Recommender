# Movie Recommendation System
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0%3a141e30%2c100%3a243b55&height=230&section=header&text=Movie+Recommender&fontSize=38&fontColor=ffffff&fontAlignY=35&desc=Recommendations+%7c+Similarity+%7c+Cinema+Analytics&descSize=16&descAlignY=55&animation=fadeIn" alt="Movie Recommender project banner" width="100%" />
</p>

<p align="center"><em>Project-themed banner generated from an internet-hosted image service for a cleaner GitHub presentation.</em></p>

A collaborative-filtering project that recommends movies from MovieLens user ratings using cosine similarity.

## Overview

The notebook creates user–item and item–user rating matrices, measures similarity between movies and users, and generates personalized recommendations while excluding titles a user has already rated.

MovieLens `ml-latest-small` is downloaded automatically on the first run.

## Recommendation Pipeline

```mermaid
flowchart LR
    A[MovieLens ratings] --> B[User-item matrix]
    B --> C[Cosine similarity]
    C --> D[Score unseen movies]
    D --> E[Top-N recommendations]
```

## Features

- automatic MovieLens download and extraction
- data-quality and popularity analysis
- item–item cosine similarity
- user–user similarity exploration
- personalized top-N recommendations
- similarity heatmap for popular movies
- CSV export of sample results

The saved notebook builds a matrix for 610 users and 9,724 movies.

## Outputs

- `output/similarity_top_movies.csv`
- `output/recommend_for_user_1.csv`
- similarity and rating-distribution plots

## Tech Stack

- Python
- Pandas and NumPy
- scikit-learn
- Matplotlib and Seaborn
- JupyterLab

## Project Structure

```text
.
|-- movie_recommender.ipynb
|-- requirements.txt
|-- .gitignore
`-- README.md
```

The notebook creates `data/` and `output/` during execution.

## Installation and Usage

```bash
git clone https://github.com/guru8880/Movie_Recommender.git
cd Movie_Recommender
python -m venv venv
```

```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

```bash
pip install -r requirements.txt
jupyter lab
```

Open `movie_recommender.ipynb` and run all cells. The first run requires internet access unless MovieLens data already exists under `data/ml-latest-small/`.

## Limitations

- New users and movies suffer from the cold-start problem.
- Raw cosine similarity does not model changing preferences or context.
- The notebook demonstrates offline recommendations and does not include online evaluation.

## Future Improvements

- add precision@K, recall@K, and ranking evaluation
- compare matrix factorization and content-based methods
- introduce popularity-aware fallback recommendations
- serve recommendations through an API or web interface
