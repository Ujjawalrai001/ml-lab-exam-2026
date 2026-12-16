# ML Laboratory Examination — Practice Submission

Requested folder: **26901349**.

The question assignments in these notebooks follow page 52 of the supplied exam PDF, where the printed roll number is **26201349**. The requested roll number, **26901349**, is outside the roll-number range printed on page 1 of that PDF. The folder name uses the roll number you requested; the work uses the only matching question sheet you supplied.

## Contents

- `easy.ipynb` — DS05 Pima Indians Diabetes; median imputation for invalid zero measurements and scaled linear SVM (`C=1`).
- `moderate.ipynb` — DS01 Medical Cost Personal; validation selection across `k=3,5,9` and uniform/distance weighting for KNN regression.
- `hard.ipynb` — DS04 Housing Prices; original-price OLS vs log-target OLS, area × bathrooms, encoded amenities, training-only 3-fold CV, and large-house residual analysis.
- `requirements.txt` — Python package requirements.

Each notebook includes compact EDA, preprocessing rationale, visualizations, metrics, and a data-specific interpretation. For Q2, no additional engineered predictor is specified; numeric scaling and categorical one-hot encoding are justified as the transformations needed for KNN distances. The datasets are not included in this folder, following the exam sheet's instruction not to upload datasets.

## Get the data

Download the dataset CSVs from the assigned Kaggle sources, create a `data/` directory beside these notebooks, and place the files with these names:

| Notebook | Kaggle source | Required local filename |
| --- | --- | --- |
| Easy | [Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) | `data/pima-indians-diabetes.csv` |
| Moderate | [Medical Cost Personal](https://www.kaggle.com/datasets/mirichoi0218/insurance) | `data/insurance.csv` |
| Hard | [Housing Prices Dataset](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset) | `data/Housing.csv` |

The hard-question housing file was retrieved from the listed Kaggle source for this analysis because it was not among the supplied local files. It is not included here. Kaggle access may require sign-in.

### In a hosted Anaconda notebook

The hosted notebook cannot read CSVs that remain in your computer's Downloads folder. Use the Anaconda file browser's **Upload** button to upload each CSV into the same folder as the notebooks, or create `data/` and upload the CSVs there. The notebook cells search both locations automatically (and also check nearby folders and local Downloads when running on your computer).

## Run

Use Python 3.10 or later. From this folder, create and register a dedicated notebook kernel:

```bash
python3 -m venv .venv-26901349
source .venv-26901349/bin/activate  # Windows: .venv-26901349\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name ml-lab-26901349 --display-name "Python (ML Lab 26901349)"
jupyter notebook
```

In VS Code or Jupyter, select the **Python (ML Lab 26901349)** kernel before running the notebooks. Open and run each notebook from top to bottom. The data files stay local and can be excluded from version control; `.gitignore` includes `data/`.

### If the notebook kernel reports a missing `_sysconfigdata__darwin_darwin` module

That message usually means the notebook is starting with a different or broken Python installation. Do not try to install `_sysconfigdata__darwin_darwin` with pip. In a terminal, create the dedicated environment above using a working Python install, then select its **Python (ML Lab 26901349)** kernel. To check the Python you are using, run `python3 -c "import sysconfig; print('Python configuration OK')"`. If this command fails, install or select a healthy Python 3.10+ interpreter first, then recreate the environment and register the kernel.

## Reproducibility notes

- The classification notebook uses stratified 80:20 splitting; the regression notebooks use 80:20 splitting, all with `random_state=42`.
- KNN candidates are selected using a validation subset drawn only from the training partition.
- The housing comparison uses 3-fold CV on training data and evaluates RMSE in the original price units, including for the log-target model.
- Test sets are held back until final evaluation. Duplicate records are removed before splitting.
