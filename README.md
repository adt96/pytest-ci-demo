# pytest-ci-demo

A small calculator project with automated tests and GitHub Actions CI.

## Setup

From this directory, install the test dependency:

```bash
python -m pip install -r requirements.txt
```

## Run tests

```bash
python -m pytest
```

The workflow in `.github/workflows/pytest.yml` runs the test suite on pushes
and pull requests.
