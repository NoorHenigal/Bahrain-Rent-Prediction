# Experiments Log: Bahrain Rent Prediction

## Experiment 0: Null model 
- Always guess the median rent (450 BHD)
- Validation MAE: 263.0
- This is the score every model has to beat

## Experiment 1: Linear Regression, 3 features 
- Cleaning v1: dropped 6 useless columns, filled missing bedrooms and bathrooms with median
- Features: bedrooms, bathrooms, area_sqm (strongest correlation with rent in EDA)
- Validation MAE: 163.5 | Rsquared: 0.50
- Kaggle MAE: 165.20 (very close to my validation 163.5, so my split is a good guide)
- Notes: beats the null model by about 100 BHD, but Rsquared is only 0.50, so half of what makes rent go up or down is not explained yet. The model does not know property type or location, which should matter a lot
- my next step: add property_type and governorate as dummies

## Experiment 2: add property_type and governorate 
- EDA showed median rent changes a lot by type (Apartment 400, Villa 950, Whole Building 2,695) and governorate (Central 260, Northern 700)
- Turned both into dummies (drop_first=True)
- Bug: test has no Chalets, so test had 17 columns vs 18 in train. Fixed with reindex(fill_value=0)
- Validation MAE: 159.3 | R2: 0.55
- Kaggle MAE: 161.11 
- Notes: only about 4 BHD better, which is less than I expected
- my next step: rent is very skewed (13.2), so try predicting log of rent

## Experiment 3: log of rent
- Rent skew was 13.2, so I predicted log(rent) and turned it back with exp. Skew dropped to 0.43
- Validation MAE: 162.1 (worse) | R2: -0.23
- One test property has area_sqm = 13,742 (train max is 5,000). The log model predicted about 19.6 million BHD for it, so I did not submit this
- Lesson: area_sqm has impossible values at both ends (min 1 m2, max 13,742 m2)

## Experiment 4: cap area_sqm 
- Found 3 bed apartments and 4 bed villas listed as 1 m2, which are typos
- Capped area_sqm between the 1st and 99th percentile of train (35 – 650 m2). About 2 percent of rows affected, none deleted
- Validation MAE: 158.0 | R2: 0.58
- Kaggle MAE: 162.11 (1 BHD worse than Exp 2, but validation was 1 BHD better, so basically no change)
- Some predictions were negative, which is impossible for rent
- Capping at 650 may squash real big villas, so I will test a looser cap later

## Experiment 5: cap area + log rent
- Tried log again now that area is capped
- Validation MAE: 153.8 | R2: 0.49
- Kaggle MAE: 153.76 
- Predictions range from about 174 to 4,004, with no negatives and nothing crazy
- R2 went down but MAE went down too. MAE is what Kaggle scores, so I am keeping log
- my next step: add more columns (city/area, furnished, include_w_e)

## Experiment 6: add city 
- EDA: median apartment rent goes from about 220 (Riffa) to 745 (Reef Island), and Northern governorate alone has 31 cities, so governorate is too general
- Added city as dummies (with log rent and capped area from expirement 5)
- Validation MAE: 132.5 | R2: 0.56
- Kaggle MAE: 130.63 
- Notes: biggest improvement so far, about 23 BHD better. Location matters a lot!
- my next step: try area instead of city, because it is even more detailed (204 values vs 67)

## Experiment 7: area instead of city 
- area is more detailed than city (204 values vs 67)
- Validation MAE: 125.4 | R2: 0.57
- Kaggle MAE: 124.65 
- Notes: more detailed location helps again
- my next step: add furnished and include_w_e

## Experiment 8: add agency
- EDA: median rent per agency goes from about 220 (SAFE ZONE SOLUTIONS) to 1,100 (Americana Real Estate), only counting agencies with 200 and more listings
- 25% of listings have no agency, so they became their own missing group
- Validation MAE: 117.8 | R2: 0.60
- Kaggle MAE: 119.11 
- Notes: big jump from one column. Agency acts like a hint about how fancy the property is.
-  my next step: add furnished + include_w_e and amenities
