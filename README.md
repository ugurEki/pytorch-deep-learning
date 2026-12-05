# PyTorch Deep Learning

My notes and notebooks from learning **deep learning with PyTorch**, starting from the basics.

Each code cell in the notebooks has a short note above it that explains, in simple English:
- what the code does, line by line,
- what the output means,
- and, where it helps, the math behind it.

## Contents

| Notebook | Topics |
|---|---|
| [0_pytorch_fundamentals.ipynb](pytorch_fundamentals/notebooks/0_pytorch_fundamentals.ipynb) | Checking the PyTorch version and GPU (CUDA) · Tensors: scalar, vector, matrix, 3D tensor · `ndim`, `shape`, `item()`, indexing · Random tensors (`torch.rand`, `size=`, `numel()`, image-shaped tensors) · Zeros and ones (`torch.zeros`, `torch.ones`, element-wise multiplication, `dtype`) · Ranges and tensors-like (`torch.arange` with `start`/`end`/`step`, `torch.zeros_like`) · Tensor data types (`float32`, `float16`, `dtype`, `device`, `requires_grad`, precision, type conversion with `.type()`) |

More notebooks will be added as I go.

## Project structure

```
pytorch_deep_learning/
└── pytorch_fundamentals/          # uv project
    ├── notebooks/                 # Jupyter notebooks
    ├── src/pytorch_fundamentals/  # Python package (for reusable code)
    ├── pyproject.toml             # dependencies
    └── uv.lock                    # exact versions of all packages
```

## Setup

This project uses [uv](https://docs.astral.sh/uv/) to manage Python and packages.

**Requirements**
- Python 3.12 or newer
- For GPU support: an NVIDIA GPU with a driver that supports **CUDA 13.0**
  (PyTorch is installed from the `cu130` package index)

**Install**

```bash
git clone https://github.com/ugurEki/pytorch-deep-learning.git
cd pytorch-deep-learning/pytorch_fundamentals
uv sync
```

`uv sync` creates a `.venv` folder and installs everything in it: PyTorch, torchvision, NumPy, pandas, Matplotlib, seaborn, scikit-learn and Jupyter support.

**Run the notebooks**

Open a notebook in VS Code (or Jupyter) and select the kernel from `pytorch_fundamentals/.venv`.

To check that PyTorch can see the GPU:

```bash
uv run python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```
