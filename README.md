# Healthcare Claims Analytics

A guided portfolio case study exploring synthetic healthcare admission and billing records using Python, Pandas, NumPy and Matplotlib. The executive dashboard summarizes operational and financial findings for hospital leadership.

## Results at a glance

| Metric | Result |
|---|---:|
| Raw records | 55,500 |
| Duplicate rows removed | 534 |
| Cleaned records | 54,966 |
| Mean age | 51.54 years |
| Mean billing amount | 25,594.54 (currency not specified) |
| Emergency admissions | 18,102 |
| Records above the 90th billing percentile | 5,497 |
| Emergency records with abnormal test results | 6,038 |

## Business questions

- Which medical conditions occur most frequently, and how are ages distributed?
- How does mean billing vary across admission months and age groups?
- How are records distributed across insurance providers?
- Which calendar months have more emergency admissions?
- Which high-billing and emergency/abnormal-result records warrant further review?

The highest condition count is arthritis (9,218 records); diabetes follows closely (9,216). Cigna has the largest provider share (11,139 records, about 20.3%). These are record counts, not counts of unique people. The emergency month analysis combines the same calendar month across different years; incomplete years can affect comparisons. The exploratory billing-age scatter does not establish causation. Review flags are not clinical diagnoses.

## Project files

- [Analysis notebook](Healthcare_Claims_Analytics.ipynb) — data inspection, cleaning, exploratory analysis and visualizations.
- [Executive dashboard](index.html) — standalone HTML, open in a browser locally (or deploy with GitHub Pages).
- `requirements.txt` — Python dependencies.

## Reproduce the analysis

1. Download `healthcare_dataset.csv` from the [Healthcare Dataset by Prasad Patil on Kaggle](https://www.kaggle.com/datasets/prasad22/healthcare-dataset). Review the source dataset's usage terms. Place the CSV beside the notebook; it is deliberately not redistributed here.
2. Create a virtual environment and install the dependencies:

   ```bash
   python -m venv .venv
   # Activate the virtual environment before installing (see below).
   python -m pip install -r requirements.txt
   jupyter notebook
   ```

   Activate `.venv` before installing (PowerShell: `.venv\Scripts\Activate.ps1`; macOS/Linux: `source .venv/bin/activate`).
3. Open the notebook and run the cells in sequence. Aggregate outputs and charts from the original run are retained; raw row previews were cleared in the publication copy.

## Data quality and limitations

The notebook removes exact duplicate rows, standardizes names, converts admission and discharge dates, derives length of stay and replaces negative billing amounts using the original analysis's mean imputation. In production, negative amounts could represent credits or adjustments and require business validation before imputation. The dataset is synthetic educational data and is not a basis for clinical or financial decisions. There is no unique patient identifier. The static dashboard reflects the original notebook results; rerunning the notebook does not automatically refresh the HTML.

## Credits

Guided learning project based on ConsoleFlare's Healthcare Claims Analytics case study. Dataset source: Prasad Patil, Kaggle. Notebook implementation and review are portfolio learning work; the executive dashboard and README were prepared with AI assistance. No employer or real patient data is included in this repository.
