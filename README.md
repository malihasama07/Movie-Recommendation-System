<img width="1920" height="1080" alt="Screenshot (535)" src="https://github.com/user-attachments/assets/fd152e6b-3494-4afa-888f-321352ccc8b1" /><img width="1906" height="920" alt="Screenshot 2025-11-21 220619" src="https://github.com/user-attachments/assets/156eec1b-2b7f-49ed-b8f0-fb4a465f6262" />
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

![Home Page](screensho<img width="1920" height="1080" alt="Screenshot (536)" src="https://github.com/user-attachments/assets/b4070cc0-2735-419a-8ab5-8159248c127d" />

### User and Admin Selection

![Role Selection](screenshots/role<img width="1920" height="1080" alt="Screenshot (536)" src="https://github.com/user-attachments/assets/40f0fcfb-4d48-452c-9c95-f675c69f6d3f" />
-selection.png)

### Sign In Page

![Sign In](screenshots/<img width="1920" height="1080" alt="Screenshot (538)" src="https://github.com/user-attachments/assets/fcf7379f-585c-4b84-8be3-a6ab40f2396c" />
sign-in.png)

### Sign Up Page

![Sign Up](screenshots/si<img width="1920" height="1080" alt="Screenshot (537)" src="https://github.com/user-attachments/assets/35e0c54c-42e9-48ae-a423-e977747a1b35" />
gn-up.png)

### Admin Login Interface

![Admin Login](screenshots/<img width="1920" height="1080" alt="Screenshot (533)" src="https://github.com/user-attachments/assets/432b1480-d872-49a4-b645-b364f362b5af" />
<img width="1920" height="1080" alt="Screenshot (534)" src="https://github.com/user-attachments/assets/83bb29ff-ae7a-483d-a52f-5f87560d97a2" />
admin-login.png)

### Movie Recommendation Page

![Movie Recommendations](screenshot![Uploading Screenshot (533).png…]()
s/movie-recommendations.png)

### Movie Browsing

![Movie Browsing](screenshot<img width="1906" height="920" alt="Screenshot 2025-11-21 220619" src="https://github.com/user-attachments/assets/af52b76d-e53d-43b4-8dd0-7510d71941a4" />
s/movie-browsing.png)

### Logout Page

![Logout Page](screen<img width="1920" height="1080" alt="Screenshot (535)" src="https://github.com/user-attachments/assets/c20e25da-1398-4cad-bce8-b19c955de3be" />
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
