# Pandas

A collection of Jupyter notebooks for pandas concepts through
small examples and exercises.

## Notebooks

| Notebook | Topics covered |
| --- | --- |
| [Series.ipynb](Series.ipynb) | Creating Series, indexes, labels, and basic operations |
| [DataFrames.ipynb](DataFrames.ipynb) | Creating and inspecting DataFrames |
| [Operations.ipynb](Operations.ipynb) | DataFrame operations and transformations |
| [MissingData.ipynb](MissingData.ipynb) | Finding and handling missing values |
| [GroupByAggregation.ipynb](GroupByAggregation.ipynb) | GroupBy, aggregation, and grouped calculations |
| [MergingJoiningConcatenation.ipynb](MergingJoiningConcatenation.ipynb) | Merging, joining, and concatenating DataFrames |
| [PivotTables.ipynb](PivotTables.ipynb) | Pivot tables and summarized views |
| [FeatureExtraction.ipynb](FeatureExtraction.ipynb) | Extracting features from the anime dataset |
| [Countries.ipynb](Countries.ipynb) | Exploring country data from `Countries.csv` |

## Data files

- `Countries.csv` - Country information used by `Countries.ipynb`
- `anime.csv` - Anime ranking data used by `FeatureExtraction.ipynb`

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- numpy

Install the Python packages with:

```bash
pip install pandas numpy jupyter
```

## Running the notebooks

1. Open a terminal in this folder.
2. Start Jupyter:

   ```bash
   jupyter notebook
   ```

3. Open a notebook from the Jupyter file browser.

The notebooks are intended to be run in order from top to bottom. Dataset files should remain in the same folder as the notebooks because the examples load them with relative paths.
