# Installation

Prérequis : Python 3.10 minimum et Git.

## Clonage

```bash
git clone https://github.com/keyce-b3-gestion-notes/gestion-notes.git
cd gestion-notes
python -m venv .venv
```

## Activation

Windows Git Bash : `source .venv/Scripts/activate`

Linux et macOS : `source .venv/bin/activate`

## Utilisation

```bash
python -m pip install -e ".[dev]"
python -m gestion_notes donnees/exemple.csv
python -m pytest -q
python -m ruff check .
```
