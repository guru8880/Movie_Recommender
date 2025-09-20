# Movie Recommendation System (Collaborative Filtering)

Objective: Build a basic collaborative filtering-based movie recommendation system using cosine similarity.

Deliverables:
- Jupyter notebook with code
- Similarity matrix (subset heatmap)
- Recommendation examples for sample users and movies

How to run:
1. Create and activate venv:
   python -m venv venv
   venv\Scripts\activate
2. Install dependencies:
   pip install -r requirements.txt
3. Start Jupyter:
   jupyter lab
4. Open `movie_recommender.ipynb` and run cells top→bottom.

Data:
- The notebook downloads the MovieLens "ml-latest-small" dataset automatically (if internet available),
  or you may place your `ratings.csv` and `movies.csv` in a `data/` folder.
