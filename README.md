# House Price Prediction

## Goal
Predict house sale prices using regression techniques, with focus on 
proper EDA, feature engineering, and model comparison.

## Dataset
Kaggle House Prices - Advanced Regression Techniques
(79 features describing residential homes)

## Status
🚧 In Progress - EDA phase

## Run this in Jupyter
jupyter notebook

## Key EDA Insights
1. Dataset mein 1460 rows aur 81 columns hain
2. `LotFrontage`, mein 17%+ missing values hain — drop kar skte hai but analysis krne ke bad
3. `SalePrice` right-skewed hai — log transformation zaroori hoga modeling ke liye
4. `OverallQual` aur `GrLivArea` sabse strongly correlated hain SalePrice ke saath
5. Neighborhood ka significant impact hai price pe