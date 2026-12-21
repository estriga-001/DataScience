# SVM Experiments

## Objectives

- Explore linear SVMs, margins, support vectors, and regularization.
- Compare feature expansion and nonlinear kernels using synthetic data.

## Files

- `svm_margin_experiments.ipynb` - experiments with linear SVMs and margins.
- `svm_nonlinear_kernels.ipynb` - experiments with feature expansion and nonlinear kernels.
- `dataset_svm_linear.csv` - generated linearly separable dataset.
- `dataset_svm_circles.csv` - generated concentric-circles dataset.
- `requirements.txt` - pinned Python dependencies.
- `.gitignore` - ignores virtual environments and Jupyter checkpoints.

## Installation

From this directory, create and activate a virtual environment:

```bash
python -m venv .venv
```

```bash
# Linux
source .venv/bin/activate
```

```powershell
# PowerShell
.\.venv\Scripts\Activate.ps1
```

```cmd
:: Command Prompt
.\.venv\Scripts\activate.bat
```

Install the dependencies and start JupyterLab:

```bash
python -m pip install -r requirements.txt
jupyter lab
```