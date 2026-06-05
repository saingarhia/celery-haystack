celery-haystack-custom
=========

Custom version of **celery-haystack 0.10**, recovered from legacy deployment and updated for modern Celery 5 and Python 3.

Table Of Contents
-----------------

- [celery-haystack-custom](#celery-haystack-custom)
  - [Table Of Contents](#table-of-contents)
  - [What's New](#whats-new)
  - [Installation](#installation)
  - [Building \& Packaging](#building--packaging)
  - [Testing The Build](#testing-the-build)
  - [Development Workflow](#development-workflow)
  - [Project Layout](#project-layout)
  - [License](#license)
  - [Contributing](#contributing)

What's New
-----------------

- Works with **Celery 5+** (replaces deprecated `celery.task` imports)
- Compatible with **Django Haystack 3+**
- Same behavior as original `celery-haystack`: automatic search index updates via Celery tasks

Installation
-----------------

From source (this repo):

```bash
# Clone the repository
git clone https://github.com/Sendhub/celery-haystack.git
cd celery_haystack

# Install dependencies + project in editable mode
pip install -e ".[dev]"
```

Building & Packaging
-----------------

We use [PEP 517/518](https://peps.python.org/pep-0518/) with `pyproject.toml`.
All modern build tools work, but the recommended one is [`build`](https://pypi.org/project/build/).

```bash
# Cleaning old builds
rm -rf dist build *.egg-info

# Installing build, setuptools, wheel
python -m pip install --upgrade build setuptools wheel

# Building wheel + source distribution
python -m build

# Checking the distribution contents
ls dist/
```

Testing The Build
-----------------

Installing into a fresh virtual environment to verify:

```bash
python -m venv .venv-test
source .venv-test/bin/activate

pip install dist/celery_haystack*.whl

pip freeze | grep celery-haystack

deactivate
```

Development Workflow
-----------------

Format, lint, and test:

```bash
# auto-format
black .

# sort imports
isort .

# lint with ruff
ruff check .

# run tests
pytest
```

Optional: install all dev dependencies with

```bash
pip install -e ".[dev]"
```

Project Layout
-----------------

```txt
.
├── celery_haystack
│   ├── __init__.py
│   ├── __pycache__
│   ├── conf.py
│   ├── indexes.py
│   ├── models.py
│   ├── signals.py
│   ├── tasks.py
│   ├── test_settings.py
│   ├── tests
│   └── utils.py
├── LICENSE
├── main.py
├── pyproject.toml
├── README.md
```

- `celery_haystack/` – package source
- `pyproject.toml` – modern build configuration replaces `setup.py`

License
-----------------

This project is licensed under the terms of the [MIT License](LICENSE).

Contributing
-----------------

1. Fork the repo
2. Create a new branch: `git checkout -b feature/awesome`
3. Commit your changes: `git commit -m "Add awesome feature"`
4. Push and open a Pull Request
