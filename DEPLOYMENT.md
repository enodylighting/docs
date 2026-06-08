# Deploying to DigitalOcean App Platform

This repository is intended to deploy from GitHub through DigitalOcean App
Platform as a static site for `docs.enody.lighting`.

## DigitalOcean Settings

When creating or updating the App Platform component, use:

- Resource type: **Static Site**
- Source: GitHub repository `enodylighting/docs`
- Branch: `main`
- Autodeploy: enabled
- Build command: `python -m pip install -r requirements.txt && python -m mkdocs build --strict`
- Output directory: `build`
- Domain: `docs.enody.lighting`

MkDocs normally writes to `site/`, but this repo sets `site_dir: build` in
`mkdocs.yml`. `build` is one of DigitalOcean's recognized static-site output
directories.

Because this is a MkDocs/Python project, DigitalOcean may initially guess that
the repository is a Python web service. If that happens, manually change the
component's resource type to **Static Site** in the App Platform resource
settings and keep the output directory set to `build`.

## Local Verification

Before deploying:

```bash
uv run --with-requirements requirements.txt mkdocs build --strict
```

The generated documentation should appear in `build/`.
