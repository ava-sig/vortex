# Vortex

Vortex is a concept for evaluating software transformations made by coding agents. This repository contains a self-contained landing page that explains its review, evidence, and learning model.

## Preview locally

The site has no build step or external dependencies. From the repository root, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish

GitHub Pages deploys the repository root through GitHub Actions. Push to `main` or run **Deploy GitHub Pages** from the Actions tab. The deployed site is <https://ava-sig.github.io/vortex/>.

The workflow is in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).
