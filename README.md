# 🎬 Movie Recommender System

A content-based Movie Recommender System built using Python and Machine Learning. It recommends movies similar to the movie selected by the user.

## 🚀 Features

- Search and select a movie.
- Get 5 similar movie recommendations.
- Display movie posters using the TMDB API.
- Content-based filtering using Cosine Similarity.
- Interactive web interface built with Streamlit.

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Streamlit
- TMDB API
- Pickle
- Git & Git LFS

## 📂 Project Files

- `app.py` – Main Streamlit application.
- `movies.pkl` – Movie dataset.
- `movie_dict.pkl` – Processed movie data.
- `similarity.pkl` – Similarity matrix used for recommendations.
- `requirements.txt` – Required Python libraries.

## ⚙️ Installation & Setup

1. Clone the repository:

   

2. Open the project folder:

   ```bash
   cd YOUR_REPOSITORY_NAME
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.streamlit` folder and add a `secrets.toml` file inside it.

5. Add your TMDB API key to `secrets.toml`:

   ```toml
   TMDB_API_KEY = "YOUR_TMDB_API_KEY"
   ```

6. Run the application:

   ```bash
   streamlit run app.py
   ```

🧠 How It Works

The system uses content-based filtering to recommend movies based on similarities between movie features. Cosine Similarity is used to calculate how similar movies are to one another. The application then displays the top 5 recommendations along with their posters.

🔑 API Configuration

This project uses the TMDB API to fetch movie posters. You need your own TMDB API key to run the application.

## 👩‍💻 Author

Created as a Machine Learning project using Python and Streamlit.
