# A06 Programming with Python

Notebooks and datasets for the **A06 Programming with Python** course of Amsterdam Data Academy.

## How to use the notebooks

1. Click **Open in Colab** next to a notebook below. It opens in Google Colab; you only need a Google account.
2. To keep your work, choose **File > Save a copy in Drive** in Colab. Your copy is yours to edit; the version in this repository does not change.
3. Work through the notebook from top to bottom and run every cell in order.
4. You may use an AI assistant (such as Gemini in Colab) while you learn. Each notebook starts with a short note on how; notebook 1.6 shows you how to do it well.

## Notebooks

| Module | Notebook | Open |
| --- | --- | --- |
| Module 1 | [1.1-colab-notebooks](module-1/1.1-colab-notebooks.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-1/1.1-colab-notebooks.ipynb) |
| Module 1 | [1.2-data-types](module-1/1.2-data-types.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-1/1.2-data-types.ipynb) |
| Module 1 | [1.3-conditions-loops-and-functions](module-1/1.3-conditions-loops-and-functions.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-1/1.3-conditions-loops-and-functions.ipynb) |
| Module 1 | [1.4-assignments](module-1/1.4-assignments.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-1/1.4-assignments.ipynb) |
| Module 1 | [1.5-advanced-assignments](module-1/1.5-advanced-assignments.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-1/1.5-advanced-assignments.ipynb) |
| Module 1 | [1.6-coding-with-an-ai-assistant](module-1/1.6-coding-with-an-ai-assistant.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-1/1.6-coding-with-an-ai-assistant.ipynb) |
| Module 1 | [1.7-debugging-and-error-handling](module-1/1.7-debugging-and-error-handling.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-1/1.7-debugging-and-error-handling.ipynb) |
| Module 2 | [2.1-libraries-and-numpy](module-2/2.1-libraries-and-numpy.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-2/2.1-libraries-and-numpy.ipynb) |
| Module 2 | [2.2-pandas-series](module-2/2.2-pandas-series.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-2/2.2-pandas-series.ipynb) |
| Module 2 | [2.3-dataframes](module-2/2.3-dataframes.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-2/2.3-dataframes.ipynb) |
| Module 2 | [2.4-loading-and-cleaning-data](module-2/2.4-loading-and-cleaning-data.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-2/2.4-loading-and-cleaning-data.ipynb) |
| Module 2 | [2.5-combining-dataframes](module-2/2.5-combining-dataframes.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-2/2.5-combining-dataframes.ipynb) |
| Module 2 | [2.6-assignment](module-2/2.6-assignment.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-2/2.6-assignment.ipynb) |
| Module 3 | [3.1-visualisation-with-pandas](module-3/3.1-visualisation-with-pandas.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-3/3.1-visualisation-with-pandas.ipynb) |
| Module 3 | [3.2-visualisation-with-seaborn](module-3/3.2-visualisation-with-seaborn.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-3/3.2-visualisation-with-seaborn.ipynb) |
| Module 3 | [3.3-final-assignment](module-3/3.3-final-assignment.ipynb) | [Open in Colab](https://colab.research.google.com/github/amsterdam-data-academy/A06/blob/main/module-3/3.3-final-assignment.ipynb) |

## Data

The notebooks load their data straight from the `data` folder of this repository through `DATA_URL`, so there is nothing to download or upload.

| File | Source | Used in |
| --- | --- | --- |
| `iris.csv` | Iris flower measurements (R. A. Fisher) | 2.4, 3.1, 3.2 |
| `ml-latest-small/movies.csv`, `ml-latest-small/ratings.csv` | MovieLens latest-small, GroupLens Research, University of Minnesota. Shared under the conditions in [data/ml-latest-small/README.md](data/ml-latest-small/README.md) | 3.1, 3.2 |
| `open-data-amsterdam/2017-2019_wozwaarde_wijken.xlsx`, `open-data-amsterdam/2020-standgegevens-wijken.xlsx`, `open-data-amsterdam/2021-stadsdelen-huishoudenstype.xlsx`, `open-data-amsterdam/2021_stadsdelen_bevolkingsaantallen.xlsx`, `open-data-amsterdam/2021_high_impact_delicten_stadsdeel.xlsx` | Open data from the City of Amsterdam (Onderzoek en Statistiek) | 2.4, 2.6, 3.3 |

## For teachers

- This repository is the single source for the course notebooks. Change a notebook here (via a pull request), not in a copy in Google Drive, so every student gets the same version.
- The links in the Rise modules point to the **Open in Colab** links above.
- Solutions are in the private repository `A06-solutions`.
