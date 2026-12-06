# Titanic Survival Analysis

Exploratory data analysis of the Titanic dataset using Python, Pandas and Matplotlib.

## What I did
- Found and fixed missing data (Age: median, Embarked: mode, Cabin: dropped)
- Used groupby to analyze survival rates
- Built 3 visualizations

## Key findings
- Overall survival rate: 38.4%
- 1st class survived at 63% vs 24% for 3rd class
- Women survived at ~74% vs ~19% for men
- Children (58%) survived far more than seniors (23%)
- Port of embarkation looks important, but it is likely a side effect of class
- ![Survival by class](Survival%20Rate%20by%20Ticket%20Class.png)

## Limitation
177 missing ages were filled with the median, which creates an artificial spike at age 28.

## Tools
Python, Pandas, NumPy, Matplotlib

## How to Run
-pip install numpy,pandas,matplotlib
-Download the titanic dataset from kaggle
