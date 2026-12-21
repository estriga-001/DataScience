# Neural Network Experiments

## Objectives

- Explore a single artificial neuron: perceptron learning rule, logistic neuron, gradient descent, and L2 regularization.
- Compare hidden-layer sizes, activation functions, and regularization in multilayer perceptrons using synthetic data.

## Files

- `nn_perceptron_experiments.ipynb` - experiments with a single neuron, the perceptron rule, and gradient descent.
- `nn_mlp_nonlinear.ipynb` - experiments with hidden layers, manual backpropagation, and `MLPClassifier`.
- `dataset_nn_linear.csv` - generated linearly separable dataset.
- `dataset_nn_circles.csv` - generated concentric-circles dataset.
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
