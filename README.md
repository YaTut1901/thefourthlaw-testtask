# thefourthlaw-testtask

Default Jupyter Notebook workspace.

## Data / videos

The original evaluation clip from the brief is a low-altitude view only. At that camera height, vehicles do not appear at the ranges required by the task metrics (especially the 200–400 m band), so a reliable detector for both distance bands cannot be trained or measured from that clip alone. Additional aerial Pexels videos were therefore used for evaluation (and the overall dataset), while keeping the provided training scenes as a base.

**Videos used**

Train:
- https://www.pexels.com/video/8968356/ — highway interchange
- https://www.pexels.com/video/5382494/ — rural highway, light traffic
- https://www.pexels.com/video/8457857/ — simple highway, top-down
- https://www.pexels.com/video/3405804/ — urban intersection

Eval / val (replacements for the original low-altitude eval clip):
- https://www.pexels.com/video/13722965/
- https://www.pexels.com/video/14697861/
- https://www.pexels.com/video/15978612/

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --user --name=thefourthlaw-testtask --display-name="Python (thefourthlaw-testtask)"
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
