# Data Project

A small workspace containing Jupyter notebooks and helper scripts for working with cryptocurrency API data.

## Contents
- `notebook/` - Jupyter notebooks (e.g. `api.ipynb`, `test.ipynb`).
- `run_notebook.py` - A small runner that executes `notebook/api.ipynb` using nbclient.
- `.venv/` - Python virtual environment (not committed). Use this environment for running notebooks and scripts.
- `.env` - Project environment variables (created locally). Do NOT commit secrets.
- `.vscode/launch.json` - Debug configurations for VS Code.

## Quick setup (Windows / PowerShell)
1. Create or activate the virtual environment (if you haven't already):

```powershell
# create venv (if missing)
python -m venv ".venv"
# activate
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass; .\.venv\Scripts\Activate.ps1
```

2. Install dependencies into the venv:

```powershell
& "${PWD}\ .venv\Scripts\python.exe" -m pip install -U pip
& "${PWD}\.venv\Scripts\python.exe" -m pip install ipykernel nbformat nbclient requests
```

3. Register the venv as a Jupyter kernel (optional but recommended):

```powershell
& "${PWD}\.venv\Scripts\python.exe" -m ipykernel install --user --name data-project-venv --display-name "data-project-venv"
```

4. Open the workspace in VS Code, select the `data-project-venv` kernel for notebooks and the `.venv` interpreter for debugging.

## Run the example notebook
- In VS Code: open `notebook/api.ipynb`, set the kernel to `data-project-venv` (or `.venv`) and run the cells.
- Or run the runner script (runs the notebook end-to-end):

```powershell
& "${PWD}\.venv\Scripts\python.exe" "${PWD}\run_notebook.py"
```

## Debugging
- Press F5 (Run & Debug) in VS Code and choose a configuration from `.vscode/launch.json`.
- Use "Python: Current File" for debugging standalone scripts.
- Use "Python: Run Notebook" to run `run_notebook.py` under the debugger.
- For cell-level debugging, use the Jupyter "Debug Cell" button inside the notebook (requires Jupyter extension).

## .env notes
- A `.env` file has been added with placeholders. Do not commit sensitive values. Use a secrets manager when possible.

## Security
- The `api.ipynb` example contains an API key placeholder. Replace it with a secure value and keep it out of source control.

## Troubleshooting
- ModuleNotFoundError in notebooks usually means the kernel is using a different Python interpreter. Re-select the kernel and/or register the kernel as shown above.
- If you see event loop / zmq warnings on Windows, they are usually non-fatal; consider using `asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())` in scripts that use tornado/zmq.

## Files modified/created by assistant
- `.vscode/launch.json` — added debug configurations
- `run_notebook.py` — small runner for notebooks
- `.env` — placeholder env file

## Next steps
- I can replace placeholders in `.env` (if you provide non-secret values), add a `.env.example`, or update `api.ipynb` to read credentials from environment variables.

