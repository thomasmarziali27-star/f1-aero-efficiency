# F1 Aero Efficiency

A Python data analysis project exploring the trade-off between straight-line speed and cornering performance in Formula 1, built step-by-step in a Jupyter Notebook starting from a CSV dataset.

## Project Structure
- `aero_analysis.ipynb` — Jupyter Notebook with data loading, correlation analysis, removal of highly correlated features, and interactive Plotly charts.
- `data/f1_aero_dataset.csv` — dataset with sample metrics across low-drag (Monza) and high-drag (Budapest) circuit profiles.
- `.gitignore` — excludes the virtual environment, cache, and temporary files.

## Workflow
1. **Data Loading:** Reading the CSV file with `pandas`.
2. **Correlation & Feature Cleaning:** Computing the numeric correlation matrix and dropping redundant columns above a threshold (e.g. `0.90`).
3. **Index & Visualization:** Normalizing key metrics to build a simple composite score and compare teams across both track types.

## Note on Data
The current CSV uses sample values created to build and test the analysis pipeline. Next steps include expanding the dataset with more teams and adding deeper observations.

## Tech Stack
- Python 3.15.3
- `pandas`, `numpy`, `plotly`, Jupyter Notebook