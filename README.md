# Netflix Content Analysis (Python EDA)

This project presents an end-to-end exploratory data analysis (EDA) of Netflix’s content catalog using Python.  
The goal is to understand content composition, trends over time, and strategic patterns in Netflix’s offerings through structured data cleaning and analysis.

---

## Project Overview

The main objectives of this project are to:
- Explore the structure and size of Netflix’s content catalog
- Compare Movies and TV Shows across multiple dimensions
- Analyze temporal trends related to content release and platform addition
- Extract business-relevant insights through exploratory data analysis

This project focuses purely on EDA and does not involve predictive modeling or machine learning.

---

## Dataset

The dataset contains information about movies and TV shows available on Netflix, including:
- Content type (Movie / TV Show)
- Release year and date added to Netflix
- Country of production
- Rating
- Duration
- Genre

**Source:** Netflix Movies and TV Shows Dataset (Kaggle)  
https://www.kaggle.com/datasets/shivamb/netflix-shows

---

## Tools and Libraries

- Python  
- pandas  
- numpy  
- matplotlib  
- Jupyter Notebook (VS Code)

---

## Analysis Structure

The analysis is structured as follows:
1. Data Cleaning and Preparation  
2. Content Overview  
3. Content Type Analysis (Movies vs TV Shows)  
4. Temporal Analysis (Release Year vs Date Added)  
5. Rating Analysis  
6. Country Analysis  
7. Genre Analysis  
8. Duration Analysis  

---

## Key Insights

- Netflix’s catalog is dominated by movies, indicating a stronger focus on film content compared to TV shows.
- The number of titles released and added to Netflix increased significantly after 2015, reflecting rapid platform expansion.
- Most content is added to Netflix within a relatively short time after its release.
- Netflix content is primarily targeted at mature audiences, as shown by dominant rating categories.
- Content production is geographically concentrated, with a small number of countries contributing most titles.
- Movies and TV Shows exhibit distinct genre and duration patterns, suggesting different content strategies.

---

## Data Quality Notes and Limitations

- A small number of titles appear to have been added to Netflix before their listed release year, likely due to data inconsistencies. These records were measured and documented but retained to avoid unnecessary data loss.
- Missing values in fields such as `date_added`, `country`, and `duration` were preserved and excluded only from analyses where they were not applicable.
- Multi-country entries were simplified for analysis purposes by focusing on the first listed country, which may not fully capture all production details.

---

## Repository Structure

- `netflix_content_analysis.ipynb` — Main exploratory data analysis notebook
