# 08 — Data Preprocessing & Modeling

End-to-end scikit-learn preparation and classification pipelines.

## Notebooks
- `notebooks/01_medical_preprocessing_walkthrough.ipynb` — text standardization, mode/median imputation (Pandas 3.x safe), IQR outlier capping, one-hot encoding, standard scaling on `data/messy_medical.csv`; the four TP5 Exercise 01 Task 2 Seaborn charts (Age vs BloodPressure by gender, cholesterol distribution by diagnosis, melted numeric comparison, mean blood-pressure pivot heatmap) and the cap-versus-remove outlier discussion (6 of 10 rows survive removal; capping keeps all 10).
- `notebooks/02_titanic_end_to_end_pipeline.ipynb` — complete Tutorial 05 Titanic homework: raw inspection, numerical/categorical and survival visualizations, correlation, missingness and duplicate decisions, IQR/Z-score, family and age features, training-only preprocessing, stratified split, Logistic Regression and KNN, cross-validation comparisons, holdout reports and confusion matrices. Includes a separate title-extraction experiment on the original training data.

## Titanic data (offline)
- `data/titanic_seaborn.csv` — 891 rows from [seaborn-data](https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv), equivalent to `sns.load_dataset("titanic")`.
- `data/titanic_original_train.csv` — 891 rows from [Data Science Dojo's Titanic training CSV mirror](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv), including passenger names for titles. These are not additional independent passengers.

Run the notebook top to bottom from this branch using the repository requirements (Seaborn 0.12+ and scikit-learn 1.2+). The local CSVs avoid dataset downloads.
