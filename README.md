# 🎬 Movie Recommendation System

A content-based Movie Recommendation System built using Python and Machine Learning. This project recommends movies similar to a movie selected by the user by analyzing similarities between movie features.

The application provides an interactive interface using Streamlit, making it easy for users to explore movie recommendations.

##  Live Demo

**Try the application here:[https://movie-recommender-system-8wyh2wkzorcflbhe6bzs58.streamlit.app/]

##  Features

- 🎥 **Movie Recommendations:** Get recommendations based on your selected movie.
- 🤖 **Content-Based Filtering:** Recommends movies by calculating similarity between movie features.
- ⚡ **Interactive Interface:** Simple and user-friendly interface built with Streamlit.
- 📊 **Similarity Matrix:** Uses a precomputed similarity matrix to find similar movies.
- 🌐 **Web Deployment:** Deployed using Streamlit Community Cloud.

##  Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Pickle
- Git & GitHub

## Project Structure

```text
Movie-Recommendation-System/
│
├── app.py
├── movies_dict.pkl
├── similarity.pkl
├── requirements.txt
└── README.md
```

## How It Works

1. The user selects a movie from the application.
2. The system retrieves the selected movie's information.
3. A precomputed similarity matrix is used to calculate similarities between movies.
4. The system identifies and displays the most similar movies as recommendations.

## Run Locally

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd Movie-Recommendation-System
```

**3. Install the required dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Streamlit application**

```bash
streamlit run app.py
```

##  Acknowledgements

Thanks to the open-source Python and Machine Learning communities for providing valuable tools and resources for developing this project.

---
