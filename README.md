# EDGAR Tariffs

Practice project following Paul Goldsmith-Pinkham's web scraping tutorial on [Markus' Academy (Ep. 162-3)](https://www.youtube.com/watch?v=wqLZrKdevHs).

Scrapes SEC EDGAR 10-K filings to study how trade-exposed firms disclosed tariff-related risks in Item 1A (Risk Factors) from 2022–2025.

## Project structure

```
data/        raw and cleaned data (not tracked by git)
figures/     output figures
scripts/     Python scripts for downloading, parsing, and analysis
```

## How to run

```powershell
pip install -r requirements.txt
python scripts/download_data.py
python scripts/clean_data.py
python scripts/make_figures.py
```

## Data source

SEC EDGAR full-text search API — public, no authentication required.
