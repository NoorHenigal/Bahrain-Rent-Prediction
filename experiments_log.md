# Experiments Log: Bahrain Rent Prediction

## Experiment 0: Null model 
- Always guess the median rent (450 BHD)
- Validation MAE: 263.0
- This is the score every model has to beat.

## Experiment 1: Linear Regression, 3 features 
- Cleaning v1: dropped 6 useless columns, filled missing bedrooms and bathrooms with median
- Features: bedrooms, bathrooms, area_sqm (strongest correlation with rent in EDA)
- Validation MAE: 163.5 | Rsquared: 0.50
- Kaggle MAE: 165.20 (very close to my validation 163.5, so my split is a good guide)
- Notes: beats the null model by about 100 BHD, but Rsquared is only 0.50, so half of what makes rent go up or down is not explained yet. The model does not know property type or location, which should matter a lot.
- my next step: add property_type and governorate as dummies.

## Experiment 2: add property_type and governorate 
- EDA showed median rent changes a lot by type (Apartment 400, Villa 950, Whole Building 2,695) and governorate (Central 260, Northern 700)
- Turned both into dummies (drop_first=True)
- Bug: test has no Chalets, so test had 17 columns vs 18 in train. Fixed with reindex(fill_value=0)
- Validation MAE: 159.3 | R2: 0.55
- Kaggle MAE: 161.11 (better than 165.20)
- Notes: only about 4 BHD better, which is less than I expected.
- my next step: rent is very skewed (13.2), so try predicting log of rent.
