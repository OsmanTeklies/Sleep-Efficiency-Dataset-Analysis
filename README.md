# Sleep-Efficiency-Dataset-Analysis

# Introduction

My aim was to pick a real dataset from Kaggle, explore it, clean it, find patterns, visualize results, and use Machine Learning to predict something useful. All of my work was done in Databricks.

I decided to choose a dataset that tracked sleep patterns and lifestyle factors of test subjects, including demographics, sleep metrics (duration, efficiency, stages, awakenings), and habits like caffeine, alcohol, smoking, and exercise.

## Dataset

#### Source: [Sleep Efficiency Dataset on Kaggle](https://www.kaggle.com/datasets/equilibriumm/sleep-efficiency/data)

#### Summary of Cleaning:
1. Renamed my columns
2. Filled in missing values with median or 0 values


## Exploratory Data Analysis (EDA):

I selected 5 questions to get a general understanding of my dataset:

1. Does `Age` have an impact on `Sleep efficiency`?
2. Does `alcohol consumption` have an impact on `Awakenings`?
3. Does `smoking status` have an impact on `Sleep efficiency`?
4. Does `deep sleep` have an impact on `Sleep efficiency`?
5. Does `alchohol consumption` have an impact on `REM sleep percentage`?

## Hypotheses:

- Increased alchohol consumption is associated with lower sleep efficiency.
- Increased exercise frequency is associated with higher sleep efficiency.

## Machine Learning predictions

I selected `Sleep efficiency` to be my target variable for Machine Learning.

Steps:
1. Train/Test split (80% train, 20% test)
2. Model training with LinearRegression()
3. Evaluation using:
    - R² Score
    - Mean Squared Error (MSE)
    - Root Mean Squared Error (RMSE)


## Tech Stack

- **Databricks** – Notebook environment
- **Python** 
- **Pandas** – Data manipulation
- **Matplotlib** / **Seaborn** – Visualisation
- **Scikit-learn** – Machine learning


## Summary of Results

### Exploratory Data Analysis (EDA):

![](./Images/Q1.png)

- From our graph, we observe that women's sleep efficiency increases in their 40s with a sharp decrease after the 50s.

- Men's sleep efficiency is generally consistent b/w 30-60 years before dropping off after mid-60s.


![](./Images/Q2.png)

- The line graph shows the more alcohol is consumed in the 24 hrs before bedtime, the greater the average number of awakenings per night.


![](./Images/Q3.png)

- The box plot shows that non-smokers have a better median sleep quality than smokers.


![](./Images/Q4.png)

- The scatter graph shows that the greater the deep sleep percentage the greater the sleep efficiency. This is true for both men & women.

- Note: there is a lack of deep sleep data available between 40-50%.


![](./Images/Q5.png)

- A skew of -0.650 indicates that the Sleep_efficiency distribution is moderately left-skewed (negatively skewed). This can be seen in the graph as most values are clustered toward higher sleep efficiency,


### Hypotheses:

![](./Images/H1.png)

Prediction: Increased alchohol consumption is associated with lower sleep efficiency.

Result: True.



![](./Images/H2.png)


Prediction: Increased exercise frequency is associated with higher sleep efficiency

Result: True.


### Machine Learning Predictions

![](./Images/ML1.png)

```
R² score (test set): 0.139
MSE (test set): 0.016
RMSE (test set): 0.127
```


The average sleep efficiency by alcohol intake was plotted alongside the linear regression line.

R² = 0.139 → The model explains about 14% of the variance in sleep efficiency based on alcohol consumption. This is relatively low, so alcohol alone is not a strong predictor.

MSE = 0.016: On average, the squared difference between predicted and actual sleep efficiency is 0.016.

RMSE = 0.127: The average prediction error is roughly 12.7%, indicating typical deviation from actual sleep efficiency values.

