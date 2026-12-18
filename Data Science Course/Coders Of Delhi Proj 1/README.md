# Coders of Delhi – Project 1

An introductory Python exercise using a small JSON-based social-network dataset. The example models users, their friend connections and the pages they have liked.

## Project contents

- `01_introduction.ipynb` — loads the JSON data and displays users, connections and pages.
- `02_data_cleaning.ipynb` — explores basic data-quality issues and demonstrates a cleaning function.
- `data.json`, `data2.json`, `clean_data2.json` — small illustrative JSON files used by the notebooks.

## Concepts practised

- Reading JSON with Python's built-in `json` module.
- Working with nested lists and dictionaries.
- Writing functions to load, inspect and transform records.
- Filtering records with list comprehensions.
- Identifying missing names, duplicate friend IDs, inactive profiles and duplicate page IDs.

## Run locally

1. Install Python 3.
2. Start Jupyter Notebook or JupyterLab.
3. Open the notebooks in this folder.
4. Keep the JSON files in the same working directory expected by the notebook cells, or update the file paths before running.

No third-party package is required for the core JSON exercises.

## Known improvement

In `02_data_cleaning.ipynb`, the `clean_data` function returns before the duplicate-page cleanup code. As a result, that duplicate-page cleanup block is unreachable. The function should be corrected and tested before describing the notebook as a complete cleaning pipeline.

This is a small learning exercise using illustrative data, not a production recommendation engine or a validated social-network analytics system.
