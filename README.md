# Netflix Movies & TV Shows – Exploratory Data Analysis and K-Means Clustering

**Internship Project | Labmentix**  
**Domain:** Data Analytics & Machine Learning

---

## 1. Project Overview

This project focuses on Exploratory Data Analysis (EDA) and K-Means Clustering of the Netflix Movies and TV Shows dataset.

The purpose is to explore Netflix's content catalogue, understand patterns in Movies and TV Shows, identify trends across genres and countries, and group similar content using machine learning techniques.

The project involves data cleaning, preprocessing, statistical analysis, data visualization, feature engineering, and unsupervised machine learning.

## 2. Business Problem

Netflix provides a large catalogue of Movies and TV Shows across multiple genres, countries, release years, and content ratings.

Understanding the structure of this catalogue can help identify content distribution patterns, trends, and similarities between different titles.

**Business Objective:**

To analyze Netflix's content catalogue, identify meaningful patterns and trends, and group similar Movies and TV Shows using clustering techniques. These insights can support better content categorization, identify potential content gaps, and assist content acquisition and production decisions.

## 3. Dataset Description

The dataset contains information about Netflix Movies and TV Shows.

**Important dataset attributes:**

| Column | Description |
|---|---|
| show_id | Unique identifier for each title |
| type | Movie or TV Show |
| title | Name of the content |
| director | Director of the title |
| cast | Actors involved |
| country | Country of production |
| date_added | Date the content was added to Netflix |
| release_year | Original release year |
| rating | Content maturity rating |
| duration | Movie duration or number of TV Show seasons |
| listed_in | Genre categories |
| description | Short description of the title |

## 4. Project Workflow

The project follows a structured data analytics workflow:

1. Dataset loading and inspection
2. Data understanding and quality assessment
3. Data cleaning and preprocessing
4. Exploratory Data Analysis
5. Data visualization
6. Feature engineering
7. Categorical encoding and feature scaling
8. K-Means clustering
9. Cluster evaluation and interpretation
10. Business insights and conclusion

### Overall Project Workflow

```mermaid
flowchart TD
    A[Netflix Dataset] --> B[Data Loading]
    B --> C[Data Understanding]
    C --> D[Data Cleaning]
    D --> E[Exploratory Data Analysis]
    E --> F[Data Visualization]
    F --> G[Feature Engineering]
    G --> H[Encoding and Scaling]
    H --> I[K-Means Clustering]
    I --> J[Cluster Evaluation]
    J --> K[Cluster Interpretation]
    K --> L[Business Insights]
```

## 5. Data Cleaning and Preprocessing

Data preprocessing was performed to improve data quality and prepare the dataset for analysis.

The following activities were carried out:

- Inspected dataset dimensions, columns, and data types.
- Identified missing values in important columns.
- Handled missing values in director, cast, country, and rating using the value `Unknown`.
- Converted the `date_added` column into datetime format.
- Removed records with missing date_added values.
- Checked for duplicate records.
- Extracted numerical duration information from the duration column.
- Separated Movie duration in minutes and TV Show duration in seasons for clustering.

These steps helped prepare a consistent dataset for EDA and machine learning.

## 6. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to understand the characteristics of Netflix's content catalogue and identify patterns across different variables.

A total of 10 visualizations were created.

### 6.1 Content Type by Rating

![Content Type by Rating](images/Content%20Type%20by%20Rating.png)

**Description:**

This chart examines the distribution of content ratings across Movies and TV Shows.

**Purpose:**
- Compare the rating distribution of Movies and TV Shows.
- Understand how content ratings vary by content type.
- Examine the maturity-rating composition of Netflix's catalogue.

**Business Relevance:**

Understanding rating distribution can help analyze the types of audiences targeted by the content catalogue and support content categorization.

### 6.2 Correlation Heatmap

![Correlation Heatmap](images/Correlation%20Heatmap.png)

**Description:**

The correlation heatmap displays the relationships between numerical variables used in the Movie analysis.

**Purpose:**
- Examine correlations between numerical features.
- Understand the relationship between release year and movie duration.
- Identify whether numerical variables show strong or weak linear relationships.

**Business Relevance:**

Correlation analysis helps understand relationships between content attributes and supports better feature selection for further analysis.

