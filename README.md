# Data Cleaning and Visualization Project

An exploratory data analysis (EDA), data cleaning, and visualization notebook in Python examining student exam performance across demographic and preparation attributes.

## Overview

This repository contains a 12-cell Python notebook ([`Thiranex_Data_Cleaning_Visualization.ipynb`](Thiranex_Data_Cleaning_Visualization.ipynb)) originally executed in Google Colab, along with the exported cleaned dataset ([`cleaned_students_performance.csv`](cleaned_students_performance.csv)). Using the Kaggle **Students Performance in Exams** dataset (1,000 records, 8 columns), the notebook validates data quality, checks for IQR-based score outliers, generates four distribution/correlation visualizations, exports the verified CSV, and summarizes average scores by gender and test preparation status.

## Implemented Features

1. **Dataset Loading & Inspection**
   - Reads `StudentsPerformance.csv` into a Pandas DataFrame (`(1000, 8)`).
   - Prints shape, sample rows (`head()`), schema/null counts (`info()`), and column names.
2. **Data Quality Analysis**
   - Checks per-column and total missing values (`0` missing values).
   - Checks duplicate records (`0` duplicates).
   - Summarizes numerical statistics (`describe()`) and unique category counts (`gender`: 2, `race/ethnicity`: 5, `parental level of education`: 6, `lunch`: 2, `test preparation course`: 2).
3. **Outlier Detection (IQR Method)**
   - Computes Q1, Q3, IQR, and `1.5 * IQR` bounds for `math score`, `reading score`, and `writing score`:
     - `math score`: bounds `[27.0, 107.0]` (`8` outliers)
     - `reading score`: bounds `[29.0, 109.0]` (`6` outliers)
     - `writing score`: bounds `[25.875, 110.875]` (`5` outliers)
   - Flags potential outliers without automatically discarding valid exam scores.
4. **Data Visualizations**
   - **Outlier Detection Boxplot** (`sns.boxplot`) across all three exam subjects.
   - **Score Distribution Histograms** (`sns.histplot` with `kde=True`) for math, reading, and writing scores.
   - **Average Marks by Subject** (`sns.barplot`) comparing mean scores across subjects.
   - **Correlation Heatmap** (`sns.heatmap`) showing pairwise score correlations (`reading`–`writing`: `0.95`, `math`–`reading`: `0.82`, `math`–`writing`: `0.80`).
5. **Final Cleaning & CSV Export**
   - Deduplicates via `drop_duplicates()`, confirms `0` missing values and `0` out-of-range scores (`< 0` or `> 100`), and exports [`cleaned_students_performance.csv`](cleaned_students_performance.csv).
6. **Student Performance Breakdown**
   - Computes mean scores grouped by `gender` and `test preparation course`, plus overall subject averages.

### Summary of Observed Results

| Metric / Group | Math Score | Reading Score | Writing Score |
|---|---:|---:|---:|
| **Overall Mean** | 66.09 | 69.17 | 68.05 |
| **Gender: Female** | 63.63 | 72.61 | 72.47 |
| **Gender: Male** | 68.73 | 65.47 | 63.31 |
| **Test Prep: Completed** | 69.70 | 73.89 | 74.42 |
| **Test Prep: None** | 64.08 | 66.53 | 64.50 |

- Highest average subject score: `reading score` (`69.17`)
- Lowest average subject score: `math score` (`66.09`)

## Tech Stack

- **Language:** Python 3
- **Environment:** Google Colab / Jupyter Notebook (`.ipynb`)
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`

## Dataset

- **Name:** Students Performance in Exams
- **Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)
- **Columns (`8`):** `gender`, `race/ethnicity`, `parental level of education`, `lunch`, `test preparation course`, `math score`, `reading score`, `writing score`
- **Rows:** `1,000`

## Prerequisites & Installation

### Option 1: Google Colab (Recommended — matches notebook runtime)

No local installation is required.

1. Download `StudentsPerformance.csv` from the [Kaggle dataset page](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams).
2. Open [Google Colab](https://colab.research.google.com/) and upload [`Thiranex_Data_Cleaning_Visualization.ipynb`](Thiranex_Data_Cleaning_Visualization.ipynb).
3. Run all cells sequentially. Upload `StudentsPerformance.csv` when prompted in the 2nd code cell (`files.upload()`).
4. The final export cell generates and downloads `cleaned_students_performance.csv`.

### Option 2: Local Jupyter Environment

1. Clone the repository:
   ```bash
   git clone https://github.com/punitha637/Data-Cleaning-and-Visualization-Project.git
   cd Data-Cleaning-and-Visualization-Project
   ```
2. Install required Python packages in a virtual environment:
   ```bash
   python -m venv .venv
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   # Linux/macOS: source .venv/bin/activate
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Place `StudentsPerformance.csv` in the repository root, launch Jupyter (`jupyter notebook`), and skip or comment out the `google.colab.files` upload/download lines in the 2nd and 11th code cells.

## Project Structure

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── Thiranex_Data_Cleaning_Visualization.ipynb   # Main analysis, cleaning & visualization notebook
└── cleaned_students_performance.csv             # Exported cleaned dataset (1,000 rows, 8 columns)
```

## Testing & Build

- **Build:** Not applicable (Jupyter notebook project; no compilation or packaging step).
- **Automated Tests:** None included. Notebook outputs and exported CSV integrity can be checked locally against `cleaned_students_performance.csv`.

## Limitations

- The notebook imports `google.colab.files` for interactive file upload and download, so cells 2 and 11 require adaptation to run outside Google Colab.
- The original raw `StudentsPerformance.csv` input file is not committed to the repository and must be downloaded separately from Kaggle to re-execute the notebook from scratch.
- Because the Kaggle dataset contains zero missing values, zero duplicate rows, and zero out-of-range scores, the cleaning step verifies data integrity without altering any records.

## Contributing

Contributions are welcome. Fork the repository, create a feature branch, make your changes, and open a pull request with a clear summary of updates.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
