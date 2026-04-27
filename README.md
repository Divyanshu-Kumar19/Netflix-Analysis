# Netflix Data Analysis

This repository contains an end-to-end exploratory data analysis (EDA) project on a Netflix content dataset with IMDb, Rotten Tomatoes, and Metacritic information.

## Project Files

- `Netflix_analysis.ipynb`: Main analysis notebook (data loading, cleaning, EDA, visualizations, insights)
- `netflix-rotten-tomatoes-metacritic-imdb.csv`: Source dataset used in the notebook

## Analysis Highlights

The notebook covers:

- Dataset overview and missing value analysis
- Data cleaning and feature preparation
- Content-type distribution (Movies vs Series)
- Year-wise content growth trends
- Top countries and genres by content count
- Rating and runtime distribution
- Correlation analysis for score-related fields

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Divyanshu-Kumar19/Netflix-Analysis.git
   cd Netflix-Analysis
   ```

2. (Optional) Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   ```

3. Install required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

## Run the Notebook

```bash
jupyter notebook Netflix_analysis.ipynb
```

Then run cells in order from top to bottom.

## Author

Divyanshu Kumar
