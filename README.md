# Chronic Kidney Disease — Exploratory Data Analysis

An exploratory data analysis project using a public Chronic Kidney Disease (CKD) dataset. The notebook examines clinical and laboratory variables, handles inconsistent values, and explores distributions and relationships with the dataset's CKD class label.

## Objective

Understand the structure and quality of the dataset, identify missing and inconsistent observations, and explore how clinical and demographic variables differ across the recorded CKD classes.

## Dataset

The notebook expects the CSV file at:

`dataset/csv_result-chronic_kidney_disease.csv`

The dataset contains 400 records in its commonly distributed form and includes fields such as age, blood pressure, specific gravity, albumin, sugar, red blood cells, pus cells, haemoglobin, serum creatinine, diabetes, hypertension, appetite, and the class label.

The CSV is not currently included in this repository. Obtain it from a source whose usage terms permit your intended use, then place it at the path above.

## Analysis workflow

1. Load and inspect columns, data types, and missing values.
2. Replace the dataset's `?` missing-value markers with null values.
3. Remove identifier and unwanted columns.
4. Drop columns with more than 20% missing values.
5. Apply complete-case row filtering to the remaining columns.
6. Map selected categorical values to numeric representations.
7. Export the cleaned data to `dataset/cleaned_chronic_kidney_disease.csv`.

## Data-retention caveat

The notebook's saved output indicates that complete-case filtering retains approximately 244 of 400 records (61%). This removes a substantial portion of the original observations. If missingness is systematic, the retained subset may not represent the full dataset and exploratory patterns may be biased.

The notebook also uses a fixed column-removal step and categorical mappings. Review the source dataset's exact schema and category values before reusing the workflow on another version.

## Technology

Python, Pandas, NumPy, Matplotlib, Seaborn, and Jupyter Notebook.

## Reproduce the analysis

```bash
git clone https://github.com/Janisha2005/Chronic_Kidney_Disease_EDA.git
cd Chronic_Kidney_Disease_EDA
python -m venv .venv
# Activate the environment, then:
pip install pandas numpy matplotlib seaborn jupyter
```

Place the source CSV at `dataset/csv_result-chronic_kidney_disease.csv`, open `chronic_kidney_disease_EDA.ipynb`, and run the cells in order. Create the `dataset/` directory if it does not already exist.

## Limitations and responsible interpretation

- This repository performs exploratory analysis; it does not train or validate a clinical diagnostic model.
- Complete-case deletion discards a substantial share of the records and may introduce selection bias.
- Correlations and group differences do not establish causation.
- The dataset is not a substitute for current clinical evidence or professional medical assessment.
- Any clinical application would require rigorous external validation, privacy safeguards, governance, and qualified medical oversight.

## Author

Janisha S · [GitHub](https://github.com/Janisha2005) · [LinkedIn](https://www.linkedin.com/in/s-janisha) · [Portfolio](https://janisha2005.github.io/Janisha-S-Portfolio/)
