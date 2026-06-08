# Enody Docs

This repository contains the public documentation for EP01 and the Enody SDKs.
It is built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

## Develop locally

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Open <http://127.0.0.1:8000>.

## Build

```bash
python -m mkdocs build --strict
```

With `uv`:

```bash
uv run --with-requirements requirements.txt mkdocs build --strict
```

## Deploy

DigitalOcean App Platform should deploy this repository as a static site from
GitHub on pushes to `main`. See [DEPLOYMENT.md](DEPLOYMENT.md) for the
`docs.enody.lighting` setup.
