<div align="center">

# 🧠 Become Elite AI Researcher

A comprehensive course on becoming an AI researcher from scratch. This repository contains hands-on Jupyter notebooks covering the fundamental concepts needed to understand and implement neural networks and deep learning.

</div>

## Structure

### 1. Math Fundamentals (`1_math/`)

- Math functions, derivatives, vectors, and gradients
- Matrix operations and linear algebra
- Probability and statistics

### 2. PyTorch Basics (`2_pytorch/`)

- Creating and manipulating tensors
- Matrix multiplication, transposing, and reshaping
- Indexing, slicing, and concatenating tensors
- Special tensor creation functions

### 3. Neural Networks (`3_neural_networks/`)

- Building neurons, layers, and networks from scratch
- Normalization techniques (RMSNorm)
- Activation functions
- Optimizers (Adam, Muon) and learning rate decay

## Requirements

Install dependencies with:

> Make sure that you have jupyter lab installed on your system already.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

jupyter lab
```

Or,

```bash
uv venv
source .venv/bin/activate
uv sync

jupyter lab
```

## Usage

Open and run the Jupyter notebooks in order, starting with `1_math/` and progressing through `2_pytorch/` to `3_neural_networks/`.
