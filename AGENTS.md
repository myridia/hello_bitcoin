# AGENTS.md — hello_bitcoin

## What this is
An educational implementation of a minimal blockchain/Bitcoin-style system (taken from the blockchain-book), letting you run a simple node with Python.

## Stack
- Python 3.9 (required)
- Poetry (dependency management)
- pyproject.toml / poetry.lock

## Setup
```bash
pipx install poetry==1.0.9
cd hello_bitcoin
poetry install
poetry shell
```

## Run
```bash
python node.py
```

## Structure
- `funcoin/` — core blockchain node logic
- `node.py` — entry point to start a node
- `config.py` — configuration
- `wallet.json` — wallet data
- `tests/` — tests

## Conventions
- Uses `config.py` for configuration; do not commit real secrets/wallet keys.
- Verify: `poetry run pytest`
