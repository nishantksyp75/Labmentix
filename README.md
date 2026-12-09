# Netflix Movies & TV Shows – Exploratory Data Analysis and Clustering

**Internship Project | Labmentix**

---

## 1. Project Overview

This project focuses on Exploratory Data Analysis (EDA) and K-Means Clustering of the Netflix Movies and TV Shows dataset.

The objective is to analyze Netflix's content catalogue, identify meaningful patterns and trends, and group similar content using machine learning techniques.

The project explores content distribution, genres, countries, directors, release years, ratings, and movie durations to understand the structure of Netflix's catalogue.

## 2. Business Problem

Netflix offers a large collection of Movies and TV Shows across different genres, countries, and release years.

Analyzing this catalogue can help identify content trends, understand the distribution of content, and discover similarities between different titles.

**Business Objective:**

To analyze Netflix's content catalogue, identify patterns and trends, and group similar Movies and TV Shows using clustering techniques. This can help improve content categorization, identify potential content gaps, and support better content acquisition and production decisions.

## 3. Dataset Description

The dataset contains information about Netflix Movies and TV Shows.

**Dataset attributes include:**

| Column | Description |
|---|---|
| show_id | Unique ID of each title |
| type | Movie or TV Show |
| title | Name of the title |
| director | Director of the title |
| cast | Actors involved |
| country | Country of production |
| date_added | Date added to Netflix |
| release_year | Original release year |
| rating | Content rating |
| duration | Movie duration or TV Show seasons |
| listed_in | Genre categories |
| description | Short description of the title |

## 4. Project Workflow

The project follows these major stages:

1. Data loading and understanding
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Data visualization
5. Feature engineering
6. K-Means clustering
7. Cluster analysis and interpretation
8. Business insights and conclusion

### Workflow Diagram

```mermaid
flowchart TD
    A[Netflix Dataset] --> B[Data Loading]
    B --> C[Data Understanding]
    C --> D[Data Cleaning]
    D --> E[Exploratory Data Analysis]
    E --> F[Data Visualization]
    F --> G[Feature Engineering]
    G --> H[Feature Scaling and Encoding]
    H --> I[K-Means Clustering]
    I --> J[Cluster Evaluation]
    J --> K[Cluster Interpretation]
    K --> L[Business Insights]
```

## 5. Data Cleaning and Preprocessing

The following preprocessing activities were performed:

- Checked dataset dimensions and data types.
- Identified missing values.
- Handled missing values in director, cast, country, and rating columns using an Unknown category.
- Converted the date_added column into datetime format.
- Removed rows with missing date_added values.
- Checked and handled duplicate records.
- Extracted numerical duration information for clustering.
- Encoded categorical variables for machine learning.

## 6. Exploratory Data Analysis (EDA)

EDA was performed to understand the Netflix content catalogue and identify important patterns.

The following visualizations were created:

### 1. Content Type by Rating

[![Content Type by Rating](images/Content%20Type%20by%20Rating.png)](images/Content%20Type%20by%20Rating.png)

### 2. Correlation Heatmap

[![Correlation Heatmap](images/Correlation%20Heatmap.png)](images/Correlation%20Heatmap.png)

### 3. Movie Duration Distribution

[![Movie Duration Distribution](images/Movie%20Duration%20Distribution.png)](images/Movie%20Duration%20Distribution.png)

### 4. Movies vs TV Shows by Release Year

[![Movies vs TV Shows by Release Year](images/moviesvs%20tvshows%20by%20release%20year.png)](images/moviesvs%20tvshows%20by%20release%20year.png)

### 5. Movies vs TV Shows

[![Movies vs TV Shows](images/Moviesvstvshows.png)](images/Moviesvstvshows.png)

### 6. Netflix Content Added by Year

[![Netflix Content Added by Year](images/netflixcontent%20added%20by%20year.png)](images/netflixcontent%20added%20by%20year.png)

### 7. Pair Plot

[![Pair Plot](images/Pair%20Plot.png)](images/Pair%20Plot.png)

