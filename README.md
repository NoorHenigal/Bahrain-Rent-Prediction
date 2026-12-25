# Bahrain-Rent-Prediction

**By:** Noor Mohamed | Project 3: DSB4 Data Science Bootcamp, General Assembly Bahrain

## Problem
Predict the monthly rent (BHD) of residential properties in Bahrain, from apartments in Manama to villas in Amwaj Islands, using historical rental listings. This was a Kaggle competition scored with **MAE (Mean Absolute Error)**: how many BHD the predictions are off by on average, so lower is better.

## Data
- **Source:** the DSB4 Bahrain Rent Prediction Kaggle competition
- **train.csv:** 27,763 listings with 37 columns, including the rent
- **test.csv:** 6,941 listings without the rent (these are the predictions I submitted)
- The data isn't uploaded here. To run the notebooks, download train.csv and test.csv from the competition and put them in a folder called `Data/` next to `Notebooks/`.

## Repository structure
```
README.md
Notebooks/
├── 1_Data_Cleaning.ipynb    > every column checked and cleaned
├── 2_EDA.ipynb              > what affects rent (numbers and charts)
├── 3_Model.ipynb            > models from class, tuning, charts, final model
└── experiments_log.md       > every experiment and Kaggle score (final version)
Scratch/
├── old notebooks (first attempt)
└── experiments_log_first_attempt.md
```

## Approach

### 1. Data cleaning
- Dropped 22 columns: empty, one value only, IDs/free text, or already covered by another column
- Filled missing values: bedrooms and bathrooms with the median, and kept (missing) as its own group for furnished, include_w_e, agency and the flags
- Fixed 272 impossible sizes (like 1 m2) using the median size for the same number of bedrooms
- Fixed area names written 2 ways (Adliya / Adliya, Manama), which took 204 names down to 139 real places
- Removed 1,934 reposted flats from train

### 2. EDA
- Rent is very right-skewed (skew 13.15)
- Size (area_sqm, bathrooms, bedrooms) has the strongest link with rent
- Rent changes a lot by property type (Apartments approx 400 vs Whole Buildings approx 2,695) and location (apartments from 220 in Riffa to 750 in Reef Island)
- Furnished and include_w_e looked backwards at first because of villas, but comparing apartments only shows the expected pattern
- Agency and amenities (Private Pool, Maids Room, Private Garden) also change rent

### 3. Modelling
- Baseline → Linear Regression → log of rent → Ridge → KNN → Decision Tree → Bagging → Random Forest → + amenities → GridSearchCV tuning → plain rent for the final forest
- Every model was tested on the same 80/20 split

## Results
| Model | Test MAE | Kaggle MAE |
|---|---|---|
| Baseline (median guess) | 269.9 | – |
| Linear Regression (log rent) | 122.4 | – |
| Bagging | 112.0 | 104.95 |
| Random Forest + amenities | 110.6 | 102.44 |
| Random Forest tuned | 109.2 | 100.15 |
| **Tuned Random Forest on plain rent (final)** | **108.6** | **100.09** |

**Final model:** Random Forest (100 trees, max_features=0.3) with all the clean columns plus 24 amenity yes/no columns, trained on plain rent.
- 68% of test homes are predicted within 100 BHD of their real rent
- Most important features: area_sqm, bathrooms, property type (Whole Building, Villa), bedrooms, then agency, location and amenities

## Limitations
- Very expensive homes (3,000+ BHD, mostly Whole Buildings) are still predicted too low. There are only 57 of them in train.
- About half the listings have no furnished, amenities or agent information.
- Some rents look strange (a 2-bedroom Whole Building at 25,000) but could not be proven wrong, so they were kept.

## Tools
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, Jupyter Notebook
