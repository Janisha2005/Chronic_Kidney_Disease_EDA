# Chronic Kidney Disease — Exploratory Data Analysis

An exploratory data analysis project using a public Chronic Kidney Disease dataset. The notebook examines clinical and laboratory variables, data quality, distributions, and relationships with the dataset's CKD label.

## Dataset features

The dataset contains variables such as age, blood pressure, specific gravity, albumin, sugar, red blood cells, pus cells, haemoglobin, serum creatinine, diabetes, hypertension, and appetite.

## Analysis workflow

- Inspect dataset dimensions, data types, and missingness.
- Clean and preprocess inconsistent or missing values.
- Explore univariate and bivariate distributions.
- Visualise numerical variables and categorical relationships.
- Examine correlations and patterns across the CKD label.

## Main notebook

- `chronic_kidney_disease_EDA.ipynb` — preprocessing, exploratory analysis, and visualisations.

## Technology

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook

## Reproduce the analysis

1. Clone the repository.
2. Install Jupyter and the libraries listed above.
3. Place the dataset in the path referenced by the notebook.
4. Open and run `chronic_kidney_disease_EDA.ipynb` from top to bottom.

## Data preparation note

The notebook uses complete-case analysis after removing columns with more than 20% missing values. In the saved notebook output, this retained 244 of 400 records (61%). This can introduce selection bias if missingness is systematic. The source dataset is not committed; place the authorised CSV at the path referenced in the notebook before running it.

## Important limitation

This is an educational data-analysis project. Exploratory patterns do not establish causation, diagnose an individual, or demonstrate clinical predictive performance. Any clinical use would require rigorous validation, appropriate governance, and qualified medical review.

## Author

Janisha S · [GitHub](https://github.com/Janisha2005) · [LinkedIn](https://www.linkedin.com/in/s-janisha) · [Portfolio](https://janisha2005.github.io/Janisha-S-Portfolio/)
