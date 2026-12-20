# AI Data Clustering Research

An academically structured JupyterLab project comparing unsupervised clustering methods on the local customer-segment-style CSV dataset.

## Project files

- `AI_Data_Clustering_Research.ipynb` - main reproducible research notebook
- `data/Train.csv` - training records
- `data/Test.csv` - test records
- `data/sample_submission.csv` - required submission schema
- `requirements.txt` - Python dependencies

The notebook is read-only with respect to the original CSV files.

## Research objectives

The notebook:

1. Explains clustering and unsupervised learning.
2. Audits the real data, including structure, missing values, duplicates, and target availability.
3. Builds a leakage-safe preprocessing pipeline.
4. Compares K-Means, DBSCAN, and agglomerative hierarchical clustering.
5. Evaluates the algorithms with silhouette, Davies-Bouldin, and Calinski-Harabasz scores.
6. Uses PCA only for exploratory two-dimensional visualization.

The `Segmentation` column is a supervised label. It is excluded from clustering features and used only to discuss whether the dataset is a supervised prediction competition and to validate interpretation cautiously.

## Installation

From the project directory:

```bash
python -m venv env
source env/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --user --name clusters-research --display-name "Clusters Research"
```

## Launch JupyterLab

```bash
jupyter lab
```

Open `AI_Data_Clustering_Research.ipynb` and select the `Clusters Research` kernel if prompted.

## Run the notebook

Use **Run All** in JupyterLab, or execute from a terminal:

```bash
jupyter nbconvert --execute --inplace AI_Data_Clustering_Research.ipynb
```

The hierarchical experiment uses a bounded sample for dendrogram generation and hierarchical assignment. This keeps the notebook practical for small local machines.
