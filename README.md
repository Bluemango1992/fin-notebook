# fin-notebooks

Notebook-only project for finance experimentation.

## Setup (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name fin-notebooks --display-name "Python (fin-notebooks)"
```

## Run JupyterLab

```powershell
jupyter lab
```

## Structure

- `notebooks/` notebook files
- `data/` local data files (not committed if large)
- `scripts/` optional helper scripts

## Migrated Notebooks

- `notebooks/spy_fed_correlation.ipynb`
- `notebooks/spy_fed_correlation.executed.ipynb` (execution artifact)

## Notes

- Keep this repo notebook-focused; avoid app/CLI complexity here.
- Use the `Python (fin-notebooks)` kernel in Jupyter.
