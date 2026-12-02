# thefouthlaw-testtask

Default Jupyter Notebook workspace.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --user --name=thefouthlaw-testtask --display-name="Python (thefouthlaw-testtask)"
```

## Run Jupyter

```bash
source .venv/bin/activate
jupyter notebook
```

Or with JupyterLab:

```bash
jupyter lab
```

## Scripts

- `scripts/hello.py` — starter script
