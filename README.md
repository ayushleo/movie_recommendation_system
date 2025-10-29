# 🎬 Movie Recommendation System (Content-Based Filtering)

A Machine Learning project that recommends movies similar to a given movie using **Natural Language Processing (NLP)** and **Cosine Similarity**.  
This project analyzes movie overviews and genres to compute similarity scores and provide personalized recommendations.

---

## 🧠 Project Overview

This project builds a **content-based recommendation engine** that suggests movies based on their descriptions and genres.  
By combining text features (overview + genre) and transforming them into numerical vectors, we calculate similarity between movies using cosine similarity.

---

## 🧰 Tools & Technologies

- **Python 3**
- **pandas**, **numpy**
- **scikit-learn**
- **CountVectorizer**
- **Cosine Similarity**
- **pickle**

---

## 📂 Dataset

The dataset (`dataset.csv`) contains:
| Column | Description |
|---------|-------------|
| id | Unique movie ID |
| title | Movie title |
| overview | Short movie description |
| genre | List of genres |

---

## ⚙️ Steps Performed

1. **Data Loading & Cleaning**
   - Loaded dataset using pandas.
   - Checked missing values and data types.

2. **Feature Selection**
   - Selected useful columns: `id`, `title`, `overview`, `genre`.

3. **Feature Engineering**
   - Created a new column `tags` = `overview` + `genre`.

4. **Text Vectorization**
   - Used `CountVectorizer(max_features=10000, stop_words='english')` to convert text into vectors.

5. **Similarity Computation**
   - Calculated pairwise cosine similarity between all movies.

6. **Recommendation Function**
   - Created a `recommend(movie_name)` function to return top 5 similar movies.

7. **Model Saving**
   - Saved preprocessed data and similarity matrix using `pickle` for deployment.


