# US Accidents: Condition-Based Clustering & Severity Patterns

This project looks at the US Accidents dataset (2016–2023) and focuses on the
environmental and road conditions present during accidents. The goal is to group accidents into condition-based clusters and then
see how severity behaves inside those groups.

The work includes data cleaning, feature engineering, clustering, SQL storage,
and a Tableau dashboard for exploring the final results.



## How to Reproduce the Workflow

### 1. Download dataset
Due to file size limits, the raw and cleaned datasets are **not included** in
this repository or Canvas submission.

download the US Accidents(2016-2023) dataset from kaggle:
Place it in the data_raw folder and ensure it is called 'US_Accidents.csv'

### 2. Install dependencies
pip install pandas numpy scikit-learn seaborn matplotlib joblib


### 3. Run the cleaning notebook  
`loading_and_cleaning.ipynb`  

### 4. Run EDA  
`EDA.ipynb`  

### 5.  Run Feature engineering  
`feature_engineering.ipynb`  

### 6. Run Clustering  
`clustering.ipynb`  


### 7. Run SQL   
`SQL.ipynb`  


### 8. Tableau  
Load `accidents_with_clusters.csv` into Tableau



## Dataset Source

US Accidents (2016–2023)  
https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents  
License: CC BY-NC-SA 4.0
https://creativecommons.org/licenses/by-nc-sa/4.0/



