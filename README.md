
# 🎬 Movie Recommendation System

## 📌 Project Overview

The Movie Recommendation System is a machine learning-based 
web application that helps users discover similar movies 
based on their selected movie.

The system uses content-based filtering and cosine 
similarity to generate relevant movie recommendations. 
It also integrates the TMDB API to retrieve movie posters 
and provide a visually engaging browsing experience.

The application includes user and admin authentication, 
movie searching, account registration, password recovery, 
and session-based login and logout functionality.

## ✨ Features

- Content-based movie recommendation
- Movie search and browsing
- Top 5 similar movie recommendations
- Movie posters using TMDB API
- User registration and login
- Admin registration and login
- Password hashing
- Password recovery through email
- Email verification functionality
- Session-based authentication
- Admin panel
- Logout functionality

## 🛠️ Technologies Used

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Python
- Flask
- Flask-SQLAlchemy

### Machine Learning
- Scikit-learn
- Pandas
- NumPy
- CountVectorizer
- Cosine Similarity
- Content-Based Filtering

### Database
- MySQL
- SQLAlchemy

### API and Tools
- TMDB API
- Jupyter Notebook
- VS Code
- Git and GitHub

## 🧠 How the Recommendation System Works

1. Movie information is collected from the TMDB dataset.
2. Relevant movie information is processed into textual features.
3. CountVectorizer converts the textual features into numerical vectors.
4. Cosine similarity calculates the similarity between movies.
5. The processed movie data and similarity matrix are saved as pickle files.
6. The user selects a movie.
7. The system retrieves five similar movies.
8. Movie posters are fetched using the TMDB API.

## 📊 Dataset

The project uses the TMDB 5000 Movie Dataset.

Dataset files:

- tmdb_5000_movies.csv
- tmdb_5000_credits.csv

Dataset source:
https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata

## 📸 Application Screenshots

### Home Page

![Home Page](screen<img width="1920" height="1080" alt="Screenshot (532)" src="https://github.com/user-attachments/assets/d5c561d8-fdfb-40ff-9176-37e73153f589" />
shots/home.png)

### User and Admin Selection

![Role Selection](screen<img width="1920" height="1080" alt="Screenshot (536)" src="https://github.com/user-attachments/assets/7a647080-9d1f-4000-b8c5-72343c66ce5f" />
shots/role-selection.png)

### Sign In Page

![Sign In](scre<img width="1920" height="1080" alt="Screenshot (538)" src="https://github.com/user-attachments/assets/d0b88fe6-e605-4665-9ade-4d54493f1697" />
enshots/sign-in.png)

### Sign Up Page

![Sign Up](screen<img width="1920" height="1080" alt="Screenshot (537)" src="https://github.com/user-attachments/assets/bb385a84-c0ee-4658-b90f-3d70c6837122" />
shots/sign-up.png)

### Admin Login Interface

![Admin Login](scree<img width="1920" height="1080" alt="Screenshot (534)" src="https://github.com/user-attachments/assets/376a10ad-23ba-4730-a1f6-124a3ca0b4d4" />
nshots/admin-login.png)

### Movie Recommendation Page

![Movie Recommendations](scree<img width="1920" height="1080" alt="Screenshot (533)" src="https://github.com/user-attachments/assets/a2ad6bb8-a7d1-4084-99c8-080bf128777f" />
nshots/movie-recommendations.png)

### Movie Browsing

![Movie Browsing](screen<img width="1906" height="920" alt="Screenshot 2025-11-21 220619" src="https://github.com/user-attachments/assets/a1629c8d-5de5-43d8-b614-41e92394b106" />
shots/movie-browsing.png)

### Logout Page

![Logout Page](screen<img width="1920" height="1080" alt="Screenshot (535)" src="https://github.com/user-attachments/assets/edb4e8ff-5af4-44b9-8f46-393452fd596a" />
shots/logout.png)

## 📂 Project Structure

```text
Movie-Recommendation-System/
│
├── app.py
├── requirements.txt
├── Movie_data.ipynb
├── README.md
│
├── model/
│   ├── movie_list.pkl
│   ├── similarity.pkl
│   ├── tmdb_5000_movies.csv
│   └── tmdb_5000_credits.csv
│
├── templates/
│   ├── Home.html
│   ├── Login.html
│   ├── Logout.html
│   ├── Movie_Recommendations.html
│   └── admin_panel.html
│
└── screenshots/
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/malihasama07/Movie-Recommendation-System.git
```

### 2. Navigate to the project directory

```bash
cd Movie-Recommendation-System
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment (Windows)

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure the application

- Create and configure the MySQL database.
- Configure database credentials and the Flask secret key.
- Configure the TMDB API key.
- Configure email credentials for password recovery.
- Ensure the model files are available inside the model folder.

### 7. Run the application

```bash
python app.py
```

Open the following address in your browser:

http://127.0.0.1:5000

## 🔮 Future Improvements

- User rating-based recommendations
- Genre-based movie filtering
- Hybrid recommendation system
- Personalised watchlists
- Improved admin dashboard
- Cloud deployment
- Enhanced security and authentication

## 👩‍💻 Developer

**Maliha Ahmed Sama**

GitHub: https://github.com/malihasama07

## 🙏 Acknowledgements

- The Movie Database (TMDB)
- Kaggle
- Scikit-learn
- Flask
