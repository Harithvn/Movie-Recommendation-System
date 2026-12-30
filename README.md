# Movie Recommendation System

## Project Overview

This project implements a Movie Recommendation System using the **MovieLens Latest Small Dataset**. The system recommends movies based on movie genres and user rating preferences.

Two recommendation techniques are implemented:

1. **Content-Based Filtering**
2. **Collaborative Filtering**

The project uses Python, Pandas, NumPy and Scikit-learn to explore movie data, calculate cosine similarity and generate movie recommendations.

## Dataset

**Dataset:** MovieLens Latest Small

**Source:** [GroupLens Research – MovieLens Dataset](https://grouplens.org/datasets/movielens/latest/)

The dataset contains two main files:

### Movies Dataset (`movies.csv`)
- Movie ID
- Movie title
- Movie genres

### Ratings Dataset (`ratings.csv`)
- User ID
- Movie ID
- Rating
- Timestamp

### Dataset Information

| Description | Count |
|---|---:|
| Total Movies | 9,742 |
| Total Ratings | 100,836 |
| Total Users | 610 |
| Movie Features | 3 |
| Rating Features | 4 |

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Cosine Similarity

## Project Workflow

### 1. Data Collection and Loading
- Downloaded the MovieLens dataset.
- Extracted and loaded the movies and ratings CSV files.
- Examined dataset structure, dimensions and missing values.

### 2. Exploratory Data Analysis (EDA)
- Analysed the distribution of movie ratings.
- Explored the distribution of movie genres.
- Identified the top 10 highest-rated movies with at least 50 ratings.

### 3. Content-Based Filtering

Content-based filtering recommends movies based on similarities in their genres.

Steps:
- Extracted individual movie genres.
- Used `MultiLabelBinarizer` to convert genres into numerical features.
- Generated a genre feature matrix of shape (9742, 20).
- Calculated movie-to-movie cosine similarity.
- Created a recommendation function to suggest similar movies.

**Example:** Input movie – Toy Story (1995).

Example recommendations:
- Antz (1998)
- Toy Story 2 (1999)
- Adventures of Rocky and Bullwinkle (2000)
- Emperor's New Groove (2000)
- Monsters, Inc. (2001)

These recommendations have a genre similarity score of 1.0 because their genre feature combinations match.

### 4. Collaborative Filtering

Collaborative filtering recommends movies using user rating patterns.

Steps:
- Created a user-movie rating matrix.
- Replaced missing ratings with zero for similarity calculation.
- Calculated user-to-user cosine similarity.
- Identified the five most similar users to User 1.
- Generated movie recommendations based on ratings from those similar users.

**User-Movie Matrix Shape:** (610, 9724)

**User Similarity Matrix Shape:** (610, 610)

Top five similar users to User 1:

| User ID | Similarity Score |
|---|---:|
| 266 | 0.3574 |
| 313 | 0.3516 |
| 368 | 0.3451 |
| 57 | 0.3450 |
| 91 | 0.3347 |

Example collaborative recommendations:
- Spawn (1997)
- Stripes (1981)
- Pirates of the Caribbean: The Curse of the Black Pearl
- Tremors (1990)
- Ginger Snaps (2000)

The displayed recommendations had an average rating of 5.0 among the selected similar users who rated those movies.

## Recommendation Techniques Comparison

| Feature | Content-Based Filtering | Collaborative Filtering |
|---|---|---|
| Based on | Movie genres | User ratings |
| Similarity | Movie-to-movie | User-to-user |
| Input | Movie title | User ID |
| Recommendation | Similar genre movies | Movies liked by similar users |

## Results

Both recommendation techniques were successfully implemented.

- Content-based filtering generated movie recommendations using genre similarity.
- Collaborative filtering identified similar users and recommended movies based on their ratings.
- Cosine similarity was used in both approaches.
- The project demonstrated two different ways to build movie recommendation systems.

## Limitations

- Content-based filtering uses only movie genres and does not consider plot summaries, actors or directors.
- Collaborative filtering uses only five similar users for recommendations.
- Replacing missing ratings with zero can influence user similarity calculations.
- The recommendations are based on the available MovieLens dataset.

## Future Improvements

- Include movie descriptions, actors and directors for better content-based recommendations.
- Experiment with item-based collaborative filtering.
- Improve recommendation scores using weighted ratings.
- Combine both recommendation techniques into a hybrid recommendation system.
- Develop a web application for interactive movie recommendations.

## How to Run the Project

1. Open the Google Colab notebook.
2. Download or open the project notebook.
3. Run the cells in sequential order.
4. The dataset will be downloaded automatically.
5. Explore the movie data and generate recommendations.

## Project Structure

```text
Movie_Recommendation_System/
│
├── Movie_Recommendation_System.ipynb
├── README.md
└── requirements.txt
```

## Author

**Harith V N**

## Acknowledgement

Dataset provided by [GroupLens Research](https://grouplens.org/).

This project was developed as part of the Machine Learning training program at Pynexia Tech.
