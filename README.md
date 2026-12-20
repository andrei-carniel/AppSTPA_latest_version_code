# Onto_Analysis_Clean
Software without ontology reasoner

## Setup

Dependencies are managed with [uv](https://docs.astral.sh/uv/) (`pyproject.toml` + `uv.lock`).

```powershell
# Install uv (once)
pip install uv

# Create .venv and install all dependencies (including dev tools)
uv sync

# Run the app
uv run python app.py
```

## Development

```powershell
# Recompile the interface after editing mainwindow.ui
uv run pyuic5 -x mainwindow.ui -o ui_mainwindow.py

# Build the Windows executable
uv run pyinstaller --onefile app.py
```

Add a dependency with `uv add <package>` (or `uv add --dev <package>` for build tools); this updates both `pyproject.toml` and `uv.lock`.
