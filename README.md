This project is a Content-Based Movie Recommendation System built using Python and Machine Learning techniques.
The system recommends movies similar to a selected movie based on features such as:

Movie Overview
Genres
Keywords
Cast

The recommendation process uses text vectorization and cosine similarity to find similar movies.

📂 Dataset

Dataset Used: TMDB 5000 Movie Dataset

Files:

tmdb_5000_movies.csv
tmdb_5000_credits.csv

Dataset Source: Kaggle

🎯 Project Objective

To build a movie recommendation engine that suggests top similar movies using content-based filtering techniques.

🛠 Technologies Used
Python
Pandas
NumPy
Scikit-learn
NLTK
Jupyter Notebook
⚙️ Project Workflow
1. Data Cleaning
Removed null values
Selected important columns
Combined:
overview
genres
keywords
cast

into a single tags column.

2. Text Preprocessing
Converted text to lowercase
Removed unnecessary symbols
Split words into tokens
3. Vectorization

Used:

CountVectorizer

to convert text data into vectors.

4. Similarity Calculation

Used:

Cosine Similarity

to calculate similarity between movies.

cos(θ)=
∥A∥∥B∥
A⋅B
	​


5. Recommendation Function

Created a function:

recommend(movie_name)

This function returns the top 5 similar movies.

▶️ Example Output

Input:

recommend('Avatar')

Output:

Guardians of the Galaxy
John Carter
Star Trek
Aliens
Titan A.E.
📦 Required Libraries

Install required libraries using:

pip install pandas numpy scikit-learn nltk
