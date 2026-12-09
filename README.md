# Netflix Movies and TV Shows – EDA & Clustering

## Project Overview
This project focuses on analyzing the Netflix Movies and TV Shows dataset using Exploratory Data Analysis (EDA) and Unsupervised Machine Learning concepts.

The objective is to explore Netflix's content library, identify meaningful patterns, understand relationships between different variables, and group content based on selected characteristics.

## Business Objective
The main business objective is to understand the composition and distribution of Netflix's content library.

The analysis aims to help identify:
- The distribution of Movies and TV Shows.
- Popular genres and content-producing countries.
- Trends in content addition and release years.
- Content ratings and duration patterns.
- Similarities and patterns among titles through clustering.

These insights can support content portfolio analysis and help inform future content acquisition and production decisions.

## Dataset Description
The dataset contains information about Netflix Movies and TV Shows, including:

- `show_id`
- `type`
- `title`
- `director`
- `cast`
- `country`
- `date_added`
- `release_year`
- `rating`
- `duration`
- `listed_in`
- `description`

## Project Workflow

### 1. Data Understanding
- Loaded the dataset.
- Examined rows, columns, and data types.
- Checked duplicate and missing values.

### 2. Data Cleaning and Preprocessing
- Handled missing values.
- Checked duplicate records.
- Converted the date column into datetime format.
- Prepared the dataset for analysis.

### 3. Exploratory Data Analysis
Created visualizations to understand:
- Movies vs TV Shows distribution.
- Popular genres.
- Content-producing countries.
- Content addition trends.
- Release-year patterns.
- Top directors.
- Movie duration distribution.
- Content ratings.
- Correlation between numerical variables.
- Relationships between variables using a pair plot.

### 4. Clustering
The project also explores Unsupervised Machine Learning using K-Means clustering concepts, including feature selection, preprocessing, scaling, and cluster evaluation.

## Technologies and Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

## Key Learnings
- Understanding and cleaning real-world datasets.
- Performing exploratory data analysis.
- Creating meaningful data visualizations.
- Understanding relationships between variables.
- Learning feature engineering and preprocessing for clustering.
- Understanding the application of Unsupervised Machine Learning.

## Repository Contents
- `EDA_&_Clustering_Netflix1.ipynb` – Project notebook.
- `NETFLIX_MOVIES_AND_TV_SHOWS.csv` – Dataset file (check the exact filename in the repository).

## How to Run the Project
1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook in Jupyter Notebook or Visual Studio Code.
4. Make sure the dataset is available at the path used in the notebook.
5. Run the notebook cells in sequence.

## Conclusion
This project provides an overview of Netflix's content library through data cleaning, exploratory analysis, visualization, and clustering concepts. The analysis helps identify patterns in content type, genres, countries, ratings, release years, and duration, which can contribute to better understanding of Netflix's content portfolio.
