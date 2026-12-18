# Python Installation

Required Python version: `3.14.10`

## Standard Installation

```bash
python --version # Should be 3.14.10
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Alternative Installation

Using `uv`

```bash
uv install 3.14.10
uv sync

# Sync dependencies from requirements.txt
uv add -r requirements.txt
# Sync dependencies from pyproject.toml
uv export --format requirements-txt > requirements.txt
```

# Hot Reloading

Add the following lines at the beginning of the notebook:

```python
%load_ext autoreload
%autoreload 2
```
