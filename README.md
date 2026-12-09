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
- Understand
