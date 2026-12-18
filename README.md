# Arkivum SIP2AIP Factory

**Under development.** Planned AIP generation and retrieval through the Arkivum EDEN Wrapper.

Planned Wrapper service location: `<wrapper-base-url>/sip2aip`. The standalone service is not yet available.

- [Documentation site](https://eosc-eden.github.io/arkivum-sip2aip/)
- [Shared Arkivum EDEN Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper)

This repository contains service documentation. Tutorials and complete API references will be added following implementation and testing.

## Build locally

From the repository root, with Python 3.12 or another compatible Python version:

```bash
python3 -m venv .venv-docs
source .venv-docs/bin/activate
python -m pip install -r docs/requirements.txt
mkdocs serve
```

Run `mkdocs build --strict` before submitting a change. Generated `site/` files must not be committed.

GitHub Pages is published by the documentation workflow once **Settings > Pages > Source > GitHub Actions** is enabled for the repository.