### 6.3 Movie Duration Distribution

![Movie Duration Distribution](images/Movie%20Duration%20Distribution.png)

**Description:**

This histogram represents the distribution of Movie durations in minutes.

**Purpose:**
- Examine the spread of Movie durations.
- Identify commonly occurring duration ranges.
- Understand the variation in the length of Movies available on Netflix.

**Business Relevance:**

Movie duration analysis can help understand content-length preferences and support catalogue-level content planning.

### 6.4 Movies vs TV Shows by Release Year

![Movies vs TV Shows by Release Year](images/moviesvs%20tvshows%20by%20release%20year.png)

**Description:**

This visualization compares the release-year distribution of Movies and TV Shows.

**Purpose:**
- Compare Movies and TV Shows across different release years.
- Examine how the content catalogue is distributed over time.
- Identify changes in the release-year patterns of both content types.

**Business Relevance:**

Understanding release-year patterns can help analyze the age and composition of the content catalogue.

### 6.5 Movies vs TV Shows Distribution

![Movies vs TV Shows](images/Moviesvstvshows.png)

**Description:**

This chart compares the overall number of Movies and TV Shows in the Netflix dataset.

**Purpose:**
- Understand the distribution of the two major content categories.
- Compare the number of Movies with the number of TV Shows.
- Identify the dominant content type in the dataset.

**Business Relevance:**

This analysis provides an overview of Netflix's catalogue composition and helps understand the balance between Movies and TV Shows.

### 6.6 Netflix Content Added by Year

![Netflix Content Added by Year](images/netflixcontent%20added%20by%20year.png)

**Description:**

This line chart examines the amount of Netflix content added to the platform over different years.

**Purpose:**
- Analyze the yearly pattern of content additions.
- Observe changes in the volume of content added over time.
- Understand how Netflix's catalogue has expanded.

**Business Relevance:**

Content addition trends can help evaluate catalogue expansion and understand changes in content availability over time.

### 6.7 Pair Plot

![Pair Plot](images/Pair%20Plot.png)

**Description:**

The pair plot visualizes pairwise relationships and distributions of numerical Movie features, including release year and duration.

**Purpose:**
- Examine relationships between numerical variables.
- Observe the distribution of individual features.
- Identify visible patterns and potential groupings in the data.

**Business Relevance:**

Pairwise analysis helps understand relationships between content attributes and provides an initial visual perspective before applying clustering techniques.

### 6.8 Top 10 Directors on Netflix

![Top 10 Directors on Netflix](images/Top%2010%20Directors%20on%20Netflix.png)

**Description:**

This horizontal bar chart displays the top 10 directors based on their representation in the Netflix dataset.

**Purpose:**
- Identify directors with the highest number of titles.
- Compare the representation of different directors.
- Understand the distribution of director contributions in the catalogue.

**Business Relevance:**

Director-level analysis can help understand the composition of Netflix's content catalogue and identify frequently represented creative contributors.

### 6.9 Top 10 Countries Producing Netflix Content

![Top 10 Countries Producing Netflix Content](images/top10countries%20producing%20netflix%20content.png)

**Description:**

This visualization displays the top 10 countries based on their representation in Netflix's content catalogue.

**Purpose:**
- Identify major content-producing countries.
- Compare country-wise content representation.
- Understand the geographical diversity of the catalogue.

**Business Relevance:**

Country-level analysis can help understand the geographical distribution of content and support international catalogue analysis.

### 6.10 Top 10 Genres

![Top 10 Genres](images/top10generes.png)

**Description:**

This bar chart represents the top 10 genres appearing in Netflix's content catalogue.

**Purpose:**
- Identify frequently represented genres.
- Compare the representation of different genre categories.
- Understand the variety and composition of Netflix content.

**Business Relevance:**

Genre analysis can help understand catalogue composition, identify heavily represented categories, and investigate potential content gaps.

## 7. Machine Learning – K-Means Clustering

After completing EDA, K-Means Clustering was applied to group similar Netflix content based on selected features.

K-Means is an unsupervised machine learning algorithm that partitions observations into clusters based on feature similarity.

### 7.1 Clustering Workflow

