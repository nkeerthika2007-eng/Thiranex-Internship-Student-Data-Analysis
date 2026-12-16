# Student Academic Performance Analysis
## Thiranex Internship — Data Cleaning & Visualization

**Prepared by:** N.Keerthika  
**Internship:** Thiranex Internship  
**Task:** Data Cleaning & Visualization Project

## Objective
Clean and explore student academic-performance data, focusing on final grades (G1, G2, G3), weekly study-time categories, absences, and previous failures.

## Dataset disclosure
`data/student_performance_raw.csv` is a synthetic educational dataset created specifically for this internship exercise. It contains 395 generated records plus six duplicate rows, missing cells, and deliberately extreme absence values. It is not real student data and is not the official UCI dataset.

## Cleaning steps
1. Inspect data types, descriptive statistics, missing values, and duplicate rows.
2. Remove exact duplicates.
3. Impute numeric missing values using column medians.
4. Impute categorical missing values using column modes.
5. Detect absence outliers using the interquartile range (IQR).
6. Cap outliers at IQR boundaries and verify missing values after cleaning.

## Visualizations
- Final-grade distribution.
- Average final grade by study-time category.
- Absences compared with final grade.
- Correlation heatmap for age, study time, failures, absences, and grades.

## Tools
Python, Pandas, NumPy, Matplotlib, Jupyter Notebook.

## Run
```bash
python -m pip install -r requirements.txt
jupyter notebook
```
Open `notebooks/student_performance_analysis.ipynb` and run all cells. It reads the CSV included in this repository and regenerates the outputs.

## Files
- `data/student_performance_raw.csv` — input data with known quality issues.
- `notebooks/student_performance_analysis.ipynb` — complete analysis.
- `outputs/student_performance_cleaned.csv` — cleaned data.
- `outputs/*.png` — four generated charts.
- `outputs/project_summary.txt` — cleaning counts and key metrics.

## Interpretation
The dataset is synthetic and for learning only. The results do not represent real students, and correlations do not prove cause and effect.
