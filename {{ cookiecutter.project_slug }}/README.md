# {{cookiecutter.project_name}}

## Quick start



## Contributing

```bash
# clone the repo
git clone {{cookiecutter.repo_url}}

# install the dev dependencies
bash run.sh install

# run the tests
bash run.sh test
```


* ALWAYS use uv as python package manager (DO NOT use `pip install`, use `uv add` instead)


## Code Quality (format, lint, type check)
* using uv package manager and pyproject.toml to manage dependencies.
* Installed deps: mypy and ruff
* Installed via command: uv sync --group dev

### Run Ruff on project
* Detect issues: uv run ruff check .
* Ruff autofix: uv run ruff check . --fix
### Run Mypy on project
uv run mypy .

### Run pre-commit on project
pre-commit is installed as a dependency (pyproject.toml)

* Check pre-commit is installed:
`uv run pre-commit install`
output: pre-commit installed at .git\hooks\pre-commit

To run pre-commit:
`uv run pre-commit run --all-files`