```mermaid
flowchart TD
    A[Netflix Dataset] --> B[Feature Selection]
    B --> C[Duration Extraction]
    C --> D[Missing Value Handling]
    D --> E[Categorical Encoding]
    E --> F[Feature Scaling]
    F --> G[Elbow Method]
    G --> H[Silhouette Score]
    H --> I[Select Cluster Count]
    I --> J[Apply K-Means]
    J --> K[Cluster Evaluation]
    K --> L[Cluster Interpretation]
```

### 7.2 Feature Selection

The following attributes were selected for clustering:

- Content type
- Release year
- Rating
- Duration

Duration was processed separately for Movies and TV Shows because Movies use minutes while TV Shows use seasons.

### 7.3 Feature Engineering and Preprocessing

The following activities were performed:

- Extracted numerical duration values.
- Created separate features for Movie duration and TV Show seasons.
- Handled missing values.
- Applied one-hot encoding to categorical variables.
- Scaled numerical features using StandardScaler.
- Prepared the final feature matrix for K-Means.

### 7.4 Determining the Number of Clusters

Two evaluation techniques were used:

**Elbow Method**

The Elbow Method examines the Within-Cluster Sum of Squares (WCSS) for different values of K. It helps identify a suitable cluster count by observing where the reduction in WCSS begins to slow down.

**Silhouette Score**

The Silhouette Score evaluates how well observations fit within their assigned clusters compared with other clusters. Higher scores generally indicate better-separated clusters.

### 7.5 Applying K-Means

After evaluating the candidate cluster counts, K-Means was applied to the prepared feature matrix.

The resulting cluster labels were analyzed to understand similarities and differences among content groups.

### 7.6 Cluster Analysis

Cluster analysis included:

- Counting the number of titles in each cluster.
- Visualizing clusters using Principal Component Analysis (PCA).
- Comparing content types across clusters.
- Examining rating distributions across clusters.
- Reviewing cluster-level feature summaries.

The clusters provide an exploratory grouping of Netflix titles based on the selected features. They should not be interpreted as official Netflix content categories.

## 8. Tools and Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and clustering |
| Jupyter Notebook | Interactive analysis |
| VS Code | Development environment |
| Git | Version control |
| GitHub | Project hosting and documentation |

## 9. Business Insights and Applications

The analysis provides a foundation for understanding Netflix's content catalogue.

Potential business applications include:

- **Catalogue composition:** Understand the distribution of Movies and TV Shows.
- **Content ratings:** Examine how maturity ratings are distributed across content types.
- **Genre analysis:** Identify heavily represented genres and investigate potential content gaps.
- **Geographical analysis:** Understand the contribution of different countries to the catalogue.
- **Content trends:** Examine release-year patterns and yearly content additions.
- **Director analysis:** Understand the representation of directors in the catalogue.
- **Content grouping:** Use clustering to explore similarities between titles.
- **Content planning:** Use the findings as supporting information for catalogue management and content acquisition decisions.

## 10. Repository Structure

```text
Labmentix/
│
├── EDA_&_Clustering_Netflix1.ipynb
├── README.md
├── NETFLIX_MOVIES_AND_TV_SHOWS.csv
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

Follow these steps to run the notebook locally:

**Step 1:** Clone or download the repository.

**Step 2:** Open the project folder in VS Code.

**Step 3:** Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**Step 4:** Open the notebook:

`EDA_&_Clustering_Netflix1.ipynb`

**Step 5:** Ensure the Netflix dataset is available in the notebook's working directory.

**Step 6:** Run the notebook cells sequentially.

## 12. Conclusion

This project demonstrates the application of Exploratory Data Analysis and K-Means Clustering to a real-world entertainment dataset.

Through data cleaning, preprocessing, visualization, feature engineering, and machine learning, the project explores different characteristics of Netflix's content catalogue.

The EDA visualizations provide insights into content types, ratings, genres, countries, directors, release years, and movie durations. K-Means clustering extends the analysis by grouping similar titles based on selected attributes.

Overall, the project demonstrates how data analytics and unsupervised machine learning can support catalogue analysis, content categorization, and data-driven business decisions.

---

**Project Title:** Netflix Movies & TV Shows – EDA and Clustering  
**Organization:** Labmentix  
**Project Domain:** Data Analytics & Machine Learning  
**Repository:** [Labmentix – GitHub](https://github.com/nishantksyp75/Labmentix)
