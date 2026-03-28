# Python Playground

A personal sandbox for experimenting with AI, machine learning, and data analysis in Jupyter notebooks.

## Setup

```bash
# Create a virtual environment
uv venv
source .venv/bin/activate  

# Windows: .venv\Scripts\activate

# Install core dependencies
uv sync

# Add packages
uv add <package name>
```

## Project structure

```
notebooks/   <- Jupyter notebooks (the main workspace)
data/        <- datasets, CSVs, etc.
src/         <- reusable Python modules
tests/       <- unit tests
```

## Environment variables

Copy `.env.example` to `.env` and fill in your API keys:

```bash
cp .env.example .env
```
