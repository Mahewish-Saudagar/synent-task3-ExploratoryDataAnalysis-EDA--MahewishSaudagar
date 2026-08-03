# synent-task3-ExploratoryDataAnalysis-EDA--MahewishSaudagar

# Netflix Dataset - Exploratory Data Analysis (EDA)

## Problem Statement

The objective of this project is to perform Exploratory Data Analysis (EDA) on the Netflix dataset to identify trends and patterns using statistical analysis and data visualizations. The analysis helps understand Netflix's content distribution across different countries, years, genres, and content types.


## Dataset Details

* **Dataset:** Netflix Dataset
* **Source:** Kaggle
* **Format:** CSV

### Dataset Columns

* Type
* Title
* Director
* Cast
* Country
* Date Added
* Release Year
* Rating
* Duration
* Listed In (Genre)
* Description


## Approach

### 1. Data Loading

* Loaded the Netflix dataset using Pandas.

### 2. Data Exploration

* Displayed the first few records using `head()`.
* Generated summary statistics using `describe()`.

### 3. Correlation Analysis

* Performed correlation analysis on the numerical columns.

### 4. Trend Identification

Created the following visualizations:

* Bar chart for content type distribution.
* Country-wise content release analysis.
* Content released over the years.
* Top genres available on Netflix.
* Country-wise distribution of Movies and TV Shows.
* Monthly trend of content added using the `date_added` column after converting it to datetime format.


## Results

The analysis provided the following insights:

* Movies are available in greater numbers than TV Shows.
* Some countries contribute significantly more content than others.
* Netflix content has increased over the years.
* Certain genres are more frequently available on the platform.
* The distribution of Movies and TV Shows varies across countries.
* The number of titles added to Netflix changes across different months.


## Technologies Used

* Python
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook


## Output

Performed Exploratory Data Analysis on the Netflix dataset and identified important trends and patterns through statistical analysis and meaningful visualizations. This project demonstrates the use of Python for data exploration and insight generation.
