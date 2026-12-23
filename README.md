# Netflix: Data Exploration and Visualisation

## Business problem
Explore Netflix's catalogue of movies and TV shows to understand content composition, release patterns, genres, countries, and catalogue trends.

## Tools and concepts
Python, Pandas, NumPy, Matplotlib, Seaborn

## Key findings
- The notebook analyses 8,807 titles.
- Movies make up the larger share of the catalogue.
- The analysis compares release-year patterns for movies and TV shows.
- The United States and India are among the largest content-producing countries in the dataset.

## Notebook
Open [`analysis.ipynb`](analysis.ipynb) to review the complete analysis, code, visualisations, and conclusions.

## How to run
1. Open `analysis.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
2. Install the required Python libraries if they are not already available: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, and `statsmodels` (as needed by the notebook).
3. Make the dataset available at the path used in the notebook, or update the data-loading cell.
4. Run the notebook from top to bottom.

## Dataset notes
The notebook currently reads `/content/sample_data/netflix.csv`. Place the dataset at that path in Google Colab, or update the `pd.read_csv()` path for your environment. The dataset file is not included.

## Scope
This repository contains an educational case-study analysis. Findings describe the supplied dataset and should not be interpreted as causal conclusions.