### 8. Top 10 Directors on Netflix

[![Top 10 Directors on Netflix](images/Top%2010%20Directors%20on%20Netflix.png)](images/Top%2010%20Directors%20on%20Netflix.png)

### 9. Top 10 Countries Producing Netflix Content

[![Top 10 Countries Producing Netflix Content](images/top10countries%20producing%20netflix%20content.png)](images/top10countries%20producing%20netflix%20content.png)

### 10. Top 10 Genres

[![Top 10 Genres](images/top10generes.png)](images/top10generes.png)

## 7. Machine Learning – K-Means Clustering

K-Means Clustering was applied to group similar Netflix content based on selected features.

### Clustering Process

```mermaid
flowchart TD
    A[Netflix Dataset] --> B[Feature Selection]
    B --> C[Duration Feature Extraction]
    C --> D[Missing Value Handling]
    D --> E[Categorical Encoding]
    E --> F[Feature Scaling]
    F --> G[Elbow Method]
    G --> H[Silhouette Score]
    H --> I[Select Number of Clusters]
    I --> J[Apply K-Means]
    J --> K[Analyze Clusters]
```

### Clustering Steps

- Selected relevant features such as content type, release year, rating, and duration.
- Extracted numerical duration values.
- Separated movie duration and TV show seasons.
- Handled missing values.
- Applied one-hot encoding to categorical features.
- Applied feature scaling to numerical features.
- Used the Elbow Method to evaluate suitable cluster counts.
- Used Silhouette Scores to assess clustering quality.
- Applied the K-Means algorithm.
- Analyzed the resulting clusters using visualizations and summary statistics.

### Clustering Evaluation

The Elbow Method and Silhouette Score were used to help determine a suitable number of clusters.

The resulting clusters were examined to understand similarities and differences among Netflix titles.

## 8. Tools and Technologies Used

| Tool / Library | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and clustering |
| Jupyter Notebook | Interactive analysis |
| VS Code | Development environment |
| Git and GitHub | Version control and project hosting |

## 9. Business Insights and Applications

The analysis can help provide useful information about Netflix's content catalogue:

- Understand the distribution of Movies and TV Shows.
- Identify popular genres and major content-producing countries.
- Examine content addition and release-year trends.
- Understand the distribution of ratings and movie durations.
- Group similar titles using clustering techniques.
- Identify potential content gaps and support content planning.

These insights can support content categorization, catalogue analysis, and strategic content acquisition decisions.

## 10. Repository Structure

```text
Labmentix/
│
├── EDA_&_Clustering_Netflix1.ipynb
├── NETFLIX_MOVIES_AND_TV_SHOWS.csv
├── README.md
│
└── images/
    ├── Content Type by Rating.png
    ├── Correlation Heatmap.png
    ├── Movie Duration Distribution.png
    ├── moviesvs tvshows by release year.png
    ├── Moviesvstvshows.png
    ├── netflixcontent added by year.png
    ├── Pair Plot.png
    ├── Top 10 Directors on Netflix.png
    ├── top10countries producing netflix content.png
    └── top10generes.png
```

## 11. How to Run the Project

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Open `EDA_&_Clustering_Netflix1.ipynb`.
5. Make sure the dataset is available in the correct working directory.
6. Run the notebook cells sequentially.

## 12. Conclusion

This project demonstrates how Exploratory Data Analysis and K-Means Clustering can be used to understand a large entertainment content catalogue.

Through data cleaning, visualization, feature engineering, and clustering, the project explores Netflix's content distribution and identifies patterns among Movies and TV Shows.

The analysis provides a foundation for understanding content similarities, identifying potential content gaps, and supporting data-driven content planning decisions.

---

**Project:** Netflix Movies & TV Shows – EDA and Clustering  
**Organization:** Labmentix  
**Category:** Data Analytics and Machine Learning  
**Repository:** [GitHub – Labmentix](https://github.com/nishantksyp75/Labmentix)
