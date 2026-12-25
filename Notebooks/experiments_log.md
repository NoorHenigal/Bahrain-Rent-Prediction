# Experiments Log: Bahrain Rent Prediction (final version)
These experiments are from 3_Model, built on the new cleaning (1_Data_Cleaning) and EDA (2_EDA). My first attempt is in Scratch/experiments_log_first_attempt.md.

**Setup for every experiment:** same cleaned data (25,829 homes), same 80/20 split (random_state=42), so every model is tested on the same 5,166 homes. Scores are test MAE (lower is better) and R2.

## Experiment 0: Baseline
- Guess the median rent (450 BHD) for every home
- Test MAE: 269.9
- Every model has to beat this

## Experiment 1: Linear Regression, numbers only
- Features: bedrooms, bathrooms, area_sqm (EDA: correlation with rent 0.54 to 0.64)
- Test MAE: 169.4 | R2: 0.52
- Notes: about 100 BHD better than the baseline, but size alone explains only half of why rents differ

## Experiment 2: Linear Regression, all clean columns
- Added property_type, governorate, city, area, furnished, include_w_e, agency, is_super_agent and is_featured as dummies (drop_first=True), making 511 columns
- Test MAE: 137.8 | R2: 0.65
- Notes: proves what EDA showed, that type and location really change rent

## Experiment 3: log of rent
- Skewness helper (from class): rent is right-skewed (13.15), so I predicted log1p(rent) and turned it back with expm1
- Test MAE: 122.4 | R2: 0.72
- Notes: the log stops the few very expensive homes from pulling the line

## Experiment 4: Ridge (scaled, in a Pipeline)
- EDA: bedrooms and bathrooms are strongly linked (0.85), so I tried Ridge for the multicollinearity
- Test MAE: 122.4 | R2: 0.72
- Notes: the same as Linear Regression, so the multicollinearity wasn't hurting the predictions. The linear models seem to have reached their limit

## Experiment 5: KNN (k=5, scaled)
- Test MAE: 160.1 | R2: 0.38
- Notes: much worse. Distance doesn't work well with 511 mostly 0/1 columns

## Experiment 6: Decision Tree
- Train MAE: 15.9 | Test MAE: 131.0 | R2: 0.62
- Notes: overfits badly (memorised the training homes)

## Experiment 7: Bagging (100 trees)
- Train MAE: 51.4 | Test MAE: 112.0 | R2: 0.64
- Kaggle MAE: 104.95
- Notes: averaging 100 trees cut a lot of the overfitting and gave the best MAE so far. R2 is lower because 10 very expensive homes cause 66% of the squared error (R2 goes up to 0.77 without the 4 homes over 5,000 BHD)

## Experiment 8: Random Forest (100 trees, default settings)
- Test MAE: 112.1 | R2: 0.68
- Notes: almost the same as bagging, because by default the forest looks at all the columns at each split. A better R2 though

## Experiment 9: Random Forest + amenities
- EDA: Private Pool (400 to 1,200), Maids Room (380 to 950), Private Garden (400 to 965)
- Turned the 24 amenities that appear in 500+ listings into yes/no columns (535 columns in total)
- Test MAE: 110.6 | R2: 0.67
- Kaggle MAE: 102.44
- Notes: a small but real gain. Pools and gardens overlap with property_type, because they're mostly villa features

## Experiment 10: tuning (GridSearchCV)
- Grid: max_features [0.3, 0.5, 1.0] × min_samples_leaf [1, 2], cv=3
- Best: max_features=0.3, min_samples_leaf=1
- Test MAE: 109.2 | R2: 0.62
- Kaggle MAE: 100.15
- Notes: slightly better MAE but lower R2. Simpler trees (min_samples_leaf=2) scored worse, so reducing the overfitting further didn't help

## Experiment 11: tuned forest on plain rent (FINAL)
- The charts showed the very expensive homes were predicted far too low. Log squeezes them close to the normal homes, so I tried plain rent for the tuned forest
- Test MAE: 108.6 | R2: 0.72
- Expensive homes (3,000+ BHD): error dropped from 3,405 to 2,551. Typical homes: 100.9 to 102.4
- Kaggle MAE: 100.09 (my best)
- Notes: log helped the linear models, but trees split the homes into groups instead of fitting a line, so they don't need it. This improved both MAE and R2
- 5 fold cross validation: MAE 106.7–112.4, average 110.2, std 2.1 to stable model

## Check: did dropping columns in cleaning hurt?
- Added latitude/longitude, plot_size_sqm, listing_year and is_premium back to the final model
- Test MAE stayed between 108.0 and 109.3 (final model: 108.6), so dropping them didn't lose anything useful

## Final selection on Kaggle
- Experiment 11 (100.09) and Experiment 10 (100.15), my 2 best MAEs

## Overall progress
- First attempt: 165.20 to 105.90
- Final version: 104.95 to 102.44 to 100.15 to **100.09**