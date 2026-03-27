# Python Playground

A personal sandbox for experimenting with AI, machine learning, and data analysis in Jupyter notebooks.

## Setup

```bash
# Create a virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install core dependencies
pip install -e .

# Install optional extras
pip install -e ".[vision]"   # image processing
pip install -e ".[nlp]"      # NLP tools
pip install -e ".[data]"     # database & file format support
pip install -e ".[dev]"      # linting & testing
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
