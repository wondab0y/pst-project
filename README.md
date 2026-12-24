# PST project

Two-group analysis using [Sleuth2](https://cran.r-project.org/package=Sleuth2).

## Run locally

From the repository root with Python 3.11 or 3.12 installed, run

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab experiments.ipynb
```

Set `K` and `L` in the notebook and run the setup cells. The notebook selects the dataset and caches the R data file in `data/`. The first download needs internet access. If it fails, extract the matching .rda file from the Sleuth2 source package into that folder. No R installation is needed.

Check the [dataset documentation](https://cran.r-project.org/web/packages/Sleuth2/Sleuth2.pdf) for measurement units and study design before splitting the groups.

Save plots in `figures/` and the written report in `report/`. Restart the kernel and run all cells before submitting to check reproducibility.
